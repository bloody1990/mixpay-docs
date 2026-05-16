# ADR-012: Remove Redis — use in-process and database caching

**Status:** Superseded by ADR-019  
**Date:** 2024-01-22  
**Author:** Markus  
**Deciders:** Markus, Dimitar (objected — see notes)

---

## Context

Redis was added in 2023 for two things:
1. Token catalog caching (the list of supported tokens/blockchains — rarely changes)
2. Conversion rate caching (exchange rates, 60s TTL)

We are running a single Redis instance on Azure Cache for Redis (C1 tier, ~€55/mo). The operational overhead is non-zero — we've had two incidents where Redis connection pool exhaustion caused latency spikes. The dependency also makes local dev setup more complex.

---

## Decision

Remove Redis. Replace with:
- **Token catalog**: In-process `IMemoryCache`, refreshed every 10 minutes via a background `IHostedService`
- **Conversion rates**: Fetch from pricing service on every request, add 30s HTTP response caching at the gateway level

This simplifies the stack and removes a stateful component.

---

## Dimitar's objection (recorded for posterity)

> I think this is premature. The token catalog cache saves ~40ms round trip to the DB on every conversion quote. The rate cache saves us from hammering the pricing service. The Redis connection incidents were configuration issues we can fix. Removing it will hurt p99 latency.
> — Dimitar, 2024-01-22 Slack thread

Markus overruled. Decision stands pending data.

---

## Consequences

**Positive:**
- Simpler local dev (no Redis in docker-compose)
- One less managed service
- ~€55/mo savings (not material but symbolic)

**Negative:**
- In-process cache is per-instance — 5 container replicas means 5 in-memory caches that may be stale by different amounts
- Pricing service call on every conversion quote request — added ~60ms p99

---

## What actually happened

Dimitar was right. See INC-054 (latency spike, p99 went from 180ms to 2.1s on /v1/conversion/quotes). Redis was re-added three months later via ADR-019. Markus agreed after reviewing the p99 data and Nordledger's escalation.

This ADR is kept as a record. The lesson: Dimitar's performance intuitions are usually correct.
