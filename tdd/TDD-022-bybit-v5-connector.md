# TDD-022: Bybit V5 Connector

| field | value |
|-------|-------|
| **status** | stub |
| **target** | 2026 |
| **owner** | @yuki |
| **repo** | `mixpay-exchange-bybit` |
| **primary interface** | `/v5/asset/withdraw/create` |

---

## problem

Bybit v5 withdraw create.

---

## design summary

Implementation per mixpay-exchange-bybit. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
