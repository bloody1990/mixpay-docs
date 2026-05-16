# RFC-030: Self-Serve Merchant Onboarding

**Author:** Marco  
**Status:** Accepted (December 2025)  
**Implementation target:** Q3 2026  
**Squad:** @payments-core (Viktor, Sara) + compliance (Elena, Fatima)  
**Slack thread:** #rfc-030-self-serve

---

## Problem

Current merchant onboarding takes a median of 4.2 days (unchanged since 2022). The process requires CS to:
1. Collect business info manually (email, form, back-and-forth)
2. Trigger KYB review via Stripe Identity (manual login)
3. Wait for KYB approval
4. Manually create merchant account in admin portal
5. Generate and send API key

This doesn't scale. At 400 merchants it's manageable. At 1000 it isn't. The 2026 OKR target of 30% CS time reduction requires this.

The onboarding SLA is also a competitive issue — Stripe can onboard in minutes.

---

## Proposed solution

A guided self-serve onboarding wizard in the merchant portal:

1. **Signup**: Email + password or SSO. Email verification (3 min).
2. **Business details form**: Company name, country, business type (LLC/GmbH/etc.), website, expected monthly volume.
3. **KYB trigger**: Integrate with Sumsub (or Stripe Identity as fallback). Sumsub handles document upload, liveness check.
4. **Wait state**: For most standard SMB cases, Sumsub returns a result in 5–30 min. Merchant sees "Verification in progress" screen.
5. **Approval**: If Sumsub approves automatically, merchant is provisioned immediately (API key generated, welcome email).
6. **Manual review path**: If Sumsub flags for review, case lands in `compliance-service` as a KYB case. Elena's team reviews. SLA: 24h for standard cases.

---

## Architecture changes

**compliance-service** (Elena, Fatima):
- Add Sumsub webhook handler (`POST /webhooks/sumsub`)
- Auto-create client account on approved webhook
- Create KYB case for manual review path

**payments-api** (Viktor, Sara):
- New `/v1/signup` endpoint (unauthenticated)
- New `/v1/onboarding/status` endpoint
- Client provisioning after KYB approval

**Admin portal** (Merel):
- KYB case queue UI
- Reviewer actions (approve/reject)

**Notifications** (Andrei):
- "Verification complete — here's your API key" email
- "Verification in progress" email

---

## KYB vendor decision

**Recommendation: Sumsub.** Elena has evaluated both:

| | Sumsub | Stripe Identity |
|-|--------|-----------------|
| Business KYB | ✓ | Limited |
| EU coverage | Full | Full |
| Price/check | ~€3–7 | ~€2–5 |
| Integration complexity | Medium | Low |
| AML screening | Optional add-on | No |
| Travel rule | Can extend | No |

Sumsub wins on KYB completeness and the AML add-on path (important if ComplyAdvantage doesn't close). Contract target: Q2 2026.

---

## Scope exclusions

- This RFC does NOT cover enterprise onboarding — enterprise deals remain sales-led with CS touch
- Does not cover API key rotation post-provisioning (separate feature)
- Does not change the exchange connection flow (merchants still need to connect their Binance/Coinbase account separately)

---

## Success metrics

- Onboarding median time: 4.2 days → same-day for standard SMB (auto-approved by Sumsub)
- CS onboarding time reduced 30% by EOY 2026
- KYB rejection rate <5% (if higher, we need to add pre-screening questions)

---

## Risks

1. **Sumsub contract not signed in time**: If Sumsub slips to Q3, wizard can launch with manual KYB as interim (regression to current state, but wizard still reduces CS load for account creation)
2. **Compliance case volume spike**: Elena estimates 20–30% of new signups will hit manual review. Fatima's capacity needs to cover this.
3. **Fraud**: Self-serve opens us to more synthetic identity attempts. Sumsub's fraud detection is our primary mitigation. Rauf to review the risk model before GA.

---

## Status

Accepted in December 2025. Implementation starts Q2 2026 (Sara joining April). Target: Q3 2026 beta with 10 pilot merchants.
