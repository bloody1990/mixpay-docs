# TDD-053: Anchorage Prod Hardening

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @ivana |
| **repo** | `mixpay-custody-anchorage` |
| **primary interface** | `v2 transactions` |

---

## problem

Production hardening for Anchorage API.

---

## design summary

Implementation per mixpay-custody-anchorage. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
