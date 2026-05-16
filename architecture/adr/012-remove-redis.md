# ADR-012: Remove Redis caching layer

**Status:** Accepted  
**Date:** 2025-11-08

## Context

Redis cached connection lists and exchange balances. Invalidation bugs caused stale balance display (MPAY-INC-102).

## Decision

Remove Redis; read from source services with short HTTP timeouts.

## Consequences

+ Correctness over latency  
- +40ms p95 on `/v1/connections` (acceptable)
