# TDD-015: Internal Service Auth Keys

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @markus |
| **repo** | `all services` |
| **primary interface** | `middleware` |

---

## problem

X-MixPay-Service-Key replaces HMAC.

---

## design summary

Implementation per all services. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
