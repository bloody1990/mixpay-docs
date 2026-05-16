# The Monolith is Dead

**Author:** Markus  
**Date:** November 14, 2025  
**Audience:** Internal (all-hands follow-up)

---

On November 12 at 14:47 CET, we turned off the last running instance of `mixpay-api-legacy`. The Node.js monolith that powered MixPay for four and a half years is gone.

I want to write about why this matters, and what it took, because I think we'll look back at this as one of the most important things we've shipped.

---

## What the monolith was

In March 2021, Stefan and I wrote the first version of the MixPay API in three days. It was 200 lines of Express middleware, a MongoDB connection, and some WalletConnect scaffolding. We were building a consumer crypto wallet. The backend was just there to sync wallet state.

The pivot to B2B in early 2022 changed everything. Suddenly we needed: merchant accounts, API keys, payment links, invoice management, fee calculation, checkout sessions, audit trails, webhooks. We bolted all of this onto the Express app. By mid-2022 it was 1,500 lines. By 2023 it was over 4,000.

I remember Viktor looking at the `router.js` file in September 2022 — it was 800 lines, no types, callbacks mixing with promises mixing with async/await — and saying very quietly: "this is a problem." He was being polite.

---

## What the rewrite actually cost

We approved ADR-015 in November 2023. "Rewrite in C#, run in parallel, migrate traffic gradually." Easy to write an ADR. Hard to actually do it.

The timeline slipped by two full quarters. The reasons were:
- INC-054 (the Redis removal disaster) consumed Dimitar for six weeks
- We underestimated how much session state the monolith was holding in memory that had no explicit storage layer
- The fee calculation logic had no tests and was partially documented in a Google Doc from 2022 that was partially wrong

Viktor rewrote the fee engine three times before it matched production behavior. He never complained about this to me. I found out when I asked why the fee calculation PR was taking so long and he walked me through it.

---

## November 12

The traffic migration was Dimitar's work. He built a proxy layer that could route by API key prefix — old keys to monolith, new keys to C# API. We migrated cohorts of merchants over 14 months. By November 1, the monolith was at 2% of traffic (one merchant who hadn't migrated their webhook URL format).

On November 11, that merchant's URL format was fixed. On November 12 at 14:47, Jan ran the decommission script. No fanfare, no outage, no rollback. It just stopped.

---

## What I want to say to the team

Priya built the exchange connector SDK that made our architecture actually make sense — you don't need to rewrite everything to extend it now.

Dimitar built the traffic routing and migration tooling that let us do this safely. Without that, we would have had a hard cutover and an outage.

Viktor rewrote a four-year-old, untested, type-unsafe codebase into something clean, observable, and fast. He did it without breaking production, and he did it without being precious about the old code.

Jan kept everything running while we were actively moving pieces around underneath him.

---

## What's different now

We're not a monolith company anymore. Adding a new exchange connector doesn't require touching the payments API. The checkout orchestrator can be deployed independently. The fee engine has tests.

The monolith was a good decision in 2021. It would have been the wrong decision in 2024. We made the right call at the right time on both ends.

---

The `mixpay-api-legacy` repo is archived and tagged `monolith-final-2025-11-12`. You can still read it. I'd recommend you don't.

— Markus
