# Self-Serve Onboarding Flow — Product Spec

**Author:** Marco Santos  
**RFC:** RFC-030 (accepted December 2025)  
**Status:** In development — Q2 2026 target  
**Stakeholders:** Marco (PM), Elena (compliance sign-off), Viktor (backend), Sara (frontend), Nadia (CS impact)  
**Last updated:** March 2026

---

## Background

Until Q1 2026, all merchant onboarding was manual: a sales/CS person collected documents by email, Elena or the future Compliance Analyst reviewed KYB, and Tobias manually created the merchant account in the admin panel.

This process was fine at 50 merchants. At 400+ merchants and with SMB growth targets for 2026, it is a bottleneck. Nadia estimates CS spends 4–6 hours per merchant onboarding. At our current growth rate that's unsustainable.

RFC-030 was accepted in December 2025. This spec covers the detailed product flow for the self-serve onboarding wizard.

---

## Goals

- Reduce CS touch per merchant onboarding from ~5h to <1h (review and edge case handling only)
- Enable merchants to start onboarding at any hour without waiting for a CS rep
- Reach a "provisionally active" state in <24h for low-risk merchants
- Comply with KYB requirements (AMLD5/6, MiCA CASP due diligence)
- Integrate Sumsub for document verification (selected vendor, Q3 2026 contract)

**Not a goal for v1:**
- Fully automated approvals (Elena wants human sign-off for all merchants, at least initially)
- Enterprise-tier onboarding (still manual — complexity of custom contracts, API SLAs)

---

## Flow overview

```
[Landing] → [Business info] → [UBO collection] → [Document upload (Sumsub)] 
    → [Exchange connection] → [Review submitted] → [Manual review (Elena/analyst)] 
    → [Provisionally active]
```

---

## Step-by-step flow

### Step 1: Business information

Fields:
- Company legal name (required)
- Company registration number (required)
- Country of incorporation (dropdown, EU countries + EEA)
- VAT number (optional, validated format)
- Registered address (street, city, postal code, country)
- Business type (dropdown: Ltd / GmbH / BV / SRL / Sarl / Other — Other requires free text)
- Website (URL, validated)
- Expected monthly transaction volume (dropdown: <€10k / €10k–50k / €50k–250k / >€250k)

**Validation:**
- Registration number format validated against country-specific regex where we have rules (DE: HRB format, NL: KVK 8-digit, etc.)
- VAT validated via VIES API if provided — non-blocking (VIES is flaky; we record the check result but don't block on failure)

**Storage:** Creates a `MerchantApplication` record in `applications` table (new, separate from `clients`). Status: `draft`.

---

### Step 2: UBO collection

Collect all Ultimate Beneficial Owners (people holding 25%+ ownership).

For each UBO:
- Full legal name (required)
- Date of birth (required)
- Nationality (required)
- Country of residence (required)
- Ownership percentage (required, must total 100% across all UBOs)
- Whether they are also a director (checkbox)

Up to 5 UBOs supported in v1. If a merchant has more (complex structure), they fall into a "complex structure" flag that routes to manual handling.

**Edge case:** Merchants owned by another company (corporate UBO). v1 requires at least one natural-person UBO. Corporate UBOs with layered ownership will trigger the complex structure flag.

---

### Step 3: Document upload (Sumsub)

We embed the **Sumsub WebSDK** widget. This handles:
- Government ID verification for each UBO (passport, national ID, driver's license)
- Liveness check (Sumsub's selfie match)
- Company registration document upload
- (Optional) Bank statement for address verification

The Sumsub applicant is created server-side via `POST /applicants` to Sumsub API, and the access token is passed to the frontend SDK. Results come back via Sumsub webhook → our `kyb-webhook-handler` endpoint in `payments-api`.

**Sumsub contract status:** Not yet signed. Planned Q3 2026. Until then, the document upload step is a manual file upload with no automated verification. This is the main blocker for the self-serve wizard reaching true self-service.

---

### Step 4: Exchange connection

Merchant connects their first exchange account. This is required before they can accept payments.

Options:
- Binance (API key + secret)
- Kraken (API key + secret + passphrase)  
- Coinbase Advanced Trade (OAuth — preferred, no key management)
- "I'll do this later" → defers, merchant can complete from dashboard Settings

For API key connections: we validate the key has the correct permissions (read balance, initiate withdrawal) by making a test API call to the exchange. If it fails, we show a specific error.

> **Note:** The exchange connection step was debated. Elena wanted it after document review (so we're not connecting unapproved merchants to exchanges). Marco pushed back: merchants need to see the dashboard to stay engaged. Decision: allow connection during onboarding, but mark the merchant `pending_review` — no live payments until approved. Slack: `#product-onboarding-debate`, Dec 2025.

---

### Step 5: Review submitted

Merchant sees a summary page:
- "Your application is under review"
- Expected timeline: 1 business day for standard applications
- Contact: onboarding@mixpay.io for questions

**System behavior:**
- `MerchantApplication` status → `submitted`
- Notification sent to Elena + (future) Compliance Analyst via email + Slack `#compliance-review`
- Risk scoring run automatically (rule-based, see compliance-service) — pre-flags high-risk applications

---

### Manual review (Elena / Compliance Analyst)

Elena (and the incoming Compliance Analyst) reviews in the admin panel:

- Business info summary
- UBO details + Sumsub verification results
- Automated risk score + flags
- Company registry lookup result (manual for now — future integration)
- Decision: Approve / Reject / Request more info

On approval:
- `MerchantApplication` → `approved`
- `Client` record created in main DB
- Merchant receives email with dashboard credentials
- Exchange connection (if provided) is activated
- Webhook endpoint configured

On rejection:
- Merchant receives rejection email with reason code
- We do not explain detailed rejection reasons (compliance best practice)

---

## Admin UI

The compliance analyst needs a queue view in the admin panel:

- List of pending applications with age, risk score, country
- Individual application view with all fields + Sumsub report embedded
- Approve / Reject / Request Info buttons
- Notes field (internal, not visible to merchant)

Sara is building the frontend for this. Viktor is building the backend `ApplicationsController` in admin-api.

---

## Data model changes

New tables:

```sql
CREATE TABLE merchant_applications (
    id              UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    status          NVARCHAR(50) NOT NULL, -- draft, submitted, under_review, approved, rejected
    legal_name      NVARCHAR(255) NOT NULL,
    registration_no NVARCHAR(100),
    country         NCHAR(2) NOT NULL,
    vat_number      NVARCHAR(50),
    volume_tier     NVARCHAR(20),
    sumsub_applicant_id NVARCHAR(100),
    risk_score      DECIMAL(5,2),
    risk_flags      NVARCHAR(MAX), -- JSON
    reviewer_id     NVARCHAR(100),
    reviewer_notes  NVARCHAR(MAX),
    submitted_at    DATETIME2,
    decided_at      DATETIME2,
    created_at      DATETIME2 DEFAULT GETUTCDATE()
);

CREATE TABLE application_ubos (
    id                  UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    application_id      UNIQUEIDENTIFIER REFERENCES merchant_applications(id),
    full_name           NVARCHAR(255) NOT NULL,
    date_of_birth       DATE NOT NULL,
    nationality         NCHAR(2),
    country_of_residence NCHAR(2),
    ownership_pct       DECIMAL(5,2),
    is_director         BIT DEFAULT 0,
    sumsub_check_status NVARCHAR(50)
);
```

---

## Open questions

- **Sumsub contract timing**: If Sumsub isn't signed until Q3 2026, do we ship v1 with manual document upload? Marco says yes — ship the wizard with manual uploads, swap in Sumsub when ready.
- **Re-application flow**: If a merchant is rejected, can they reapply? Elena: yes, after 30 days, with different documents. Not in v1 scope.
- **KYB refresh**: MiCA requires periodic re-verification. Not in scope for v1. Elena to flag this as a gap.
- **Non-EU merchants**: We only support EU/EEA incorporation in v1. Non-EU is manual-only.

---

## Timeline

| Milestone | Date | Owner |
|-----------|------|-------|
| DB schema + ApplicationsController (admin-api) | April 2026 | Viktor |
| Self-serve wizard frontend | May 2026 | Sara |
| Admin review queue (admin-api + frontend) | May 2026 | Sara + Viktor |
| Exchange connection validation flow | April 2026 | Priya |
| Sumsub integration (replaces manual uploads) | Q3 2026 | Viktor + Elena |
| Launch to new merchants (pilot) | June 2026 | Marco |
