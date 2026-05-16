# TDD-003: Conversion Quote Engine

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @priya |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `POST /v1/conversion/quotes` |

---

## problem

Quote service with TTL, slippage, redis cache, pricing-service fallback.

---

## design summary

ConversionQuoteService orchestrates quotes from exchange /v1/convert and pricing-service. Quotes cached in Redis with 90s default TTL. Execute path creates transfer with conversion metadata.

---

## upstream APIs

See ../specs/exchange-upstream-apis.md and ../specs/wallet-custody-upstream-apis.md where applicable.

---

## rollout

| phase | description |
|-------|-------------|
| design | this TDD |
| build | squad implementation |
| beta | T1 merchants optional |
| ga | feature flag removal |

---

## related

- project plan: ../projects/
- legal: ../legal/ where regulated
- OKRs: ../company/okrs/

---

_authors per owner · export from notion_
