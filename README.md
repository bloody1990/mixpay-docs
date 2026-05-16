mixpay internal docs

wiki export is messy, sorry. if something contradicts another doc, trust the newer slack thread or ask in #engineering.

---

## company & business

- about — metrics, leadership, quick client list
- history — year by year (@elena)
- business model — ICP, revenue, strategy pillars
- mission & values
- org chart (jan 2026, might be stale)
- people directory — **names, @slack, teams, tags**
- teams & squads — charters, channels, rituals
- merchant clients — **pretend customers, tiers, AE/eng owners**
- town halls — all-hands notes

### OKRs (quarterly — start here)

**Definitions & metrics glossary:** company/okrs/definitions-and-metrics.md — read before interpreting ARR, NRR, CAC, confidence colors, tier definitions.

Each quarter has **financial, business, marketing, design, compliance, people, technical** sections with **"why"** narratives per objective.

| year | rollup | quarters |
|------|--------|----------|
| 2022 | rollup | Q2 Q3 Q4 |
| 2023 | rollup | Q1–Q4 |
| 2024 | rollup | Q1–Q4 |
| 2025 | rollup | Q1–Q4 |
| 2026 | rollup | Q1 Q2 |

Index + process: company/okrs/README.md  
Technical delivery index: company/okrs/technical-delivery-index.md

### annual & quarterly plans

- 2022
- 2023
- 2024
- 2025
- 2026
- 2026 Q1 operating plan

### pivots

folder: company/pivots/
- 2022 b2b
- 2023 exchange orchestration
- 2024 fiat ramp killed
- 2025 platform microservices notes

---

## policies

people team owns these — ping @helene for questions

- security policy 2025 in policies/ (older copies in policies/archived/)
- remote work, expenses, code of conduct, etc.

---

## engineering

- architecture overview — redis section might be wrong
- service catalog
- REST guide
- ADRs in architecture/adr/

---

## specs

- payment links (v1 jwt era + v2)
- conversion + fees — token-conversion-v2, fee-engine-v2
- **bridging & swaps** — CEX convert + Li.Fi bridge plan
- exchange connectors
- exchange upstream APIs — **real Binance/Coinbase/Kraken/OKX/Gemini/etc. paths**
- wallet & custody upstream APIs — Fireblocks, WC, Safe, BitGo
- wallet connector v1 (socket.io plan we didn't build)
- multi-chain-support-draft — superseded by bridging-and-swaps.md mostly

---

## legal & regulatory

@amira owns — legal/README.md

- regulatory landscape
- travel rule
- AML/KYC
- MiCA readiness
- bridge/swap legal gate
- vendor DD index

---

## technical design documents (TDD)

**55+ TDDs** — tdd/README.md (includes TDD-059 payer checkout)

categories: platform core, 9 exchange connectors, 5+ wallet/custody connectors, bridging/swaps, compliance, infra, future projects.

---

## project plans

- projects/README.md
- **completed:** conversion v2, exchange program, custody, monolith off, fee engine
- **planned:** cross-chain pilot, bridge orchestrator, 0x DEX, shared go SDK
- **in progress:** kraken/gemini hardening
- **in progress (large):** payer-checkout-program-2026 — **36 docs** (catalog, checkout wizard, proxy, edge routing, auth per provider)

---

## onboarding

- engineer checklist
- local dev — ports may be wrong
- archived 2022 doc — ignore mongo

---

## other

| folder | contents |
|--------|----------|
| retros/ | end of year squad notes |
| rfc/ | design docs, some dead |
| blog/internal/ | pivot + monolith posts |
| incidents/ | postmortems |
| product/ | old roadmaps |
| sales/ | positioning by era |

---

last bulk export mar 22 2026. fixes welcome, no style guide enforced.

**new hires start here:** about → business model → people directory → your squad in teams.md → local dev (verify ports with squad lead).
