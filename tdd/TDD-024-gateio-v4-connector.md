# TDD-024: Gateio V4 Connector

| field | value |
|-------|-------|
| **status** | stub |
| **target** | 2026 |
| **owner** | @oleg |
| **repo** | `mixpay-exchange-gateio` |
| **primary interface** | `/api/v4/withdrawals` |

---

## problem

Gate.io v4 withdrawals and spot orders.

---

## design summary

Implementation per mixpay-exchange-gateio. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
