# Project: Bridge orchestrator service 2026 (planned)

| field | value |
|-------|-------|
| **status** | 📋 planned Q3 2026 |
| **eng lead** | @priya |
| **TDDs** | TDD-033, TDD-035, TDD-054 |
| **depends on** | cross-chain-pilot legal approval |

---

## service

**repo:** `mixpay-bridge-orchestrator` (go, proposed)

| endpoint | purpose |
|----------|---------|
| `POST /internal/v1/bridge/quote` | fetch Li.Fi + Socket quotes |
| `GET /internal/v1/bridge/routes` | supported chains cache |

---

## upstream

| provider | endpoint |
|----------|----------|
| Li.Fi | `GET https://li.quest/v1/quote` |
| Socket | `GET https://api.socket.tech/v2/quote` |

---

## integration

payments-api `ConversionQuoteService` calls orchestrator when `crossChain=true`.

---

## SLO

- quote p95 < 2s (bridge APIs slower than CEX)
- cache routes 1h
