# TDD-008: Notifications Webhook Delivery

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @ivana |
| **repo** | `mixpay-notifications-service` |
| **primary interface** | `POST /v1/webhooks/dispatch` |

---

## problem

Webhook dispatch with retries and delivery log.

---

## design summary

Implementation per mixpay-notifications-service. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
