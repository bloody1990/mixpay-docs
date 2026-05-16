# RFC-032: Exchange Connector Health Scoring

**Author:** Priya Nair  
**Date:** February 2026  
**Status:** Under discussion  
**Reviewers:** Dimitar Georgiev, Markus Weber, Viktor Hristov  
**Related:** ADR-017 (connector SDK), runbook/exchange-connector-failover.md

---

## Problem

Right now, when an exchange connector fails, we find out one of two ways:
1. A merchant's transfer fails and they tell us (or CS tells us)
2. The on-call engineer notices an alert from Datadog

Neither is ideal. The current health check endpoint (`/health`) on each connector returns `ok` or `error` — binary. There's no concept of degraded, slow, partially-working, or "we're hitting rate limits."

The failover runbook describes a manual process: check the connector health endpoint, look at Datadog, decide whether to reroute. This works when there's an on-call engineer awake. It does not work at 3am when Binance starts rate-limiting us silently and transfers start failing.

We've had two incidents in 2025 where a connector was "up" (returning 200 on `/health`) but actually failing for specific operations (withdrawals specifically — Binance has separate rate limits for withdrawal vs. read-only calls). The health check only tested a balance read.

---

## Proposal

Introduce a **connector health score** — a numeric 0.0–1.0 value computed per connector that reflects recent operational quality, not just binary up/down.

The score would factor in:
- Success rate of recent API calls (last 5 minutes, sliding window)
- P99 latency vs. connector-specific baseline
- Rate limit proximity (percentage of rate limit consumed)
- Last known error type (transient vs. structural)

The pricing-service (which already polls all connectors for rates every 2 minutes) would maintain and expose these scores. The checkout-orchestrator and payments-api would consult the score when routing a transfer — automatically avoiding connectors with scores below a threshold.

---

## Proposed health score components

### 1. Success rate (weight: 40%)

Track every API call per connector (withdrawal, balance, rate fetch) over a 5-minute rolling window. Success rate = successful / total.

Baseline expectation: 99.5%+. At 98%, score begins to degrade. At 95%, the connector is considered unhealthy.

### 2. Latency score (weight: 30%)

P99 latency for each connector, compared to that connector's 7-day p99 baseline.

If latency is within 1.5× baseline: no penalty.  
If latency is 2× baseline: score reduction proportional to the overage.  
If latency is >5× baseline: treated equivalent to partial failure.

Why latency matters: INC-054 (the Redis removal incident) was characterized by latency degradation before failures. Latency is a leading indicator.

### 3. Rate limit proximity (weight: 20%)

Connectors expose rate limit headers (`X-MBX-USED-WEIGHT-1M` for Binance, `Ratelimit-Remaining` for Kraken). We should track these and reduce the health score as we approach limits.

Below 50% consumed: no penalty.  
50–80% consumed: mild penalty.  
>80% consumed: significant penalty — start steering new transfers away.  
>95% consumed: treat as effectively down for routing purposes.

### 4. Last error penalty (weight: 10%)

Structural errors (auth failures, IP blocklist, account suspended) should cause the score to drop to 0 immediately and require a manual reset — these don't self-heal. Transient errors (timeout, 503) should decay within the 5-minute window.

---

## Proposed API

### `GET /v1/connectors/health`

New endpoint on the pricing-service:

```json
{
  "connectors": {
    "binance": {
      "score": 0.94,
      "status": "healthy",
      "success_rate_5m": 0.995,
      "p99_latency_ms": 320,
      "latency_vs_baseline": 1.1,
      "rate_limit_pct": 0.42,
      "last_error": null,
      "last_updated": "2026-02-15T09:44:00Z"
    },
    "kraken": {
      "score": 0.61,
      "status": "degraded",
      "success_rate_5m": 0.97,
      "p99_latency_ms": 1820,
      "latency_vs_baseline": 3.2,
      "rate_limit_pct": 0.71,
      "last_error": "timeout",
      "last_updated": "2026-02-15T09:44:00Z"
    }
  }
}
```

**Status thresholds:**
- `healthy`: score >= 0.85
- `degraded`: 0.50 <= score < 0.85
- `unhealthy`: score < 0.50

---

## Routing changes

In `payments-api`, the connector selection logic currently picks the connector configured for the merchant. The proposed change:

1. Fetch health scores from pricing-service before routing
2. If the merchant's primary connector score < 0.50, attempt to use a fallback connector if the merchant has one configured
3. If no fallback, fail the transfer immediately with a specific error code (`connector_temporarily_unavailable`) rather than attempting and timing out
4. Log routing decisions (primary skipped / fallback used) for post-incident analysis

**No routing change is made** if the score is in the "degraded" range (0.50–0.85). Degraded means "slower and less reliable but still usable." We only skip to fallback below 0.50.

---

## Alerting

Datadog monitors currently alert on connector errors. With health scoring, we can add:

- Alert when any connector drops below 0.85 for >5 minutes (degraded)
- Alert when any connector drops below 0.50 (routing fallback triggered)
- Alert when a connector's rate limit exceeds 80% (preemptive warning)

This should significantly reduce surprise incidents.

---

## Implementation

**Phase 1 (pricing-service — 2 weeks):**
- Add health score computation to the rate aggregator (it already makes calls to all connectors)
- Store scores in Redis with 1-minute TTL
- Expose `GET /v1/connectors/health`

**Phase 2 (payments-api — 1 week):**
- Add health score check to connector selection
- Log routing decisions

**Phase 3 (Datadog — 1 week):**
- New monitors using the health score metric

Owner: Priya (phase 1 + 2), Jan (phase 3 Datadog config).  
Estimated timeline: Q2 2026.

---

## Trade-offs and risks

**Pro:** Significantly improves our ability to avoid degraded connectors proactively, reducing merchant-visible failures.

**Con:** The score computation adds complexity to the pricing-service. If the health score is wrong (false positive — marks a healthy connector as degraded), we may route away unnecessarily. This could happen if our rate limit tracking has a bug.

**Risk mitigation:** Start with alerting only (Phase 1 + Datadog) before routing changes. Run for 2 weeks to validate the scores are accurate before Phase 2.

**Dimitar's concern (review comment):** "The 5-minute window is too short. Transient blips will trigger degraded state unnecessarily. I'd go 10 minutes or use an EWMA." I think 5 minutes is right for the withdrawal path where transient blips matter, but I'm open to different windows for read-only calls.

---

## Open questions

1. Should the fallback connector selection be automatic or should we just fail fast and let the merchant retry? (Priya prefers automatic; Dimitar prefers fail fast — less magic.)
2. Which operations should count toward the success rate? All calls, or just withdrawal/deposit? (Read-only calls like balance fetch are much higher volume and may dilute the withdrawal success rate.)
3. Do we want the health score to be visible to merchants? (No for v1. Maybe in a future "connector status" page.)

---

## Review notes

**Dimitar:** Window concern above. Also: storing this in Redis means we lose the history when Redis flushes. We should think about whether we need a time-series store for the score history (Datadog metrics are fine for alerting, but for post-incident analysis it'd be useful to see the score trajectory).

**Markus:** Looks good to me. Ship Phase 1 and validate the scores before touching routing. Don't want routing decisions based on metrics we don't trust yet.

**Viktor:** The fail-fast approach (Dimitar's preference) is better for the payments-api. If we return `connector_temporarily_unavailable`, the merchant can build retry logic. Automatic fallback is harder to debug and can cause silent routing changes.
