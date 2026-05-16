# TDD-027: Walletconnect V2 Sessions

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @ivana |
| **repo** | `mixpay-wallet-connector` |
| **primary interface** | `WalletConnect relay` |

---

## problem

WC pairing and session persistence.

---

## design summary

Implementation per mixpay-wallet-connector. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
