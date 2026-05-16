# TDD-017: Coinbase Advanced Trade Connector

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @georgi |
| **repo** | `mixpay-exchange-coinbase` |
| **primary interface** | `/api/v3/brokerage/withdrawals` |

---

## problem

Coinbase brokerage withdrawals and convert.

---

## design summary

Implementation per mixpay-exchange-coinbase. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
