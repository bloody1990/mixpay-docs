# Mission & values

**Mission (2022+):** Make crypto payments as straightforward as card checkout for businesses that already hold digital assets.

**Mission (2021, retired):** Send money to friends in crypto as easily as a text message.  
— still on an old t-shirt in the tallinn closet. @helene please stop reordering those.

---

## why this mission (internal narrative)

**@lena (2022 all-hands):** Businesses were already using crypto — we were just serving the wrong user. Finance teams don't want a "wallet app." They want fewer manual steps, clearer records, and providers they already trust (binance, coinbase, custody).

**@elena (2025 product offsite):** Conversion is the unlock — payers and treasuries don't hold the same asset. We're not fighting visa; we're fighting spreadsheets and withdrawal forms.

---

## values

### 1. Custody clarity

We never blur who holds funds. Legal and merchants should get the same story.

**tension:** marketing copy vs compliance — ongoing. @amira owns external phrasing reviews.

### 2. Boring reliability

Excitement belongs in demos, not friday deploys. Incidents hurt small merchants who can't absorb downtime.

**@markus:** "I'd rather explain a late feature than a double charge." (see MPAY-INC-88)

### 3. Plain language

With merchants, regulators, and each other. No "web3 synergy" in customer emails.

**@ingrid** runs support style guide — wiki page half-written.

### 4. Default open

Internal docs and runbooks in git. Okrs and plans in wiki export (messy but public-to-company).

**exception:** client contracts, salary bands, board decks.

---

## operating principles (2024 eng)

from @markus berlin offsite — not "values" but teams reference them:

| principle | meaning |
|-----------|---------|
| REST between services | no surprise message buses without adr |
| provider weirdness stays in connectors | payments-core stays boring |
| finance reports can be raw sql | correctness > orm purity |
| delete features aggressively | fiat ramp, widget, consumer |

---

## who embodies what (informal)

| value | shout-outs |
|-------|------------|
| custody clarity | @amira, @petra |
| boring reliability | @kristjan, @nadia |
| plain language | @ingrid, @marco |
| default open | @hugo (exports), @rasmus (terraform in git) |

---

## anti-values (things we try not to do)

- chase retail trends (nft invoices, consumer social)
- promise fiat rails without license path
- custom one-off code per merchant without squad sign-off
- hide incidents from cs (@mateo escalation rule)

---

_questions: @elena or #culture (channel mostly memes)_
