# TDD-007: Compliance Service Cases

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @ivana |
| **repo** | `mixpay-compliance-service` |
| **primary interface** | `POST /v1/cases` |

---

## problem

AML case tracking and travel rule fields.

---

## design summary

Implementation per mixpay-compliance-service. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
