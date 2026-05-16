# TDD-032: Gnosis Safe Multisig Connector

| field | value |
|-------|-------|
| **status** | stub |
| **target** | 2026 |
| **owner** | @ivana |
| **repo** | `mixpay-wallet-safe` |
| **primary interface** | `multisig-transactions` |

---

## problem

Safe Transaction Service propose flow.

---

## design summary

Implementation per mixpay-wallet-safe. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
