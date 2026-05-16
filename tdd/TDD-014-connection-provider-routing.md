# TDD-014: Connection Provider Routing

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2026 |
| **owner** | @jonas |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `ExchangeClient WalletClient` |

---

## problem

Generic routing by Connections.Type and Provider.

---

## design summary

Implementation per mixpay-payments-api. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
