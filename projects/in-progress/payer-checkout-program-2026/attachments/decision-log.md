# Decision log — MPAY-PCP-2026

**facilitator:** @jana · living document

---

| date | id | decision | rationale | deciders |
|------|-----|----------|-----------|----------|
| 2025-12-02 | D-01 | Separate orchestrator service vs monolith | Clear bounded context; matches connector squad | @jonas, @elena |
| 2026-01-08 | D-02 | Catalog as own deployable | Reuse across admin + marketing later | @markus |
| 2026-01-15 | D-03 | Proxy mandatory for binance/coinbase/kraken | MPAY-INC-91 | @kristjan |
| 2026-01-20 | D-04 | Edge gateway single host :5080 local | Simplifies payer CORS | @rasmus |
| 2026-02-01 | D-05 | Bright Data primary vendor | doc 10 scores | @kristjan, @eva |
| 2026-02-10 | D-06 | No payer MixPay accounts v1 | Scope | @elena |
| 2026-02-18 | D-07 | Mock auth GA; real OAuth Q3 | Timebox | @elena, @jonas |
| 2026-03-05 | D-08 | SQL session persistence in payments-api | Single source of truth | @hugo |
| 2026-03-11 | D-09 | Intel buffer in-memory only v1 | Avoid PII store without DPA | @amira |
| 2026-03-14 | D-10 | Defer OKX payer tile to Q3 | Capacity | @markus |

---

## pending

| id | question | owner | due |
|----|----------|-------|-----|
| P-01 | SSRF allowlist for proxy | @jonas | 2026-04-01 |
| P-02 | Sync SQL catalog ↔ Python service | @hugo | 2026-05-01 |
| P-03 | CSP headers on checkout | @rasmus | 2026-04-15 |

---

_add rows via PR to this file — no decisions in Slack only_
