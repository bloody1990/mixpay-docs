# Project: Cross-chain pilot 2026 (planned)

| field | value |
|-------|-------|
| **status** | 📋 planned H2 2026 |
| **sponsor** | @elena |
| **eng lead** | @priya |
| **TDDs** | TDD-033, TDD-035, TDD-046, TDD-054 |
| **legal gate** | bridge-swap-regulatory-review — decision **2026-06-30** |

---

## objective

Limited pilot: payer on chain A → merchant receives on chain B via **third-party bridge quote**, merchant wallet executes.

---

## scope (pilot)

- chains: Ethereum mainnet ↔ Polygon (USDC)
- bridge: Li.Fi primary, Socket failover
- merchants: Acme opt-in only
- no MixPay hot wallet

---

## technical milestones

| # | milestone | target |
|---|-----------|--------|
| 1 | legal model B approved | jun 2026 |
| 2 | mixpay-bridge-orchestrator service | jul 2026 |
| 3 | `crossChain: true` on quote API | aug 2026 |
| 4 | checkout bridge disclosure UI | aug 2026 |
| 5 | acme pilot traffic | sep 2026 |

---

## out of scope

- Wormhole (TDD-055 rejected)
- omnibus interim custody (TDD-050 rejected)

_spec: ../specs/bridging-and-swaps.md_
