# Custody vs orchestration — legal memo (summary)

**counsel:** Teder, Raud & Partners · **date:** 2024-08 · **owner:** @amira  
**classification:** confidential — full memo in drive

---

## question

Does MixPay "hold" or "control" crypto when routing payments through merchant exchange/custody APIs?

---

## conclusion (summary)

When merchants provide API keys / custody credentials and funds remain at **licensed third-party providers**, MixPay acts as **agent/technical processor**. MixPay does not require additional custody license **provided**:

1. no omnibus wallets operated by MixPay
2. no ability to redirect funds to MixPay addresses
3. contracts clearly allocate regulatory responsibility to merchant

---

## rejected models

| model | reason |
|-------|--------|
| Omnibus settlement wallet | requires custody authorization |
| Fiat card on-ramp without EMI partner | killed 2024 |

---

## bridge/swap addendum (2026 pending)

Cross-chain where MixPay **selects bridge route** may increase regulatory scrutiny — see bridge-swap-regulatory-review.md.

---

## marketing guardrails

Approved: "connect your binance / fireblocks"  
Prohibited: "we hold", "instant settlement via mixpay wallet"
