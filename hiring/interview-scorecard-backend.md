# Interview Scorecard: Senior Backend Engineer

**Role:** Senior Backend Engineer (Berlin or Sofia)  
**Hiring manager:** Nadia (process), Markus (final decision)  
**Technical lead:** Markus or Viktor (technical screen)  
**Version:** v3 (updated January 2026 — added C# specifics, removed LeetCode signal questions)

---

## Scoring guide

For each criterion, score 1–4:

| Score | Label | Meaning |
|-------|-------|---------|
| 4 | Strong Yes | Exceeds expectations clearly |
| 3 | Yes | Meets expectations |
| 2 | Lean No | Some gaps, borderline |
| 1 | No | Clear miss |

A hire requires: aggregate score ≥ 3.0, no single score of 1, and no red flags from the values screen.

---

## Stage 1: Technical screen (45 min, Markus or Viktor)

### 1a. System design fundamentals

**Question prompt:** "Walk me through how you'd design an idempotent payment processing API. A merchant sends us a transfer request, and we initiate a withdrawal to their exchange account. What are the failure modes and how do you handle them?"

**Looking for:**
- Recognizes idempotency as a key requirement
- Mentions idempotency keys (e.g., stored in DB, checked before processing)
- Identifies failure modes: network partition, downstream timeout, DB write fails after exchange call succeeds
- Talks about at-least-once vs. exactly-once semantics
- Understands the tradeoff between retrying and deduplicating

**Red flags:**
- Thinks retrying is simply "try again" with no deduplication
- Doesn't mention the case where the exchange call succeeds but our DB write fails
- Over-engineers (talks about distributed sagas for a CRUD payment endpoint)

**Score guide:**
- 4: Correctly identifies the double-spend problem without prompting, proposes a concrete solution (e.g., unique constraint on idempotency key + status machine)
- 3: Gets idempotency right with some prompting, understands basic failure modes
- 2: Understands retries but not deduplication, or vice versa
- 1: No clear model for failure handling

**Historical note:** INC-041 (Binance double settlement) was caused by exactly this — we didn't have `clientOrderId` idempotency on the exchange call. Good candidates will rediscover this problem independently.

---

### 1b. C# / .NET proficiency

**Question prompt:** "Tell me about a non-trivial C# system you've built. What were the interesting technical decisions?"

**Looking for:**
- Comfortable with async/await patterns, knows the difference between `Task`, `ValueTask`, and sync-over-async pitfalls
- Has experience with EF Core or similar ORM — knows when to use it and when to drop to raw SQL
- Experience with dependency injection, middleware, minimal API or MVC
- Understands performance considerations (not hypothetical — can cite a real scenario)

**Red flags:**
- Thinks async/await eliminates threading concerns entirely
- Has only built toy apps or tutorial-grade code
- No experience with SQL in a .NET context (EF-only, never written a JOIN)

**Score guide:**
- 4: Deep experience, can reason about EF Core internals, has solved hard async bugs
- 3: Solid experience, comfortable with day-to-day patterns
- 2: Some C# but limited .NET ecosystem depth
- 1: C# adjacent (Java/Kotlin background) with no meaningful .NET experience

**Note:** We're happy to hire someone with Java/Kotlin background who is eager to learn .NET. Score the relevant experience, note the gap, factor into onboarding plan.

---

### 1c. Data modeling and SQL

**Question prompt:** "Design the schema for a double-entry ledger for merchant settlements. Each transfer results in a settlement entry. What tables would you create, and why?"

**Looking for:**
- Two separate concerns: the entries (immutable) and the running account balance
- Immutability: entries are not updated, only new entries are added (reversals create new entries)
- Index design: knows to index on `client_id`, `created_at`, `currency` for common query patterns
- Can talk about the tradeoff between recomputing balance from entries vs. maintaining a running balance

**Bonus:** Mentions the double-entry constraint — every credit has a corresponding debit.

**Score guide:**
- 4: Identifies immutability and reversals without prompting, discusses running balance vs. recompute tradeoff, suggests useful indexes
- 3: Gets the basic schema right with some prompting
- 2: Gets tables but misses immutability (thinks updates are fine), or doesn't know how to handle reversals
- 1: No clear data modeling instincts

---

## Stage 2: Take-home exercise (async, 3–4h)

**Sent after technical screen. Due within 5 business days.**

The take-home uses a simplified version of a real problem from our codebase. Current exercise (v4, updated Q4 2024):

> "You're given a partially implemented Go webhook delivery service. It should deliver events at-least-once with exponential backoff retry. There are three bugs: one correctness bug, one race condition, and one that causes duplicate deliveries under concurrent load. Find them, fix them, and add tests. You may refactor anything that bothers you."

We use Go for this exercise because it's a good signal for problem-solving regardless of language background. We're not testing Go knowledge — we're testing debugging, reasoning under ambiguity, and test-writing discipline.

**Evaluation rubric:**

| Criterion | Weight |
|-----------|--------|
| Bug 1 found and fixed correctly | 25% |
| Bug 2 (race condition) found | 25% |
| Bug 3 (duplicate delivery) found | 25% |
| Tests added / quality | 15% |
| Code quality of the fix | 10% |

We do not penalize for not finding all three bugs. Finding 2/3 with solid fixes and good tests is a pass.

**Red flag:** Rewrites the entire service. We want to see ability to reason about existing code, not preference for greenfield.

**Evaluator:** Viktor or Priya (primary). Markus reviews before final interview invite.

---

## Stage 3: Final interview (2–3 people, 90 min)

Three segments:

### 3a. Technical deep dive (30 min, Markus + Viktor)

Review the take-home live. Candidate walks through their findings and fixes. We ask follow-up questions:
- "What other approaches did you consider for bug 2?"
- "If this service needed to handle 1,000 deliveries/second, what would change?"
- "How would you test this in production without a test environment?"

Looking for: self-awareness about tradeoffs, ability to explain decisions, not defensive about feedback.

---

### 3b. Working style and values (30 min, Nadia + one engineer)

**Questions we ask:**

1. "Tell me about a production incident you were involved in. What was the root cause, and what did you do differently after?"
   - Looking for: post-incident learning, no-blame language, concrete changes made

2. "Describe a time you disagreed with a technical decision that got made anyway. How did you handle it?"
   - Looking for: ability to advocate clearly, then commit to the decision
   - Red flag: "I just did it anyway" (passive) or "I kept pushing until they agreed" (doesn't know when to stop)

3. "Tell me about something you built that you're not proud of. What would you do differently?"
   - Looking for: intellectual honesty, specific reflection
   - Red flag: "Actually I think it was fine" or inability to be specific

4. "We work async-first across Berlin, Sofia, Tallinn, Amsterdam. How do you work well in that environment?"
   - Looking for: proactive communication, writing culture, respect for timezones

---

### 3c. Role specifics (30 min, Marco or Elena)

For this segment we explain what the engineer would actually be working on: payments-api features, ledger service, exchange connectors. Candidate can ask questions.

We're looking for genuine interest in the domain (payments infrastructure, compliance) — not required, but matters for engagement. We've had engineers who were clearly just treating this as a C# job and not engaging with the domain. They tend to not last.

---

## Final scoring

After the final interview, each interviewer submits their scores independently before the debrief.

**Debrief structure:**
1. Each person shares their overall score + one highlight + one concern
2. If aggregate ≥ 3.0 with no 1s: lean toward offer, discuss comp
3. If there's a 2 on a core criterion: discuss whether it's a ramp risk or a deal-breaker
4. Red flags are discussed explicitly — any red flag requires unanimous agreement to proceed

---

## Compensation guidance

| Level | Base range | Equity |
|-------|------------|--------|
| Senior (3–6 YOE) | €85k–€100k Berlin / €65k–€80k Sofia | Standard package |
| Senior+ (6+ YOE) | €100k–€115k Berlin / €80k–€90k Sofia | Enhanced equity |

Equity: EMI options, 4-year vest, 1-year cliff. Pool is 8% of fully diluted equity, substantially granted.

We do not negotiate on salary bands. If a candidate's expectation is above the top of the range, Nadia checks with Tomás before proceeding.

---

## Candidates who were hired via this process

- Viktor Hristov (Sofia, Q3 2022) — hired before this scorecard existed, but retroactively would score 4/4/3
- Sara Lindqvist (Berlin, April 2026) — scored 4/3/4, strong feedback from Viktor on take-home

## Candidates who were rejected and why (for calibration)

- [2024, Berlin candidate, anonymized]: Strong technical screen (4/4), weak take-home (found 1/3 bugs, poor test quality). Invited to final anyway. In debrief, couldn't explain the race condition clearly when asked. Rejected. Viktor: "Didn't understand concurrent execution."
- [2024, Sofia candidate]: Strong C# background, but hadn't worked on a production system. Take-home showed inability to reason about existing code — rewrote the whole thing. Rejected.
- [2025, Berlin candidate]: Excellent take-home. Final interview flagged values concern: described a past incident as entirely someone else's fault with no reflection. Nadia and Markus: unanimous no.
