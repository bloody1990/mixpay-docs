# TDD-028: Fireblocks Custody Connector

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2025 |
| **owner** | @oleg |
| **repo** | `mixpay-custody-fireblocks` |
| **primary interface** | `POST /v1/transactions` |

---

## problem

Fireblocks transaction API for vault transfers.

---

## design summary

Python FastAPI wrapper calls Fireblocks POST /v1/transactions with EXTERNAL destination. Vault accounts listed for merchant onboarding. Service key auth inward from payments-api.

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
