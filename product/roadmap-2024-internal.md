# Product Roadmap 2024 — Internal

**Owner:** Marco Santos (PM), Elena Vasquez (Compliance/Product)  
**Last updated:** December 2024 (final retrospective version)  
**Status:** Complete (year end)  
**Note:** This is the retrospective version — priorities evolved significantly during the year. Original January plan is in Google Drive: Product/Roadmaps/2024-Jan-Original.

---

## Context

2023 ended with the C# payments-api at 60% feature parity with the Node.js monolith, two exchange connectors live (Binance, Kraken), 140 merchants, and SOC 2 Type I certified. The Node.js monolith was still running but all new development was happening in C#.

2024 was supposed to be the year we killed the monolith. We were 2 quarters late.

---

## Q1 2024

### Delivered

**Coinbase Advanced Trade connector**  
Owner: Priya, Dimitar  
Merchants on Coinbase had been waiting. Velox Finance was the loudest. Shipped in February.  
Note: Coinbase's OAuth flow required a dedicated callback service. Jan stood it up in two days. It's currently a separate Azure Container App with no tests. (TD-010)

**Conversion v1 (beta)**  
Owner: Viktor, Marco  
Basic conversion: merchant gets USDC, we auto-convert to EUR at settlement using live rates from the pricing service. Beta with 5 merchants. Many rough edges (rate display lag, no quote locking, conversion failures not properly surfaced to merchant). Elena's note: "functional, not ready for growth push."

**SOC 2 Type II audit preparation**  
Owner: Elena, Rauf  
Prepared evidence packages, remediated the medium-severity findings from the 2024 pentest. The audit itself started in Q4.

### Slipped to Q2

**Fee engine v2** — complexity underestimated (Dimitar was on sick leave for 3 weeks). Slipped to Q3.  
**Self-serve webhook management UI** — deprioritized in favor of Coinbase connector. Marco.

---

## Q2 2024

### Delivered

**Fee engine v2**  
Owner: Viktor  
Finally shipped in May. Removed the `switch` statement of shame. Enterprise custom fee tiers via `client_fee_overrides`. The regression (INC-067) was caught in monthly reconciliation — see the post-mortem doc.

**Merchant dashboard v2 (frontend)**  
Owner: Sara (started April 2024), Marco  
New dashboard with real transfer history, balance view, and webhook management. Sara shipped the core in 8 weeks. Transfer table with status badges, payment link management, conversion toggle.

**Webhook management UI**  
Owner: Sara  
Endpoints, test delivery, log view, retry trigger. Merchants had been emailing CS every time they wanted to change a webhook URL. Now self-serve.

**INC-067 remediation + fee engine hardening**  
See blog post. Added TestContainers to the fee calculation test suite.

### Slipped to Q3

**Fiat ramp deprecation** — dependencies still lingering in admin-api. Pushed to Q3.  
**Kraken withdrawal review handling** — Kraken started requesting manual review for some large withdrawals. We had no workflow for this. Jan built a workaround (alert to Slack, manual approval). Proper solution deferred.

---

## Q3 2024

### Delivered

**Node.js monolith — Phase 1 kill (75% feature parity)**  
Owner: Dimitar, Viktor, Priya  
The monolith kill project hit 75% parity. Authentication, payment links, transfers, webhooks, and basic admin all running in C#. Three remaining services still in Node.js: notifications pipeline, the fiat ramp (being killed, not ported), and the legacy invoice export.

**Fiat ramp shutdown**  
Owner: Marco, Viktor  
12 merchants were using the fiat ramp. 9 migrated to our EUR settlement flow. 3 churned (too small to worry about — they wanted a consumer-facing product we're not building). Shut down October 1. Removed all fiat ramp code from the monolith. Grade: 1.0 (OKR).

**ComplyAdvantage evaluation**  
Owner: Elena  
Evaluated ComplyAdvantage, Chainalysis, and TRM Labs for transaction screening. Decision: ComplyAdvantage for entity screening, defer blockchain analytics. Contract in procurement.

**SOC 2 Type II — audit period**  
The 6-month audit observation period ran Q2–Q3. No major findings.

### Slipped to Q4

**Conversion v2 (full)** — conversion v1 was still too rough for the growth push. Marco deprioritized it to address reliability concerns.  
**Kraken withdrawal review workflow** — Jan's Slack workaround is technically debt now (TD-009).

---

## Q4 2024

### Delivered

**Node.js monolith — Phase 2 (96% feature parity)**  
Viktor and Dimitar finished the major remaining ports in November. The monolith was put in read-only mode for new feature development. Only the legacy invoice export endpoint was still live (merchants with old integrations).

**SOC 2 Type II certification**  
Report issued December 2024. 0 exceptions. Elena's work.

**Redis re-added (ADR-019)**  
After 6 months of p99 degradation, Markus agreed to re-add Redis. Went in October. INC-054 closed.

**Copper custody connector (alpha)**  
Owner: Priya  
Enterprise merchants (Meridian Capital) needed Copper as an alternative to Fireblocks. Alpha with Meridian in November. Full support Q1 2025.

### Did not ship

**Conversion v2** — second slip. Pushed to Q1 2025. This became the 0.0 OKR grade for 2025.  
**Self-serve onboarding** — not started. Added to 2025 priorities.

---

## Year-end summary

| Initiative | Status | Notes |
|------------|--------|-------|
| Coinbase connector | Shipped Q1 | |
| Fee engine v2 | Shipped Q2 | INC-067 regression |
| Dashboard v2 | Shipped Q2 | Sara's first major ship |
| Fiat ramp shutdown | Shipped Q3 | Clean exit, minor churn |
| Monolith 75% | Q3 | Still running |
| SOC 2 Type II | Q4 | No exceptions |
| Monolith 96% | Q4 | Killed November 2025 |
| Conversion v2 | Not shipped | 2× slip |
| Self-serve onboarding | Not started | 2025 priority |

**Merchants at year end:** ~210 (target was 210 — exactly hit)  
**ARR at year end:** ~€1.8M (strong from enterprise contracts)  
**C# migration:** 96% parity — monolith on life support  

---

## What we learned

**Good:** Shipping the fiat ramp shutdown cleanly was underrated. We had debated it for a year. Just doing it freed up significant engineering attention.

**Bad:** Conversion v2 slipped twice because we kept trying to ship it while the monolith migration was running. We should have serialized better or put more people on conversion.

**Ugly:** The fee engine v2 regression (INC-067) was embarrassing. Viktor's post-mortem is good reading. The TestContainers work that came out of it is the right investment.

**Systemic:** We don't have a good process for managing technical dependencies between the monolith and the new C# services. Things like `enterprise_billing_agreements` sitting in the DB but not in any entity model are a category of problem we'll see again if we don't do the cleanup pass Viktor is planning.
