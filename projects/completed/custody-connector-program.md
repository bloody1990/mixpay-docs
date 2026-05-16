# Project: Custody connector program (in progress)

| field | value |
|-------|-------|
| **status** | 🟡 2025–2026 |
| **sponsor** | @ben |
| **eng lead** | @oleg @ivana |
| **TDDs** | TDD-028–TDD-032, TDD-053 |

---

## objective

Enterprise merchants (Acme, PayrollChain, Vega pipeline) pay from Fireblocks/Copper/BitGo/Anchorage without manual exports.

---

## delivered

| connector | upstream API | client |
|-----------|--------------|--------|
| fireblocks | `POST /v1/transactions` | acme prod |
| copper | stub | sales package Q2 |
| bitgo | `sendcoins` stub | — |
| anchorage | v2 transactions stub | vega blocker |
| safe | Safe Transaction Service | acme ops wallet |

---

## legal

custody-vs-orchestration-legal-memo — merchant retains custody; MixPay is agent.

---

## 2026 Q2 goals

- copper production template
- anchorage DD for vega
- bitgo payrollchain path

_spec: ../specs/wallet-custody-upstream-apis.md_
