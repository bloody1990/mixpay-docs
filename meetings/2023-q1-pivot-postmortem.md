# Q1 2023 Review: 1 Year of B2B Pivot

**Date:** 2023-03-29  
**Facilitator:** Elena  
**Attendees:** Markus, Elena, Marco, Viktor, Priya (remote), Tomás (first meeting)  
**Notes:** Elena

---

## Context

One year since we formally pivoted from consumer wallet to B2B merchant crypto payments (Q1 2022). This meeting was a structured reflection before setting 2023 priorities.

---

## What the numbers say

| Metric | Target (2022) | Actual | Notes |
|--------|--------------|--------|-------|
| Active merchants | 40 | 31 | 18% churn |
| ARR | €800k | €520k | Mostly one-off deals, not recurring |
| GMV | — | ~€2.1M | Estimated |
| Avg revenue per merchant | — | €16.8k | Wide range |
| Onboarding time (median) | 1 day | 4.2 days | Manual, too slow |
| Support ticket volume | — | 400+ | Mostly "where is my payment" |

31 merchants is not 40, but Markus pointed out that 31 paying merchants in our first B2B year is not bad. The question is churn (18%) and onboarding speed.

---

## What worked

**Payment links**: Simple, effective. Most SMB merchants only need this — a URL that triggers a crypto payment. The widget add-on was adopted by 12 of the 31.

**Exchange routing**: Binance + Coinbase integration (monolith, shipped Q3 2022) reduced our dependency on our own wallet infrastructure. Merchants could receive directly to their exchange accounts.

**Regulatory narrative**: Pivoting away from "crypto consumer app" meant stepping back from regulatory complexity. B2B merchant services under EU e-money exemptions is a cleaner story.

**Customer feedback loop**: Marco's user interviews in Q2-Q3 2022 (8 SMB merchants) were invaluable. Learnings are in `mixpay-docs/product/user-research-smb-merchants-2022.md`.

---

## What didn't work

**Onboarding**: 4.2 days median is embarrassing. The manual KYB process and the fact that API key setup requires CS touch is a blocker. We lose leads who want to self-serve.

**"Where is my payment" support volume**: 400+ tickets in the year, 4h median response. Almost all were "what's the status of this transfer." We have no merchant-facing status page, no real-time notifications (webhooks weren't shipped until Dec 2022). Priya: "We built a payment system without telling anyone the payment status. That's the bug."

**Churn drivers**: Exit surveys (5 of 6 responding churned merchants) cited: slow onboarding, lack of conversion (customers pay ETH, merchant wants USDC — we couldn't do this in 2022), and "budget" (usually means they didn't see enough value).

**Mobile SDK adoption**: We built a React Native SDK to embed in merchant apps. 2 out of 31 merchants used it. The rest used the REST API directly. The SDK has now been "in progress" for 6 months with no new adopters. Marco is skeptical it's worth maintaining.

---

## 2023 priorities (decided in this meeting)

1. **Exchange API breadth**: Add 5+ exchanges. The number one question from prospects is "do you support [X]?" We need Kraken, OKX, Gemini as a minimum.
2. **Token conversion**: Allow customers to pay in any token, merchant receives their preferred token. This was the most requested feature in Q4 2022.
3. **Microservices spike**: Priya wants to prototype Go exchange connectors to see if the architecture is feasible. Markus: "Spike is fine, no commitment."
4. **Freeze mobile**: Stop adding features to the mobile SDK. Keep existing integrations running but no new work.
5. **Hire compliance**: Elena was hired in Q4 2022. Her first priority is building a compliance narrative for enterprise sales.

---

## Markus's closing thoughts

"We are a developer tools company that happens to do crypto. The right question is: what's the simplest thing a developer can do to accept a crypto payment? Today it's still too hard. 2023 is about reducing friction and expanding the exchange menu. Everything else waits."

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| Kraken + OKX connector specs | Priya | Apr 15 |
| Conversion v1 product spec | Marco | Apr 30 |
| Mobile SDK freeze announcement | Marco | Apr 7 |
| 2023 headcount plan | Nadia (new hire) | Apr 15 |
| Exchange connector architecture spike | Priya | May 1 |
