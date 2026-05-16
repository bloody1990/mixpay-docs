# Fireblocks custody — payer checkout path

**owner:** @oleg · **v0.7**

---

## when this applies

Merchant treasury is on **Fireblocks**; payer is an authorized signer on merchant vault (common B2B). Payer does not connect personal MetaMask — they approve in Fireblocks mobile/console.

---

## catalog flow

Single step: **poll** — `custody_policy_poll`

Orchestrator polls `mixpay-custody-fireblocks` internal status until policy engine returns `APPROVED` or timeout.

---

## sequence

1. Confirm step on MixPay UI creates internal transfer request to custody connector.  
2. Fireblocks TAP policy routes to payer’s device.  
3. Poll every 3s, max 10 min.  
4. On approval, custody returns `txHash`; payments-api marks session `confirmed`.

---

## proxy

`requiresProxy: false` — Fireblocks API called from MixPay static egress allowlisted in Fireblocks console.

---

## compliance

Custody memo cross-ref: legal/custody-third-party-memo.md — payer is not MixPay customer; merchant remains controller.

---

## metrics

Acme vault 2 pilot: median approval **127s** (Feb 2026 test env).
