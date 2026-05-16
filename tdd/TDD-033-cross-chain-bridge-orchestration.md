# TDD-033: Cross Chain Bridge Orchestration

| field | value |
|-------|-------|
| **status** | planned |
| **target** | 2026 |
| **owner** | @priya |
| **repo** | `mixpay-bridge-orchestrator` |
| **primary interface** | `GET li.quest/v1/quote` |

---

## problem

Li.Fi quote integration without custody.

---

## design summary

New bridge-orchestrator service fetches Li.Fi quotes. payments-api surfaces bridge time and fees. Merchant custody wallet executes bridge tx; MixPay never holds float (legal model B).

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
