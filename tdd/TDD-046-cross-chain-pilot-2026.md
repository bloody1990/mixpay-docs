# TDD-046: Cross Chain Pilot 2026

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @elena |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `crossChain flag` |

---

## problem

Limited chain pilot post legal gate.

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
