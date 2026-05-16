# Incident: INC-054 — Redis Removal Latency Spike

**Severity:** SEV-2  
**Date:** 2024-04-09  
**Detected by:** Nordledger support escalation + Grafana p99 alert  
**Resolved:** 2024-08-21 (Redis re-added via ADR-019)  
**Incident commander:** Dimitar  
**Post-mortem date:** 2024-04-15  
**Duration:** ~4 months (chronic degradation, not acute outage)

---

## Summary

After ADR-012 removed Redis in January 2024, `/v1/conversion/quotes` p99 latency degraded from ~180ms to ~2.1s under production load. The degradation was not immediately obvious — it crept up as merchant traffic shifted from the Node.js monolith to the new C# API. By April 2024, Nordledger's integration (their highest-volume merchant) was experiencing consistent timeouts on the conversion endpoint.

This incident directly led to ADR-019 (re-adding Redis).

---

## Timeline

| Date | Event |
|------|-------|
| 2024-01-22 | ADR-012 implemented, Redis removed from payments API |
| 2024-01-29 | C# API handling ~25% of traffic (monolith: 75%) |
| 2024-02-15 | p99 on /v1/conversion/quotes: ~320ms (up from 180ms) — not flagged |
| 2024-03-01 | C# API at ~55% traffic. p99: ~780ms |
| 2024-04-09 09:14 | Nordledger opens priority support ticket: "conversion quotes timing out" |
| 2024-04-09 09:45 | Dimitar reviews Grafana — p99 at 2.1s, p50 at 890ms |
| 2024-04-09 10:00 | SEV-2 declared |
| 2024-04-09 10:30 | Root cause identified: token catalog hitting DB (3-join EF query) + rate call to pricing service on every request |
| 2024-04-09 11:00 | Temporary mitigation: increase C# API pods from 3 to 8, reduce traffic ratio back to 30% |
| 2024-04-09 12:30 | p99 back to ~450ms (still elevated, but Nordledger not timing out) |
| 2024-04-15 | Post-mortem |
| 2024-08-14 | ADR-019 approved |
| 2024-08-21 | Redis re-deployed, p99 returns to ~175ms |

---

## Root cause

**Primary:** Token catalog was being fetched from the database on every `/v1/conversion/quotes` call. The EF Core query involves 3 joins (tokens → blockchains → token_client_settings). Under load, this query took 180–400ms. With in-process MemoryCache, each of 5 replicas cached independently — a replica restart would cause a cache miss spike.

**Secondary:** Conversion rate now required an HTTP call to the pricing service (~60ms overhead) instead of a Redis read (<5ms). Under Nordledger's load pattern (burst of parallel quote requests), these queued behind each other.

**Contributing:** No alert was set on the conversion/quotes p99 metric specifically. The general API latency alert didn't fire because most endpoints were fine.

---

## Why it took 4 months to fix

This was a chronic degradation rather than an acute outage. After the April incident, Dimitar pushed to re-add Redis immediately. Markus wanted to explore alternatives (pre-computed catalog, CDN caching). Those explorations took ~6 weeks. Eventually Markus reviewed the p99 data side-by-side with the Nordledger escalation and agreed Redis was the right fix.

Lesson: "let's explore alternatives" after a performance regression should have a deadline.

---

## Impact

- Nordledger experienced timeout errors for ~3 hours on 2024-04-09
- PayrollChain reported slowness but did not open a ticket
- 7 other merchants on the C# API path reported "slowness" in April — logged as separate tickets, not connected to this incident initially
- 0 failed payments (the conversion quote is best-effort, not transactional — timeouts meant merchants couldn't get quotes but payments weren't lost)

---

## Remediation

See ADR-019. Redis re-added with improved configuration.

Additionally:
- Added specific alert on `http_request_duration_p99` for `/v1/conversion/quotes` > 500ms
- Token catalog cache warm-up on startup (not lazy — avoids cold start spikes)
- Pricing service rate cache TTL extended from 60s to 90s to reduce load

---

## What Dimitar said was right

> "The per-replica MemoryCache approach doesn't account for the fact that under load, the cache miss window is wider because restarts happen under high traffic. Redis gives us a shared cache that survives replica restarts."
> — Dimitar, ADR-012 objection thread

He was correct. We should have included a load test in ADR-012's acceptance criteria.
