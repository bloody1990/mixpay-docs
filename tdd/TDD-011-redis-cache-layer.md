# TDD-011: Redis Cache Layer

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @felix |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `Redis IDistributedCache` |

---

## problem

Quote cache and rate limits after adr-019.

---

## design summary

Implementation per mixpay-payments-api. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
