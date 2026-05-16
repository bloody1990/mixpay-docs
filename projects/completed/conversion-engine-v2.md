# Project: Conversion Engine v2 (completed)

| field | value |
|-------|-------|
| **status** | ✅ completed Q2–Q3 2025 |
| **sponsor** | @elena |
| **eng lead** | @priya |
| **TDDs** | TDD-003, TDD-034, TDD-036, TDD-037 |
| **legal** | approved apr 2025 — same-chain swap memo |

---

## objective

Ship production conversion quotes so payer asset ≠ merchant settlement asset.

---

## scope delivered

- `ConversionQuoteService` + redis cache
- Exchange `POST /v1/convert` binance + coinbase upstream
- Fee engine integration on executed conversion
- Merchant dashboard UI (@yasmin)
- Helix win-back dependency

---

## upstream APIs used

| provider | API |
|----------|-----|
| Binance | `/sapi/v1/convert/getQuote`, `acceptQuote` |
| Coinbase | `/api/v3/brokerage/convert/quote`, `convert/trade` |
| pricing-service | internal `GET /v1/rates/{pair}` |

---

## metrics (30d post-GA)

- 31% merchants active on conversion
- quote error rate 0.38%
- +€8k/mo conversion spread revenue run-rate

---

## post-launch

- kraken/okx convert paths — 2026 connectors
- 0x path — TDD-038 planned
- cross-chain — separate project

_OKR: 2025/Q2_
