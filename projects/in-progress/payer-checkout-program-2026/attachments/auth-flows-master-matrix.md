# Auth flows — master matrix (all integrations)

**owner:** @georgi · **v1.1** · companion docs 05–08 per provider

---

## summary table

| integration | category | authFlowType | steps | proxy | avg duration (mock) | avg duration (prod est.) |
|-------------|----------|--------------|-------|-------|---------------------|--------------------------|
| binance | exchange | api_key | 3 | yes | 4s | 45–90s |
| coinbase | exchange | oauth | 3 | yes | 4s | 30–60s |
| kraken | exchange | api_key | 2 | yes | 3s | 60–120s |
| metamask | wallet | wallet_connect | 3 | no | 5s | 15–40s |
| walletconnect | wallet | wallet_connect | 2 | no | 4s | 20–50s |
| fireblocks | custody | custodian | 1 | no | 2s | 5–600s (policy) |

---

## step types (catalog vocabulary)

| step | meaning | frontend behavior |
|------|---------|-------------------|
| `redirect` | Browser navigates to provider OAuth | Show link or auto-redirect; return URL to `/checkout/{linkId}/auth/callback` |
| `poll` | Server-side state not ready | Call `auth/poll` on interval |
| `client` | In-browser wallet SDK | `clientAction` in auth/start response |
| `sign` | EIP-191 / personal_sign | Wallet popup |
| `confirm` | Human confirms amount on provider | Final review screen before MixPay confirm |
| `qr` | WalletConnect pairing | Display QR component (v1 placeholder text) |

---

## orchestrator state machine

```
integration_selected
    → POST auth/start → auth_in_progress
    → GET auth/poll (repeat) → auth_complete
    → POST confirm → confirmed
```

If poll exhausts steps without `done`, remain `auth_in_progress` and surface error.

---

## error codes (orchestrator → frontend)

| code | meaning | payer message |
|------|---------|---------------|
| AUTH_TIMEOUT | poll &gt; 5 min | Authorization timed out. Try again. |
| AUTH_DENIED | provider rejected | Provider declined access. |
| PROXY_502 | proxy-gateway fail | Temporary connection issue. |
| NO_CONNECTION | merchant lacks connection | Merchant cannot accept via this method. |

---

## per-provider deep dives

- Binance: doc 05 (SAPI withdrawal scope, IP whitelist via proxy egress)  
- Coinbase: doc 06 (OAuth2 brokerage scope)  
- Wallets: doc 07  
- Fireblocks: doc 08  

---

_open item: Kraken websocket auth deferred Q3 — matrix row stays 2-step poll only_
