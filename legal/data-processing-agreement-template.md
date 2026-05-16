# Data Processing Agreement — Template

**Version:** 2.1  
**Author:** Elena Vasquez, Van Campen Liem (external review)  
**Date:** January 2026  
**Status:** Approved for use with B2B merchant clients  
**Reviewed by:** Van Campen Liem (Amsterdam) — external legal review completed November 2025  

> **Usage:** This template is used for GDPR-compliant DPA execution with merchants. Fill in [BRACKETED] fields. Do not modify Sections 4, 7, 8, or Annex II without legal review. Questions: elena@mixpay.io

---

## DATA PROCESSING AGREEMENT

This Data Processing Agreement ("DPA") is entered into between:

**MixPay B.V.**  
Keizersgracht 241, 1016 EA Amsterdam, Netherlands  
Chamber of Commerce No.: [REGISTERED NUMBER]  
("Processor")

and

**[MERCHANT LEGAL NAME]**  
[Registered address]  
[Chamber of Commerce / Registration No.]  
("Controller")

collectively referred to as the "Parties."

This DPA supplements and forms part of the MixPay Merchant Services Agreement ("MSA") between the Parties, effective [MSA DATE].

---

## 1. Definitions

For the purposes of this DPA:

**"Personal Data"** means any information relating to an identified or identifiable natural person, as defined in Article 4(1) GDPR.

**"Processing"** means any operation performed on Personal Data, including collection, storage, retrieval, use, disclosure, or deletion.

**"Data Subject"** means the individual to whom Personal Data relates — in the context of the Services, primarily the Merchant's end customers (payers).

**"GDPR"** means Regulation (EU) 2016/679 of the European Parliament and of the Council.

**"Sub-processor"** means any third party engaged by MixPay to process Personal Data on behalf of the Controller.

**"Services"** means the payment processing, exchange routing, custody connection, and settlement services described in the MSA.

---

## 2. Scope and purpose

The Controller instructs MixPay to process Personal Data solely for the purpose of delivering the Services under the MSA. Permitted purposes include:

- Processing payment transactions initiated by Data Subjects (name, payment amount, wallet address, transaction identifiers)
- Fraud and AML screening of transactions pursuant to applicable law
- Settlement and reconciliation reporting
- Compliance with legal obligations under AMLD5/6, MiCA, and applicable national law

MixPay shall not process Personal Data for any other purpose, including profiling, marketing, or sharing with third parties for commercial benefit, except as required by law.

---

## 3. Nature of data processed

| Category | Examples | Legal basis |
|----------|----------|-------------|
| Transaction identifiers | Transfer ID, payment link ID | Contractual necessity |
| Payer wallet address | Blockchain wallet addresses | Contractual necessity |
| Originator information (Travel Rule) | Name, national ID or address | Legal obligation (TFR/MiCA) |
| Beneficiary information | Name, wallet address | Legal obligation (TFR/MiCA) |
| KYB data (merchant UBOs) | Name, DOB, nationality, ID documents | Legal obligation (AMLD6) |
| IP address, device identifiers | From checkout sessions | Legitimate interest (fraud prevention) |

MixPay does not process special categories of Personal Data (GDPR Article 9) in connection with the Services.

---

## 4. Obligations of MixPay (Processor)

MixPay shall:

4.1 Process Personal Data only on documented instructions from the Controller, unless required to do so by applicable law (in which case MixPay shall inform the Controller before processing, unless prohibited by law).

4.2 Ensure that persons authorized to process Personal Data are bound by confidentiality.

4.3 Implement appropriate technical and organizational measures to ensure a level of security appropriate to the risk, including:
- Encryption of Personal Data in transit (TLS 1.2+) and at rest (Azure SQL TDE)
- Access controls limiting Personal Data access to authorized personnel
- Pseudonymization where technically feasible
- Regular security testing (annual penetration test — most recent: Q3 2024, no high/critical findings)

4.4 Assist the Controller in responding to requests from Data Subjects exercising rights under GDPR Articles 15–22 (access, rectification, erasure, portability, restriction, objection). Response support is provided within 5 business days of written request.

4.5 Delete or return all Personal Data on termination of the MSA, at the Controller's choice, unless applicable law requires retention. MixPay's default retention: transaction data is retained for 5 years from transaction date pursuant to AMLD5 record-keeping obligations.

4.6 Make available to the Controller all information necessary to demonstrate compliance with this DPA, and allow for and contribute to audits conducted by the Controller or a third party mandated by the Controller. Audit requests must be provided with 30 days' written notice and may not occur more than once per year unless legally required.

4.7 Notify the Controller without undue delay, and in any event within 72 hours, after becoming aware of a Personal Data breach affecting Personal Data processed under this DPA.

---

## 5. Sub-processors

The Controller provides a general authorization to MixPay to engage sub-processors. MixPay will inform the Controller of any intended changes to sub-processors by email to the Controller's registered compliance contact at least 30 days in advance. The Controller may object in writing within 14 days. If no objection is received, the change is deemed accepted.

**Current sub-processors:**

| Sub-processor | Location | Purpose |
|---------------|----------|---------|
| Microsoft Azure (Microsoft Ireland Operations Ltd.) | EU (Ireland, Netherlands) | Cloud infrastructure, data storage |
| Fireblocks Ltd. | Israel / US | Custody services for transaction routing |
| Copper Technologies Ltd. | UK | Custody services (enterprise clients) |
| Datadog, Inc. | US | Application monitoring and logging (pseudonymized) |
| ComplyAdvantage Ltd. | UK | AML/PEP/sanctions screening (pending contract — will be added upon execution) |
| Notabene Ltd. | US | Travel rule data transmission (planned Q3 2026 — will be added upon execution) |

> **Note:** Fireblocks is incorporated in Israel (adequacy decision in force under GDPR) and has operations in the US. Standard Contractual Clauses (Module 2) are in place. Datadog US operations: SCC Module 2, data minimized via Datadog's EU forwarding. — Elena

---

## 6. International data transfers

MixPay processes Personal Data primarily within the European Economic Area. Where Personal Data is transferred to sub-processors outside the EEA (Fireblocks US operations, Datadog US), transfer is governed by:

- European Commission Standard Contractual Clauses (Commission Decision (EU) 2021/914), Module 2 (Controller to Processor)
- Transfer impact assessments conducted by MixPay and available on request

---

## 7. Data Subject rights

MixPay processes Personal Data as a Processor and cannot respond directly to Data Subject rights requests. Data Subjects should direct requests to the Controller (merchant). MixPay will assist the Controller in responding within 5 business days.

Exception: For Personal Data collected by MixPay directly from payers during the checkout flow (IP address, wallet address from the MixPay-hosted checkout widget), MixPay is the Controller. MixPay maintains a separate Privacy Policy covering this processing, available at [URL].

---

## 8. Termination and deletion

On termination of the MSA:

- Transaction records (amounts, currency, timestamps, transaction identifiers): retained for 5 years per AMLD5 Article 40
- KYB/UBO documents: retained for 5 years per AMLD5 Article 40
- Travel rule records: retained for 5 years per TFR/MiCA
- Other data (session logs, analytics): deleted within 90 days of termination

Deletion is cryptographic erasure (Azure SQL column encryption keys destroyed) for encrypted fields. Standard deletion for non-encrypted fields. Certificate of deletion provided on request within 30 days.

---

## 9. Governing law and disputes

This DPA is governed by the laws of the Netherlands. Any dispute arising from this DPA shall be submitted to the exclusive jurisdiction of the courts of Amsterdam, Netherlands.

---

## Annex I: Description of processing

| | |
|---|---|
| **Subject matter** | Payment processing services for merchant e-commerce and B2B transactions |
| **Duration** | For the term of the MSA |
| **Nature of processing** | Collection, storage, transmission, screening, settlement |
| **Purpose** | Executing payment transactions, AML compliance, settlement reporting |
| **Categories of Data Subjects** | Merchant's end customers (payers); Merchant's UBOs and representatives |
| **Categories of Personal Data** | See Section 3 |
| **Sensitive data** | None |

---

## Annex II: Technical and organizational security measures

**Access control:**
- Role-based access to production systems; principle of least privilege
- MFA required for all production access
- Access reviewed quarterly

**Encryption:**
- TLS 1.2+ for all data in transit
- Azure SQL Transparent Data Encryption (AES-256) for data at rest
- Azure Key Vault for all secret management

**Pseudonymization:**
- Merchant client identifiers used in logging (not personal names)
- Datadog logging excludes plaintext PII; structured log fields for transaction amounts, not wallet addresses

**Incident response:**
- Written incident response procedure (available on request)
- 72-hour breach notification commitment
- Annual penetration testing (most recent: Q3 2024, Sievert & Koch GmbH)

**Business continuity:**
- Azure SQL geo-redundant backups, 7-day retention
- RTO: 4 hours, RPO: 1 hour (for production database)

---

## Annex III: Sub-processor agreements

MixPay confirms that Standard Contractual Clauses (or adequate equivalent mechanisms) are in place with all non-EEA sub-processors listed in Section 5.

---

## Signatures

**MixPay B.V.**

Name: ________________________  
Title: ________________________  
Date: ________________________  
Signature: ____________________

**[MERCHANT LEGAL NAME]**

Name: ________________________  
Title: ________________________  
Date: ________________________  
Signature: ____________________

---

_This template was prepared with input from Van Campen Liem (Amsterdam) and reflects GDPR requirements as of January 2026. It does not constitute legal advice. For client-specific modifications, consult Elena before execution._
