# What We Learned from the 2022 Pivot

**Author:** Elena  
**Date:** Q1 2023  
**Audience:** Internal — new hires and anyone who wants the history

---

I joined MixPay in October 2022, six months into the B2B pivot. Markus sent me the pitch deck and the Q2 retro notes in my first week. I've been thinking about what this pivot actually taught us since then.

This is my attempt to write it down before we hire more people and lose the institutional memory.

---

## The original idea and why it wasn't working

The consumer wallet was a beautiful app. I used it. WalletConnect worked well, the UI was clean, the onboarding... was 12% completion. Twelve percent.

The reason isn't complicated: crypto consumers who want a wallet already have one. MetaMask has 30 million users. Coinbase has hundreds of millions. We were building a better wallet for people who were perfectly happy with the wallet they had.

The "aha" moment Markus describes in interviews — sitting at a Tallinn café watching a merchant literally write down a crypto address on a piece of paper for a customer — is real. He told me this story three times before I understood why it mattered. The merchant didn't want a wallet. They wanted to get paid.

---

## Who the real customer is

This sounds obvious now. It wasn't obvious in 2021.

The real customer is the merchant who wants to accept crypto without becoming a crypto expert. They don't care about blockchain. They don't want to run a node. They want: customer paid, I got my money, I have a receipt for my accountant.

Every product decision we got wrong in 2022 was wrong because we were still building for the crypto-native consumer user. Every decision we got right was because we asked "what does the merchant need?"

The mobile SDK: wrong. (Who told us merchants wanted to embed a mobile SDK? We assumed.)  
Payment links: right. (Merchants asked for this — "can I just send a link?")  
NFT badge feature idea: wrong and never shipped. (Thank god.)  
Exchange routing: right. (Merchants have Binance accounts. Let's use them.)

---

## Regulatory reality

When we were a consumer wallet, regulation was a dark cloud on the horizon. We were "exploring" how to handle it.

When we pivoted to B2B, the regulatory picture got simultaneously clearer and more complicated. Clearer: merchant services have an established framework under EU e-money regulation. More complicated: KYB (Know Your Business) requirements are real and non-trivial.

We spent Q3 2022 building out a KYB process that was entirely manual. Me, a spreadsheet, and Stripe Identity. It worked, but it was slow (4+ days median onboarding) and didn't scale.

The lesson: compliance is not something you add later. If you're handling payments, compliance is the product. It defines what you can offer, who you can serve, and how fast you can grow.

I've been telling Markus since 2023 that self-serve KYB should be a top-3 priority. As of Q1 2026, RFC-030 is finally approved. Better late than never.

---

## What "crypto payments" means to a merchant's accountant

This was the most surprising thing I learned from Marco's user interviews.

Merchants who wanted to accept crypto were often doing so without telling their accountants. Not because they were hiding anything — but because they expected their accountant to say no.

Some accountants DID say no. "We can't reconcile crypto transactions" or "the volatility creates reporting complexity" or just a general aversion to anything that sounds like Bitcoin.

This means our product needs to:
1. Generate clean, accountant-legible exports (our data-exports pipeline was prioritized because of this)
2. Convert to stable assets (USDC, EUR) as quickly as possible — not hold crypto
3. Provide clear audit trails

We didn't realize this for most of 2022. We were building as if the merchant and their accountant were the same person. They're not.

---

## What I'd tell us in February 2022

1. **Interview merchants before building**. We had four months of build before talking to a single B2B customer. The payment links feature was intuitive because it matched the mental model merchants already had. We found this out in user interviews that we did AFTER building it. We got lucky.

2. **Don't underestimate the support burden**. 400 support tickets in year one, 4h median response, two part-time CS people. This is what "if you build it they will come" actually looks like when it works.

3. **Compliance is the foundation, not the roof**. Build the KYB process first. You can't scale merchants without it.

4. **Your wallet app experience is almost irrelevant**. None of the skills from building a consumer crypto wallet transferred to building B2B merchant infrastructure. The tech overlapped (Node.js, WalletConnect) but the product thinking was completely different.

5. **The churn in year one is information**. 18% churn, mostly on "budget." Budget usually means "I don't see the value." We weren't explaining the value well, and the product wasn't showing it clearly enough.

---

The pivot was the right call. I'm glad I joined when I did. And I'm glad 2021 us didn't know how hard it would be, because we might have talked ourselves out of it.

— Elena
