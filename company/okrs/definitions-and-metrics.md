# OKR definitions & metrics glossary

**owner:** @jana · **finance defs:** @tomás · **last updated:** apr 2026  
Read this before interpreting any quarterly OKR export. Numbers are **internal directional** unless marked audited.

---

## OKR framework

### Objective (O)

An **Objective** is a qualitative, ambitious outcome we want this quarter. It should be memorable enough that squad leads can repeat it in standup without reading the doc.

**Good objective:** "Become the default treasury orchestration layer for EU mid-market" — directional, motivates tradeoffs.  
**Bad objective:** "Ship 14 tickets" — that's a task list, not an outcome.

Objectives are labeled by function:

| prefix | function | example |
|--------|----------|---------|
| O-B | business / GTM | enterprise logos |
| O-M | marketing | MQLs, brand |
| O-D | design | UX, design system |
| O-P | product (rolled up) | feature GA |
| O-T | technical / engineering | connector prod |
| O-F | finance | margin, burn |
| O-C | compliance / legal | travel rule, DD |
| O-Pe | people / ops | hiring, retention |
| O-S | support / CS | CSAT, tickets |
| O-Pa | partnerships | ISV, co-marketing |

### Key Result (KR)

A **Key Result** is measurable evidence the objective was achieved. Each KR has:

- **target** — committed number or date at quarter start
- **actual** — end-of-quarter (or monthly pulse)
- **owner** — one @slack handle accountable
- **confidence** — 🟢 on track · 🟡 at risk · 🔴 off track (updated monthly)

**Rules (@elena, 2024 offsite):**

1. 3–6 KRs per objective (we often break this — see Q1 2026)
2. KRs should be outcomes, not outputs where possible ("merchants using conversion 25%" not "merge PR 884")
3. If legal blocks a KR, mark 🔴 and link compliance ticket — don't quietly drop
4. Carried-over KRs must say **carryover from Qn** in spreadsheet comment

### Confidence colors

| color | meaning | when to use |
|-------|---------|-------------|
| 🟢 Green | ≥80% likely to hit target at current trajectory | default if on track |
| 🟡 Yellow | 50–80% or dependency risk | escalate in `#okr-monthly` |
| 🔴 Red | <50% or blocked | owner posts mitigation plan |

**Note:** confidence is owner judgment, not a formula. @jana audits outliers.

---

## Financial metrics

### ARR (Annual Recurring Revenue)

**Definition:** Monthly recurring revenue components × 12, **€**, internal model. Includes platform fees, enterprise minimums, premium support contracts. Excludes one-time setup fees and pass-through volume.

**Why it matters:** Board primary growth metric. @tomás rolls up from CRM + billing export; @eva reconciles quarterly.

**Caveat:** "ARR run-rate" in Jan–Mar uses Dec volume × take rate — can over/under-shoot if seasonality (Helix launches).

### Recognized revenue

**Definition:** Revenue booked in period per accounting policy (€), not cash collected. Conversion spread recognized at quote execution.

**Differs from ARR:** includes one-time setup, true-ups, credits.

### Monthly volume ($)

**Definition:** Total USD notional of crypto **processed** through MixPay orchestration (transfers + payment link settlements + conversion notional). Internal dashboard; not audited.

**Does not mean:** we touched that USD in custody — funds move at merchant exchange/custody.

### Gross margin %

**Definition:** (Recognized revenue − direct COGS) / recognized revenue. COGS includes Azure infra allocable to processing, third-party API costs, support alloc for T1.

**Target arc:** 54% (2024) → 58% (2025) → 62% (2026 plan).

### Net burn (€/mo)

**Definition:** Cash operating outflows − cash inflows, monthly average. Excludes financing (seed extension).

**Runway:** cash / avg burn — board wants 18+ mo through profitability path 2027.

### Effective take rate (bps)

**Definition:** Platform revenue / volume × 10,000. Blends headline 80–120 bps with enterprise discounts and nonprofits.

**Why it drifts:** T1 mins, conversion attach, OpenAid tier.

### CAC (Customer Acquisition Cost)

**Definition:** (Sales + marketing spend attributable) / new **paying** merchants in period. Blended across inbound and outbound.

**Target:** <€580 in 2026 plan — missed Q1 2026 at €612 (ABM experiment).

### LTV/CAC

**Definition:** Modeled lifetime gross profit / CAC using 24-mo retention curve. @tomás owns spreadsheet — **not** for external quotes.

### NRR (Net Revenue Retention)

**Definition:** (Starting cohort revenue + expansion − churn − contraction) / starting cohort revenue for the quarter.

**>100%** means expansions beat churn — critical for enterprise motion.

### ACV (Annual Contract Value)

**Definition:** Expected € annual value of a deal (platform + mins + support). Pipeline reported as sum of qualified ACV × stage weight.

---

## Business & GTM metrics

### Merchant tiers (T1 / T2 / T3)

| tier | volume/mo | sales motion |
|------|-----------|--------------|
| T1 enterprise | >$2M (grandfathered exceptions) | named AE + CSM |
| T2 growth | $200k–$2M | AE or CS shared |
| T3 smb | <$200k | self-serve + email |

See ../clients.md.

### MQL (Marketing Qualified Lead)

**Definition:** Contact that met scoring threshold (company size, crypto volume estimate, role) and requested demo or downloaded gated asset.

**Not:** every webinar registrant — @luca applies scoring rules in HubSpot (notion link dead).

### Pipeline coverage

**Definition:** Weighted pipeline € ACV / quarterly new ARR target. Target **3×** for enterprise quarter.

### Sales cycle (days)

**Definition:** First qualified meeting → signed contract. Outliers (Vega 9mo+) excluded from mean in board deck.

### Logo churn vs revenue churn

**Logo churn:** merchant count lost. **Revenue churn:** € ARR lost — T1 logo churn hurts more.

---

## Product & technical metrics

### Transfer success rate

**Definition:** Transfers reaching `submitted` or `completed` / total transfer attempts, excl. merchant validation errors.

**SLO:** 99.3% Q2 2026 target for prod connectors.

### p95 / p99 latency

Quote and checkout endpoints — measured Datadog APM prod. Staging excluded unless incident-related.

### Monolith traffic %

**Definition:** % of merchant API requests still proxied to `mixpay-api-legacy`. **0%** achieved 2025-11-12.

### Connector prod checklist

@dimitar's 80-item list: DD folder, upstream API mapping, 429 handling, runbook, on-call — **prod label** in Salesforce requires 100%.

---

## Compliance & legal metrics

### Vendor DD (due diligence)

Folder per exchange/custody/bridge in drive. **Complete** = legal + security + commercial sign-off @petra @amira.

### Travel rule compliance rate

% in-scope transfers with complete IVMS101 fields before submit. T1 target 100% by Q2 2026.

### SOC2

Type I (2023) vs Type II (2025) — controls mapped in TDD-041. Minor finding 2025: log retention gap.

---

## Design metrics

### Design system coverage

% of production UI components using `MixPay-DS` figma tokens — @yasmin audits quarterly.

### Usability test sessions

Moderated 45-min sessions with merchants — findings logged in Dovetail (export incomplete).

---

## People metrics

### Regrettable attrition

Voluntary departures of performers we'd rehire. Target 0 most quarters.

### Time to fill (days)

Requisition open → signed offer. 2026 senior backend: target <75 days.

---

## how to read a quarterly OKR page

1. **Quarter snapshot** — narrative context (read first)
2. **Financial scorecard** — did we afford the bets?
3. **Objectives by function** — each O has **why** paragraph + KRs
4. **Technical OKRs** — eng delivery detail
5. **Monthly pulse** — trajectory
6. **Risks & carryover** — what rolls to next quarter

---

_discrepancies with @jana spreadsheet: wiki export lags 1–2 weeks · trust spreadsheet for board_
