# TDD-054: Socket Bridge Failover

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @priya |
| **repo** | `mixpay-bridge-orchestrator` |
| **primary interface** | `socket.tech API` |

---

## problem

Socket.tech backup bridge quotes.

---

## design summary

Implementation per mixpay-bridge-orchestrator. Internal MixPay REST wraps upstream provider APIs documented in specs/. Error mapping and idempotency follow platform standards.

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
