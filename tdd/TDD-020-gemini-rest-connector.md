# TDD-020: Gemini Rest Connector

| field | value |
|-------|-------|
| **status** | in-progress |
| **target** | 2026 |
| **owner** | @sara |
| **repo** | `mixpay-exchange-gemini` |
| **primary interface** | `/v1/withdraw/{currency}` |

---

## problem

Gemini withdraw and order/new.

---

## design summary

Implementation per mixpay-exchange-gemini. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
