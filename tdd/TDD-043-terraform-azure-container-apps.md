# TDD-043: Terraform Azure Container Apps

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @rasmus |
| **repo** | `mixpay-terraform` |
| **primary interface** | `modules/container_app` |

---

## problem

Azure Container Apps deployment modules.

---

## design summary

Implementation per mixpay-terraform. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
