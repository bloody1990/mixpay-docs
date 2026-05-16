# User Research: Enterprise Merchants — Q2 2024

**Author:** Marco Santos  
**Date:** April–May 2024  
**Participants:** 6 enterprise merchants (anonymized E-A through E-F)  
**Method:** 60-minute structured interviews + async survey (11 respondents total)  
**Context:** We had ~8 enterprise clients (€50k+ ARR). We were considering an "enterprise tier" with differentiated features and pricing. This research was to understand what enterprise buyers actually needed vs. what we assumed they needed.

---

## Selection criteria

"Enterprise" defined for this study as: primary business is in traditional finance, crypto-native fintech, or high-volume SaaS; annual transaction volume >€1M; active 6+ months; MixPay is a meaningful part of their payment infrastructure, not a side experiment.

Selected participants: Nordledger (E-A), Meridian Capital (E-B), Velox Finance (E-C), PayrollChain (E-D), two anonymized participants who requested anonymity (E-E, E-F — both crypto-native finance companies, one German, one Dutch).

---

## Key findings

### 1. Compliance posture is a buying criterion, not a nice-to-have

Five of six enterprise participants raised compliance unprompted. This was not a single question about it — they raised it as part of how they described their decision to work with us, or their concerns about continued use.

**Quote (E-A, Nordledger, compliance lead):** "We did a vendor risk assessment before going live with you. Honestly, it was thin — SOC 2 Type I, a PDF of your AML policy, a call with Elena. We passed you based on Elena's credibility. If you weren't actively pursuing MiCA and CASP authorization, we'd have to put you on watch."

**Quote (E-B, Meridian Capital, CFO):** "Our investors ask about our VASP partners. I tell them you're SOC 2 Type II now, that you have an Estonian VASP license, and that you're working on MiCA. If that story breaks down, it becomes a conversation with the board."

**Implication:** Elena's compliance roadmap is not internal hygiene — it is a direct factor in enterprise retention. The MiCA gap (operating without CASP authorization) is a real retention risk with this segment, not just a regulatory abstraction. This finding went directly to Elena and Tomás.

---

### 2. API reliability SLAs matter more than features

When asked what would make them increase transaction volume through MixPay, four of six said "confidence that the API will be up and that transfers will complete." None of the six said "more features."

**Quote (E-C, Velox Finance, CTO):** "We route around you sometimes. Not because we prefer the alternative. Because when a withdrawal is stuck at 'pending' for 20 minutes, I can't tell if it's a blockchain delay or a MixPay problem. So we have a fallback. That fallback route is costing you volume."

**Quote (E-D, PayrollChain, Head of Engineering):** "We need a status page. Not your internal Slack. A public status page we can point our own customers to when something is delayed."

**Behavioral data from interviews:** Three of six participants said they had a fallback payment processor. Two had used it in the last 6 months. The fallback was not a competitive threat per se — it was a hedge against our reliability uncertainty.

**Implication:** The priority for enterprise retention is visibility and reliability, not features. Specifically: public status page (Jan is building), p99 transfer completion time SLA, and proactive communication when a connector is degraded. RFC-032 (connector health scoring) is directly motivated by this.

---

### 3. Custody integration is a differentiator for the largest clients

Three of six participants asked about custody integration. Two (E-A, E-B) are Fireblocks customers and specifically value that we integrate with Fireblocks natively — they can see the transfers in their Fireblocks dashboard.

**Quote (E-B, Meridian Capital):** "Our treasury team lives in Fireblocks. If you deposited to a random wallet address, we'd have to manually reconcile every payment. The fact that you deposit directly to our Fireblocks vault is why we chose you over [competitor]."

**Quote (E-E, anonymized):** "We just moved to Copper. Do you support Copper?" (We do, as of Q1 2025.)

**Implication:** The custody connector work (Fireblocks, Copper, Anchorage, BitGo) is not just technical infrastructure — it is a sales differentiator for enterprise. When Priya asks for roadmap priority on new custody connectors, the answer should factor in this.

---

### 4. Reporting and accounting exports are a pain point

Four of six participants mentioned issues with their internal accounting team reconciling MixPay payments.

**Quote (E-A, Nordledger, finance):** "We have to manually map your transaction CSV to our ERP. Every field name is different. There's no invoice number. The timestamps are UTC and our ERP is in local time and someone has to convert them every month."

**Quote (E-D, PayrollChain):** "Our accountants can't work with the current export. We built an internal script to transform it. When your CSV format changed last year, the script broke and nobody told us."

This mirrors the SMB finding from 2022 (user-research-smb-merchants-2022.md — "the accountant problem"). At enterprise scale the problem is worse because finance teams are larger, ERPs are involved, and errors are costly.

**Implication:** Data exports need to be treated as a product, not a CSV dump. Ingrid (technical writer) is working on a field reference doc. Longer term: configurable export formats, webhook-based accounting integrations (QuickBooks, Xero).

---

### 5. Multi-user accounts are a gap

All six enterprise participants operate with multiple people needing access to the MixPay dashboard: a finance person for reconciliation, a developer for the API, a compliance officer for audit access, sometimes a CFO-level viewer.

Current state: one API key, one dashboard login. Merchants share credentials or give one person access to everything.

**Quote (E-C, Velox Finance, CTO):** "I gave my API key to our finance ops person. Now she has the same API key as production. I'm aware this is bad."

**Quote (E-F, anonymized):** "Our internal audit requires us to have separate credentials for different roles. Right now we can't technically comply with that requirement using MixPay. We're doing it organizationally instead."

**Implication:** Multi-user access with roles is a compliance requirement for some enterprise clients, not just a convenience. This is currently not on the roadmap. Marco flagged it for 2026 planning.

---

## Things that are working (positive signals)

- Fireblocks custody integration: unanimously praised by clients who use it
- Elena as a named contact: "I know who to call if there's a compliance issue" (E-A, E-B)
- Payment link simplicity still resonates even at enterprise: "Our customers don't need to understand how it works, they just pay" (E-C)
- EUR settlement reliability: no complaints about conversion or settlement accuracy

---

## Summary table

| Finding | Urgency | Owner | Status |
|---------|---------|-------|--------|
| Compliance posture is a retention factor | High | Elena | Active (MiCA roadmap) |
| Public status page | High | Jan | Q2 2025 target |
| Transfer completion SLA | High | Markus | Under discussion |
| Custody connector expansion | Medium | Priya | Ongoing (Copper, Anchorage) |
| Accounting export redesign | Medium | Ingrid + Marco | Q3 2025 |
| Multi-user access + roles | Low-Medium | Marco | 2026 backlog |

---

## Methodology note

Six is a small sample for an enterprise study. We attempted to recruit 10 merchants. Two declined ("too busy"), two didn't respond. The six who participated are the highest-engagement enterprise clients — the findings may be skewed toward the opinions of clients who are already invested in the relationship.

The async survey (11 responses, including some SMB merchants) corroborated the reliability and compliance findings but not the custody findings (SMBs don't use custody).

_Raw notes in Google Drive: Research/Enterprise-Q2-2024/_
