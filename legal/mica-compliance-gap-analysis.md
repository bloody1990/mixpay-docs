# MiCA Compliance Gap Analysis

**Author:** Elena Vasquez  
**Date:** Q1 2026  
**Status:** Internal — not reviewed by external legal counsel  
**Note:** This is an internal working document, not legal advice. Formal legal review pending.

---

## Overview

The EU Markets in Crypto-Assets Regulation (MiCA) entered into force in June 2023, with most provisions applying from December 2024. This document assesses MixPay's current compliance posture and identifies gaps.

MixPay's business: we provide B2B payment infrastructure. We enable merchants to accept crypto payments and route them to connected exchange accounts. We do not hold customer assets beyond the transfer window and we do not issue tokens.

---

## MiCA classification assessment

The central question is whether MixPay constitutes a **Crypto-Asset Service Provider (CASP)** under MiCA Article 3.

Potentially applicable CASP services (MiCA Annex I):
- **Transfer of crypto-assets** — we initiate transfers between parties. Likely applicable.
- **Exchange of crypto-assets for funds** — our conversion service (conversion quotes, accept) converts between assets and/or to EUR equivalent. Likely applicable.
- **Reception and transmission of orders** — we receive and transmit orders for transfers. May apply.

**Services we do NOT provide:**
- Custody of crypto-assets (we pass through, do not hold)
- Operation of a trading platform
- Crypto-asset advisory services

---

## Current regulatory status

MixPay is not currently registered as a CASP. We have been operating under national exemptions:
- **Estonia (Tallinn office base)**: Elena obtained a Virtual Asset Service Provider license from EFSA in 2023 under the Estonian VASP framework. This predates MiCA harmonization.
- **Germany**: We have a notification filing under §32 KWG as a payment services provider. German BaFin has not responded to our inquiry about MiCA transition requirements.

**Risk**: The Estonian VASP license may need to be converted to a full MiCA CASP authorization. The transition period ended December 2024, but EFSA has granted a 12-month grandfathering period (to December 2025, now expired). We are technically operating in a regulatory gap.

---

## Gap analysis

### Gap 1: CASP authorization
**Status:** Not filed  
**Risk:** High — operating without CASP auth under MiCA if we are classified as a CASP  
**Action:** Engage external MiCA counsel (Elena has shortlisted two firms — Van Campen Liem (Amsterdam) and FTI Consulting). Decision: which jurisdiction to apply in (Estonia vs Germany vs Netherlands).  
**Timeline:** Q2 2026 — legal firm engaged; Q4 2026 — application filed (optimistic)

### Gap 2: Travel rule (TFR)
**Status:** Not implemented  
**Risk:** High — MiCA/FATF requires beneficiary/originator info for transfers above €1,000  
**Action:** Notabene integration (see travel-rule-implementation-plan.md)  
**Timeline:** Q3 2026

### Gap 3: Whitepaper / information disclosures
**Status:** N/A (we don't issue tokens — this gap doesn't apply to us)

### Gap 4: Reserve requirements
**Status:** N/A (we don't hold customer assets as e-money tokens)

### Gap 5: AML/CFT policy documentation
**Status:** Partial  
**Risk:** Medium — current AML policy document is from 2023 and predates MiCA  
**Action:** Update AML policy to reference MiCA requirements. Fatima to lead.  
**Timeline:** Q2 2026

### Gap 6: Complaint handling procedure
**Status:** Partial — Tobias has an informal complaint log in a spreadsheet  
**Risk:** Low — MiCA requires a formal documented process  
**Action:** Document the complaints procedure formally, ensure escalation path to Elena  
**Timeline:** Q2 2026

### Gap 7: Conflicts of interest policy
**Status:** Not documented  
**Risk:** Low — we don't act in multiple capacities (no proprietary trading)  
**Action:** Standard policy template, Tomás to review  
**Timeline:** Q3 2026

---

## Summary table

| Requirement | Status | Risk | Timeline |
|-------------|--------|------|----------|
| CASP authorization | Not filed | High | Q4 2026 |
| Travel rule compliance | Not implemented | High | Q3 2026 |
| Whitepaper | N/A | — | — |
| AML/CFT policy update | Partial | Medium | Q2 2026 |
| Complaint handling procedure | Partial | Low | Q2 2026 |
| Conflicts of interest policy | Not documented | Low | Q3 2026 |

---

## Next steps

1. Engage legal counsel for CASP classification opinion — **Elena, by May 31**
2. Notabene contract — **Elena + Tomás, Q2**
3. AML policy update — **Fatima, Q2**
4. Brief Markus + board on regulatory risk posture — **Elena, Q2 board meeting**

---

_Reviewed by: Rauf (security perspective, March 2026)_  
_Not reviewed by: external legal counsel (pending engagement)_  
_Do not share externally without Elena's approval._
