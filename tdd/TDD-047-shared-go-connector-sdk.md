# TDD-047: Shared Go Connector Sdk

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @chen |
| **repo** | `mixpay-connector-sdk-go` |
| **primary interface** | `module` |

---

## problem

Extract auth, http, metrics for go exchanges.

---

## design summary

Implementation per mixpay-connector-sdk-go. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
