# TDD-004: Fee Engine V2 Sql Schedules

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @priya |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `FeeCalculationService` |

---

## problem

Sql-backed fee schedules with bankers rounding and min platform fee.

---

## design summary

Fee schedules and tiers in SQL migrated from hardcoded v1. FeeCalculationService applies platform %, min fee, conversion spread bps. Admin CRUD via internal API.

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
