# Q3 2025 Product Review

**Date:** 2025-10-01  
**Facilitator:** Elena  
**Attendees:** Elena, Marco, Priya, Tomás, Markus (partial — joined last 20 min)  
**Notes:** Marco

---

## Conversion v2 — slipping to Q1 2026

Viktor presented a realistic assessment: conversion v2 cannot ship in Q4 2025 alongside the monolith traffic migration. Both are heavy C# track work and there's one C# team (Viktor + two engineers).

**Decision:** Conversion v2 de-prioritized to Q1 2026. Monolith kill stays as Q4 2025 priority.

**Impact:** 3 merchants (PayrollChain, Velox Finance, and one unnamed prospect) have been told conversion v2 is "coming soon" for 2 quarters. Marco to reach out with revised timeline.

Elena: "We need to stop saying 'coming soon' without a date. I'd rather give a realistic Q1 date and hit it."

---

## Nordledger — compliance escalation

Nordledger's CCO (David Reinholt) sent a formal request for compliance case documentation that should have been available through the admin portal but isn't yet. The compliance service launched in Q2 but the admin portal UI for case management is incomplete.

**Problem:** Elena's team is managing compliance cases manually via spreadsheet while the service is being built out. Nordledger wants to see a proper audit trail for their own regulatory reporting.

**Decision:** Marco will prioritize the compliance case admin UI in Q4. Elena will give Nordledger a manual export monthly until the UI is ready.

**Risk:** If Nordledger escalates further, this becomes a contract risk. Tomás noted Nordledger is €42k ARR. "Fix it before Q4 renewal conversation."

---

## Mobile SDK — formally deprecated

The `mixpay-mobile-sdk` repo (React Native, originally for the consumer wallet era) still has 2 merchants using it. Both have been on the "migrate to widget or REST API" path since Q2 2024.

**Decision:** Mobile SDK deprecated Q4 2025. CI will keep running until the last 2 merchants migrate. Priya will reach out to both merchants to agree on migration timeline.

Markus (joined): "We should have killed this in 2023."

---

## Roadmap reprioritization — Q4 2025

Removed from Q4:
- Conversion v2 (moved to Q1 2026)
- Snowflake evaluation (moved to 2026 — Tomás is fine with this)
- Connector health dashboard (moved to 2026 — Dimitar RFC in progress)

Kept for Q4:
- Monolith decommission (Nov target — still on track)
- Compliance service: 80% of new cases in service (vs 100% target — revised down)
- Kraken connector (Priya targets Nov/Dec, may slip to Q1)

Added to Q4:
- Compliance case admin portal UI (driven by Nordledger escalation)
- Fee engine v2 (moved up from Q1 2026 — PayrollChain is blocked on tiered fees)

---

## Commercial update (Tomás)

- ARR at €1.9M as of end of Q3
- 4 enterprise prospects in late-stage conversation (one is Velox Finance, now signed in Nov)
- Churn Q3: 2 SMB merchants (budget), 0 enterprise
- Gross margin improving as connector breadth increases (fewer manual interventions)

**Question from Elena:** Are we at risk of needing another funding round before 2027 profitability target? **Tomás:** "At current ARR trajectory, no. But we're not comfortable yet. Q1 2026 ARR milestone matters."

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| Reach out to PayrollChain / Velox on v2 timeline | Marco | Oct 7 |
| Nordledger monthly export (manual) | Elena | Oct 15 |
| Compliance case admin UI design | Marco | Oct 15 |
| Mobile SDK merchant outreach | Priya | Oct 14 |
| Fee engine v2 scope for Q4 | Viktor | Oct 8 |
