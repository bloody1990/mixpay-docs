# ADR-019: Re-add Redis (reverting ADR-012)

**Status:** Accepted  
**Date:** 2024-08-14  
**Author:** Dimitar  
**Deciders:** Markus, Dimitar, Viktor

---

## Context

ADR-012 removed Redis in January 2024. By April 2024, we had INC-054: p99 latency on `/v1/conversion/quotes` spiked from 180ms to 2.1s after the migration of high-volume merchants to the new C# API. Nordledger opened a support ticket. PayrollChain's integration engineer emailed Markus directly.

Root cause: the token catalog and rate data, previously served from Redis in <5ms, was now either hitting the database (token catalog — EF query with 3 joins) or making an HTTP call to the pricing service (rates — 60ms round trip minimum).

With 5 container replicas, the in-process MemoryCache approach from ADR-012 also meant each instance had a different view of the catalog, causing occasional inconsistency bugs where a token would appear available in one request and not another.

Markus agreed after reviewing the p99 Grafana data side-by-side with the Nordledger escalation.

---

## Decision

Re-add Redis (Azure Cache for Redis, C1 tier). Scope is more constrained than pre-ADR-012:

- **Token catalog**: Redis, 10-minute TTL, invalidated on admin write
- **Conversion rate cache**: Redis, 90-second TTL (increased from 60s to reduce pricing service load)
- **Checkout session state**: Redis, 15-minute TTL (new — sessions were being stored in DB only)
- **Connection pool**: Redis connection via `StackExchange.Redis` singleton, configured properly this time

---

## What ADR-012 got wrong

The analysis assumed in-process caching was equivalent to Redis. It isn't:
- Per-replica caches have inconsistency windows
- MemoryCache doesn't survive pod restarts
- Under load, the DB queries for the token catalog were worse than expected due to EF Core join generation

---

## Consequences

**Positive:**
- p99 returned to ~180ms within 24h of deployment
- Consistent token catalog across replicas
- Checkout session state no longer DB-bound (helps with high-concurrency sessions)

**Negative:**
- Redis is back in the dependency graph
- Local dev requires Redis again (added to docker-compose)
- Cost: ~€55/mo (same as before)

---

## Open items

- The system-overview.md still says "no Redis" — needs update (assigned: @ingrid, not yet done as of 2026-05)
- Connection pool configuration should be reviewed before Black Friday traffic spike — Jan

See also: INC-054, ADR-012.
