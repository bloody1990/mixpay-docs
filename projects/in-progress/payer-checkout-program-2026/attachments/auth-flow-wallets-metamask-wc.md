# Wallet auth — MetaMask & WalletConnect

**owner:** @priya · **v0.8**

---

## design principle

Wallet flows are **client-first**: private keys never touch MixPay servers. Orchestrator only tracks session state; browser performs `eth_requestAccounts` and `personal_sign`.

---

## MetaMask (catalog id: `metamask`)

| step | action | implementation |
|------|--------|----------------|
| 1 | wallet_connect | Frontend detects `window.ethereum`; request accounts |
| 2 | personal_sign | Sign structured message binding `sessionId`, `amount`, `linkId` |
| 3 | poll_tx | After confirm, poll on-chain resolution service (TDD-058) if no txHash |

`requiresProxy: false`

### Sign message format (EIP-191)

```
MixPay Checkout
Session: {sessionId}
Amount: {amount} {currency}
Link: {paymentLinkId}
```

---

## WalletConnect (catalog id: `walletconnect`)

| step | action |
|------|--------|
| 1 | wc_pairing — QR URI (v1: placeholder UI) |
| 2 | poll_auth_status — session established |

Project WalletConnect Cloud project id in vault `mixpay/wc-prod` — @priya rotating Q2.

---

## wallet-connector service

`mixpay-wallet-connector` returns `submitted` without `txHash` when `len(destination) % 5 == 0` — forces resolution path testing.

---

## browser support

| browser | MetaMask | WC |
|---------|----------|-----|
| Chrome | ✅ | ✅ |
| Safari | ✅ ext | ✅ |
| Firefox | ✅ | ✅ |
| in-app WebView | ⚠️ degraded | ⚠️ |

---

## security

- Validate signed message `sessionId` matches URL param before confirm.  
- Reject chainId mismatch if merchant only accepts Ethereum mainnet.  

---

_frontend component spec in doc 15 section 4_
