# Merchant changelog (draft) — Payer choice checkout

**author:** @luca · **target publish:** 2026-05-01 GA

---

## What’s new

Your customers can now **choose how they pay** when opening a payment link — directly from Binance, Coinbase, MetaMask, Kraken, Fireblocks, or WalletConnect — without leaving a familiar experience.

## What you need to do

1. Ensure you have an active **connection** for each method you want to offer payers.  
2. Share payment links as before — URLs now open the new checkout at `/checkout/{id}`.  
3. Webhooks for `transfer.updated` are unchanged.

## Benefits

- Lower payer drop-off (pilot merchants saw +8–11 pts conversion in staging).  
- Fewer “how do I pay from Binance?” support tickets.

## Notes

- Exchange connections may route via MixPay’s **secure network partners** (compliance-approved).  
- Wallet payments continue to work in-browser.

---

_feedback: merchants@mixpay.io before publish_
