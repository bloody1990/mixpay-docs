# User Research: SMB Merchants — Q3 2022

**Author:** Marco Santos  
**Date:** August–September 2022  
**Participants:** 8 SMB merchants (anonymized M-A through M-H)  
**Method:** 45-minute semi-structured interviews, Zoom  
**Context:** 6 months into the B2B pivot. We had 20 merchants. Trying to understand why onboarding was slow and what the real pain was.

---

## Key findings

### 1. Merchants don't care about blockchain

Not a single participant mentioned blockchain, Ethereum, or DeFi as relevant to their decision. What they cared about: "my customer wants to pay in crypto, I want to get paid." The mechanism underneath is irrelevant.

**Implication:** Stop explaining how we work. Explain what they get. Our onboarding materials spent 3 paragraphs on UTXO models. Delete all of that.

### 2. Getting to EUR is the point

Six of eight merchants mentioned EUR conversion as the most important thing. "My supplier invoices me in euros. I need euros." They don't want to hold crypto. They're accepting it as a payment rail, not as an investment.

**Quote (M-C, SaaS company, Berlin):** "I'm not a crypto person. My accountant isn't a crypto person. I just need my customers to be able to pay without a bank transfer."

**Quote (M-F, marketplace, Amsterdam):** "If you can settle in USDC and I convert that myself, fine. But my bank account is in euros."

**Implication:** The conversion product (not yet built in 2022) is not a nice-to-have. It's the primary product. Everything else is a means to an end.

### 3. Support response time is table stakes

All 8 participants mentioned support. Four of them mentioned it unprompted.

**Quote (M-A, e-commerce, Hamburg):** "The first week I had three payments that I couldn't figure out. I sent emails. I got a response in four hours the first time and 14 hours the second time. If this happens when I have a hundred customers, I'm switching."

Current median response: 4 hours. This participant has lower tolerance than that. Not sustainable.

**Quote (M-E, event ticketing, Vienna):** "I need to know in real time what happened to a payment. Not the next day."

**Implication:** Webhooks, real-time status, and fast CS response are not differentiators. They're required. Anything else we build doesn't matter until these are solid.

### 4. The accountant problem is real

Three participants described friction with their finance/accounting function:

**Quote (M-B, consulting, Zurich):** "My accountant saw 'crypto' on the integration spec and told me not to do it. I had to explain that we're not buying crypto, we're just accepting it as payment. She came around but it took two weeks."

**Quote (M-G, B2B SaaS, Copenhagen):** "Our CFO wanted to know what the tax treatment was. We couldn't tell him. We ended up just booking it as 'other income' which probably isn't right."

**Implication:** We need accountant-friendly documentation: how to treat incoming crypto payments in EU VAT accounting, what records to keep, what the export CSV looks like. This is a product decision (what data we export) and a content decision (how we document it). Marco + Ingrid to own this.

### 5. "Crypto payments" has a reputation problem

Four participants mentioned that accepting crypto had internal resistance from non-technical stakeholders.

**Quote (M-D, tourism SaaS, Prague):** "Our CEO's first reaction was 'isn't that what people use for drugs.' I had to spend an hour explaining that it's also how serious investors pay for things."

**Implication:** Our merchant-facing materials need to normalize crypto payments for conservative business audiences. Less "web3" language. More "alternative payment method with growing adoption among your customer base."

---

## What merchants valued about MixPay (positive signals)

- Payment link simplicity: "I sent a link, they paid, it worked" (M-A, M-C, M-F)
- Not needing to run their own node or wallet (all 8)
- Having a real person to contact when something went wrong (M-A, M-B, M-E)

---

## Behavioral patterns

- None of the 8 participants had set up webhooks. All 8 were polling manually or relying on email alerts.
- 5 of 8 had called or emailed CS in their first month.
- 3 of 8 had had a payment that took >24h to settle — none had received a proactive update.

---

## Recommendations to product (Marco, Sept 2022)

1. **Webhooks as top priority** — before any new exchange connector or feature
2. **EUR conversion on the roadmap** — this is not optional
3. **Accountant export**: structured CSV with all the fields an accountant would need
4. **Onboarding SLA**: commit to 1 business day, staff accordingly
5. **Strip all blockchain jargon from merchant-facing materials**

Elena joined in Q4 2022. The compliance narrative was partially driven by these findings — merchants wanted to know we were "legitimate" as much as functional.

---

_Raw interview notes in Google Drive: Research/SMB-Pivot-Q3-2022/_  
_Recording transcripts: 6 of 8 consented, in Drive_
