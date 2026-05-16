# TDD-042: Staging Prod Parity

| field | value |
|-------|-------|
| **status** | in-progress |
| **target** | 2026 |
| **owner** | @liis |
| **repo** | `mixpay-terraform` |
| **primary interface** | `env vars` |

---

## problem

Connector URL parity after MPAY-INC-88.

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
