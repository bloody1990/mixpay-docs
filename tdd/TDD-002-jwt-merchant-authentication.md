# TDD-002: Jwt Merchant Authentication

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @felix |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `POST /v1/auth/token` |

---

## problem

API key to JWT exchange for merchant dashboard and public API.

---

## design summary

Merchants exchange long-lived API keys for short-lived JWTs. SigningKey in appsettings; claims include client_id and scopes. Admin uses separate internal login.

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
