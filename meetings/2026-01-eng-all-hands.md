# Engineering All-Hands — January 2026

**Date:** 2026-01-14  
**Facilitator:** Markus  
**Notes:** Ingrid  
**Attendees:** All engineering (~18 people) + Elena, Marco, Tomás, Nadia

---

## 2025 Retro Highlights (Markus)

Markus walked through the year:

- **Monolith is dead.** Nov 12, 2025. "Four years of Node.js, gone. Viktor and Dimitar made this happen. Genuinely proud of how clean that migration went."
- Conversion v2 slipped to Q1 2026. "Not happy about it, but the right call to prioritize monolith traffic migration." Viktor noted that shipping both in parallel would have been a mistake.
- **€2.3M ARR** — exceeded target. 4 enterprise contracts. Tomás confirmed we're on the path to profitability in 2027.
- SOC 2 Type II certified in Q3. Rauf acknowledged.

---

## Berlin + Sofia teams merged under one VP (Markus)

Effective January 2026, the previous split structure (Berlin team under Markus, Sofia team under Dimitar as "tech lead") is replaced with a single engineering organization. Markus is VP Engineering for both offices. Dimitar remains platform tech lead.

This was driven by: growing team size, need for unified roadmap, and the fact that the Berlin/Sofia distinction was creating coordination overhead. "We are one team."

Questions from the room:
- **Q (Jan):** Does this affect the on-call rotation? **A (Markus):** No, stays the same.
- **Q (Priya):** Who owns the connector roadmap? **A (Priya + Markus):** Priya still owns connectors team, reporting to Markus.

---

## Q1 2026 Priorities

**1. Kraken connector (Priya)**
- Kraken connector in staging, targeting production end of January
- Helix and CryptoFlow GmbH have Kraken accounts and are waiting

**2. Self-serve onboarding (Marco + Viktor)**
- RFC-030 was approved in December
- Viktor + new hire (Sara, joining April) will build the backend components
- Marco owns the product spec
- Target: reduce onboarding from ~3 days to same-day for standard SMB cases

**3. Compliance service v2 (Elena)**
- Compliance case management moved to `compliance-service` for most cases in 2025
- Q1 goal: 100% of new cases through the service (legacy manual cases still exist)
- AML provider (ComplyAdvantage) contract pending — Elena is following up with legal

**4. Fee engine v2 validation (Viktor)**
- INC-067 (fee miscalculation for enterprise clients) resolved in February
- Viktor will add unit test coverage for enterprise fee overrides this quarter
- Weekly fee audit report now automated

---

## Architecture decisions open in 2026 (Markus)

- **Cross-chain settlement**: RFC-028 in draft. Decision needed Q2. "We are not building a bridge. The question is which partner we use."
- **Connector health scoring**: RFC-032 draft. Dimitar exploring. Nice-to-have but not blocking.
- **OKX connector**: Priya targeting Q2. "If Kraken goes well, OKX is straightforward."

---

## Team / culture (Nadia)

- 3 engineering hires approved for Berlin in 2026 (backend focus)
- Sara (senior backend, C#) starts April — will work on self-serve onboarding
- 1 compliance analyst hire (Berlin) — interviewing now
- Nadia: "If you know someone good, send a referral. We pay €3k referral bonus."

---

## Misc

- Ingrid will update the architecture docs to fix the Redis/system-overview inconsistency this quarter. (As of May 2026: not done yet. Still on her list.)
- The old fiat-ramp-experiment repo is archived — don't reference it in PRs or reviews.
- Slack channels: #engineering for general, #platform for infra/DevOps, #connectors for exchange work.

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| Kraken connector to prod | Priya | Jan 31 |
| Self-serve onboarding backend design | Viktor | Feb 15 |
| Update system-overview.md (Redis section) | Ingrid | Feb 28 |
| Fee engine unit tests | Viktor | Q1 end |
| ComplyAdvantage contract follow-up | Elena | Feb 1 |
