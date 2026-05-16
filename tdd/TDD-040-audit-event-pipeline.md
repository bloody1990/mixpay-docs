# TDD-040: Audit Event Pipeline

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @hugo |
| **repo** | `mixpay-data-exports` |
| **primary interface** | `POST /v1/exports/audit` |

---

## problem

Audit events to data-exports and SQL.

---

## design summary

Implementation per mixpay-data-exports. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
