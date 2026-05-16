# TDD-001: Payment Links V2

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @jonas |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `POST /v1/payment-links` |

---

## problem

Merchant payment links with v2 REST routes replacing JWT URLs.

---

## design summary

Payment links v2 use opaque IDs stored in SQL with webhook status instead of signed JWT URLs. Checkout loads link metadata via GET /v1/payment-links/{id}. Supports multi-asset display and conversion attach at pay time.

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
