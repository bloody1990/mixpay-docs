# TDD-038: 0X Swap Api Integration

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @priya |
| **repo** | `mixpay-payments-api` |
| **primary interface** | `GET /swap/v1/quote` |

---

## problem

DEX quotes via 0x Swap API for EVM chains.

---

## design summary

For EVM same-chain swaps where exchange lacks pair, payments-api calls 0x GET /swap/v1/quote with taker address = merchant wallet. Requires legal addendum per merchant.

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
