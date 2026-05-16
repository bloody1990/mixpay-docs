# Project: Payer Checkout & Integration Catalog Program (2026)

| field | value |
|-------|-------|
| **status** | 🟡 in progress — GA target 2026 Q2 |
| **project code** | MPAY-PCP-2026 |
| **sponsor** | @elena (CPO) |
| **eng lead** | @jonas |
| **design** | @yasmin |
| **connectors** | @markus, @georgi |
| **platform** | @kristjan, @rasmus |
| **compliance** | @amira |
| **TDD** | TDD-059 |
| **repos** | mixpay-integrations-catalog, mixpay-checkout-orchestrator, mixpay-proxy-gateway, mixpay-edge-gateway, mixpay-payments-api, mixpay-frontend, mixpay-database |

---

## executive summary

Merchants send **payment links**; **payers** (end customers) must pay using the wallet or exchange they already use — Binance, Coinbase, MetaMask, Kraken, Fireblocks, WalletConnect — without onboarding to MixPay. This program delivers:

1. A **canonical integration catalog** shared across services  
2. A **multi-step checkout** (amount → provider → auth → confirm)  
3. **Orchestrated auth** with provider-specific steps and frontend polling  
4. **Proxy egress** so exchange OAuth/API traffic does not burn MixPay datacenter IPs  
5. **Edge routing** with generic request context for observability and fraud signals  

Estimated eng: **14 person-weeks** (connectors 6, platform 4, product/frontend 4). Legal review complete for v1 scope (no new custody).

---

## document register (attachments)

All files live under `attachments/` unless noted.

| # | document | owner | version | last updated |
|---|----------|-------|---------|--------------|
| 01 | charter.md | @elena | 1.2 | 2026-01-10 |
| 02 | prd-payer-checkout.md | @elena | 2.0 | 2026-02-18 |
| 03 | integration-catalog-spec.md | @markus | 1.0 | 2026-01-22 |
| 04 | auth-flows-master-matrix.md | @georgi | 1.1 | 2026-02-05 |
| 05 | auth-flow-binance-deep-dive.md | @georgi | 0.9 | 2026-02-12 |
| 06 | auth-flow-coinbase-oauth.md | @georgi | 1.0 | 2026-02-12 |
| 07 | auth-flow-wallets-metamask-wc.md | @priya | 0.8 | 2026-02-20 |
| 08 | auth-flow-custody-fireblocks.md | @oleg | 0.7 | 2026-03-01 |
| 09 | proxy-egress-strategy.md | @kristjan | 1.0 | 2026-01-28 |
| 10 | proxy-vendor-evaluation-brightdata-oxylabs.md | @kristjan | 0.5 | 2026-02-01 |
| 11 | edge-gateway-routing-spec.md | @rasmus | 1.0 | 2026-02-15 |
| 12 | request-context-intel-gathering.md | @kristjan | 0.9 | 2026-02-15 |
| 13 | api-contracts-checkout-v1.md | @jonas | 1.0 | 2026-03-05 |
| 14 | openapi-delta-notes.md | @jonas | 0.3 | 2026-03-05 |
| 15 | frontend-ux-spec.md | @yasmin | 1.1 | 2026-02-25 |
| 16 | frontend-copy-and-localization.md | @luca | 0.6 | 2026-03-02 |
| 17 | sequence-diagrams-checkout.md | @jonas | 1.0 | 2026-03-08 |
| 18 | data-model-checkout-sessions.md | @hugo | 1.0 | 2026-01-20 |
| 19 | security-threat-model.md | @amira | 0.8 | 2026-02-28 |
| 20 | compliance-payer-flow-memo.md | @amira | 1.0 signed | 2026-02-10 |
| 21 | ops-runbook-checkout.md | @tomás | 0.9 | 2026-03-10 |
| 22 | incident-playbook-auth-failures.md | @tomás | 0.7 | 2026-03-10 |
| 23 | rollout-phases-and-feature-flags.md | @rasmus | 1.0 | 2026-03-12 |
| 24 | qa-test-plan-e2e.md | @nadia | 1.0 | 2026-03-14 |
| 25 | analytics-events-taxonomy.md | @luca | 0.8 | 2026-03-01 |
| 26 | slo-and-error-budgets.md | @kristjan | 0.5 | 2026-03-08 |
| 27 | decision-log.md | @jana | living | 2026-03-15 |
| 28 | RACI.md | @jana | 1.0 | 2026-01-12 |
| 29 | budget-vendors-and-egress-costs.md | @eva | 0.4 | 2026-02-20 |
| 30 | meeting-kickoff-2026-01-14.md | @elena | notes | 2026-01-14 |
| 31 | meeting-design-review-2026-02-03.md | @yasmin | notes | 2026-02-03 |
| 32 | meeting-eng-sync-2026-03-11.md | @jonas | notes | 2026-03-11 |
| 33 | meeting-proxy-vendor-call-2026-02-01.md | @kristjan | notes | 2026-02-01 |
| 34 | open-questions-and-risks.md | @jana | living | 2026-03-15 |
| 35 | merchant-facing-changelog-draft.md | @luca | draft | 2026-03-12 |
| 36 | acme-pilot-checklist.md | @klara | 0.9 | 2026-03-13 |

**Architecture:** `mixpay-docs/architecture/payer-checkout.md`  
**TDD:** `mixpay-docs/tdd/TDD-059-payer-checkout-integrations.md`

---

## milestone timeline

| milestone | target | status |
|-----------|--------|--------|
| M0 — charter + PRD sign-off | 2026-01-15 | ✅ |
| M1 — catalog + DB migration | 2026-01-31 | ✅ |
| M2 — orchestrator + proxy (dev) | 2026-02-28 | ✅ |
| M3 — edge gateway + frontend wizard | 2026-03-15 | 🟡 |
| M4 — Acme pilot (3 merchants) | 2026-04-01 | ⬜ |
| M5 — GA all EU merchants | 2026-05-15 | ⬜ |
| M6 — auth hardening (real OAuth) | 2026 Q3 | ⬜ |

---

## squad allocation (2026 Q1–Q2)

| squad | allocation | focus |
|-------|------------|-------|
| @connectors | 60% | catalog, per-provider auth, proxy integration |
| @payments-core | 25% | sessions table, execute-transfer |
| @platform | 30% | edge-gateway, terraform path rules |
| design | 40% | checkout UI, trust badges |
| compliance | 15% | payer flow memo, trust copy |

_allocation sums >100% — contractors overlap Q2; see budget doc 29_

---

## dependencies

| dependency | team | risk |
|------------|------|------|
| Payment links v2 (TDD-001) | payments | low — shipped |
| Service mesh events (TDD-057) | platform | med — dual-write audit |
| On-chain resolution (TDD-058) | connectors | low — parallel track |
| Trust badges legal | compliance | med — blocks marketing copy |
| Binance API key policy change | external | high — monitor status page |

---

_slack: #proj-payer-checkout · jira board MPAY-PCP · notion mirror (stale)_
