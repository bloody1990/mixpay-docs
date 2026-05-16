# Product Roadmap 2025 — Internal

**Owner:** Marco Santos (PM), Elena Vasquez  
**Last updated:** December 2025 (retrospective)  
**Status:** Complete (year end)  
**Successor:** 2026 OKRs (see okrs/2026-okrs.md)

---

## Context going into 2025

- Node.js monolith at 96% parity, not yet killed
- Conversion v2 slipped twice — highest priority carryover
- 210 merchants, ~€1.8M ARR
- SOC 2 Type II certified
- Self-serve onboarding: not started but on the list
- Team: 18 people. Nadia hiring for: +1 backend (Berlin), +1 compliance analyst, +1 SRE (Jan was stretched)

The central tension in 2025 was killing the monolith vs. shipping product. Markus wanted the monolith dead. Marco wanted conversion v2 and self-serve onboarding. We tried to do both at the same time. The result was that the monolith died (November — great) and conversion v2 still didn't ship (embarrassing).

---

## Q1 2025

### Delivered

**Copper custody connector (full)**  
Owner: Priya  
Exited alpha with Meridian Capital. Two other enterprise clients onboarded. Full withdrawal + balance + health check support.

**Monolith kill — Phase 3: legacy invoice export ported**  
Owner: Viktor  
The last functional piece still running in Node.js. Ported to admin-api. Deployed. Node.js monolith officially in maintenance mode (no new deploys).

**Anchorage custody connector (alpha)**  
Owner: Priya  
Started at request of Meridian and one other enterprise client who uses Anchorage for SOC 2 / regulatory reasons. Alpha in March.

**Conversion v2 — kickoff**  
Owner: Viktor, Marco  
After two slips, Marco pushed for a clean-slate spec session. Three days, Marco + Viktor + Dimitar. Outcome: v2 was overscoped. We were building dynamic spread per client, multi-hop conversions, and real-time quote locking. None of that was needed for the merchants waiting. Rescoped to: quote with 60-second lock, flat spread by tier, EUR settlement only.

### Did not ship Q1

**Self-serve onboarding** — not started yet. Elena: "compliance design not done."  
**Kraken withdrawal review automation** — Jan on the monolith kill work, deferred.

---

## Q2 2025

### Delivered

**Conversion v2 — quote locking (beta)**  
Owner: Viktor  
Quote endpoint with 60-second lock, webhook on `conversion.completed` / `conversion.failed`. 12 merchants in beta. No major incidents. This was what merchants actually needed.

**Jan hired as SRE (full-time)**  
Jan Kovář joined May 2025. First two weeks: documented everything. Immediately started fixing the Datadog configuration Dimitar had set up but never finished. PagerDuty rotation set up properly for the first time.

**ComplyAdvantage integration started**  
Owner: Elena, Linh  
Not in production yet — integration work. ComplyAdvantage API for entity screening connected in staging.

**Anchorage custody connector (full)**  
Owner: Priya  
Exited alpha. Notable: Anchorage requires IP allowlisting — Jan handled the Azure NAT configuration.

### Did not ship Q2

**Conversion v2 — full launch to all merchants** — beta was stable but Marco held back the full launch pending load testing. Pushed to Q3.  
**Self-serve onboarding** — RFC-030 was drafted but not accepted yet.

---

## Q3 2025

### Delivered

**Conversion v2 — full launch**  
Owner: Marco, Viktor  
All merchants with conversion enabled. 82 merchants using conversion by end of Q3. Fee structure: 0.3% spread on BTC/ETH, 0.15% on stablecoins. Merchants can toggle on/off from dashboard.

**Nordledger compliance escalation — handled**  
Nordledger's compliance team flagged MiCA concerns and requested our CASP authorization status. Elena handled. Outcome: we disclosed the regulatory gap, committed to a timeline (see mica-compliance-gap-analysis.md). Nordledger accepted. Close call.

**Jan's Datadog build-out**  
New dashboards: connector health, ledger reconciliation, fee engine accuracy, transfer latency per connector. This has already caught two issues before they became incidents.

**RFC-030 accepted (self-serve onboarding)**  
December 2025. See spec: specs/self-serve-onboarding-flow.md.

**Kraken connector: withdrawal review workflow**  
Owner: Jan  
Finally built. Transfers flagged for Kraken manual review now go into a queue in admin-api instead of just firing to Slack. On-call gets a proper alert with context.

### Did not ship Q3

**Mobile SDK (React Native)** — Deprecated. Two merchants had asked for a mobile SDK in 2024. Neither of them followed up. We built a proof of concept. Marco killed it in the Q3 product review (see meeting notes). Good call.

---

## Q4 2025

### Delivered

**Node.js monolith — fully dead (November 12)**  
See Markus's internal blog post: `blog/internal/monolith-is-dead.md`. The last endpoint (a webhook retry handler that we'd overlooked) was ported on November 11. November 12: Markus shut down the Node.js Azure Container App, deleted the deploy slot, archived the repo. The team celebrated in #engineering.

**Sara hired (Senior C#, Berlin)**  
Sara joined April 2025 (wait — she started in April, had a 6-month ramp, fully contributing by Q4). She shipped the merchant dashboard v3 in Q4 — redesign with improved conversion flow UX and real-time transfer status without page refresh.

**Dashboard v3**  
Owner: Sara, Marco  
New transfer status page using SSE for live updates (no more polling on pending transfers — the TanStack Query polling was a stop-gap, now replaced for status updates specifically). Payment link QR code generation. Conversion widget redesigned.

**Ledger reconciliation — daily automated report**  
Owner: Viktor  
Nightly job runs reconciliation report, alerts in #ops-alerts if unreconciled entries. Caught one discrepancy in November (M-011, small delta from a reversal timing issue — resolved manually).

### Did not ship Q4

**Conversion v2 — per-client spread config** — Dimitar's backlog item. Not shipped. Enterprise clients are still on manually negotiated terms.  
**Self-serve onboarding** — RFC accepted but development not started until 2026 (Viktor busy with dashboard v3 backend).

---

## Year-end summary 2025

| Initiative | Status |
|------------|--------|
| Conversion v2 | Shipped Q3 |
| Monolith killed | November 12 |
| Anchorage connector | Shipped Q1 |
| Jan (SRE) hired | May |
| SOC 2 continuous | On track |
| Self-serve onboarding | RFC accepted, dev Q1 2026 |
| Mobile SDK | Deprecated (good call) |
| ComplyAdvantage | Partial (staging only) |
| Per-client spread | Not shipped |

**Merchants at year end:** 320 (target was 300 — slightly exceeded)  
**ARR at year end:** ~€2.3M (target was €2.5M — missed, see OKR)  
**Team size:** 22 people

---

## The conversion v2 story

It finally shipped in Q3. Two full years after it was first identified as the most important missing feature (user research, 2022). The reasons for the delay:

1. 2022: We couldn't build it properly without the pricing service (no stable rates)
2. 2023: The C# migration consumed most of Viktor's time
3. 2024: Two slips due to overscoping + monolith dependencies
4. 2025 Q1: Rescoped to the right thing. Built in 6 weeks.

The lesson Marco keeps repeating: **we should have built the simple version in 2023**. The "right architecture" isn't worth 18 months of waiting.

---

## What we got wrong

**Conversion v2 scope creep:** We built the version merchants needed in 6 weeks when we stopped trying to build the version we thought they'd eventually want. Ship the simple thing.

**Mobile SDK:** We built a prototype for two merchants who never followed up. Sunk cost on something nobody wanted. Marco's note: "I should have killed this 6 months earlier."

**Onboarding bottleneck:** Self-serve onboarding is a 2025 RFC with 2026 delivery. That's a year from decision to ship. Too slow. The compliance design was blocking — Elena didn't have bandwidth with the Nordledger escalation and MiCA work.

## What went right

**Jan's hire:** Transformative. The observability we have now vs. a year ago is completely different. We would have had two more incidents without the improved Datadog coverage.

**Monolith death:** Three years of planning, one year of execution, done. Clean. The codebase is now entirely legible.

**Conversion revenue:** Conversion fees are now ~18% of total revenue. The product that was identified as critical in 2022 is now a meaningful business line.
