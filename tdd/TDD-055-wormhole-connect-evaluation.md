# TDD-055: Wormhole Connect Evaluation

| field | value |
|-------|-------|
| **status** | rejected |
| **target** | 2026 |
| **owner** | @amira |
| **repo** | `n/a` |
| **primary interface** | `n/a` |

---

## problem

Wormhole rejected pending legal.

---

## design summary

Implementation per n/a. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
