# TDD-018: Kraken Rest Connector

| field | value |
|-------|-------|
| **status** | in-progress |
| **target** | 2026 |
| **owner** | @chen |
| **repo** | `mixpay-exchange-kraken` |
| **primary interface** | `/0/private/Withdraw` |

---

## problem

Kraken private Withdraw and AddOrder.

---

## design summary

Implementation per mixpay-exchange-kraken. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
