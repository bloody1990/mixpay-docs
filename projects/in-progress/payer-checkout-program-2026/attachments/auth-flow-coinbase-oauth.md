# Coinbase OAuth — payer checkout auth

**owner:** @georgi · **v1.0**

---

## flow overview

Coinbase uses **OAuth 2.0** with brokerage scopes. Payer signs into Coinbase; MixPay receives short-lived token on backend (never exposed to browser except session cookie for callback).

---

## steps

1. **coinbase_oauth** (redirect)  
   - URL: `https://www.coinbase.com/oauth/authorize?...`  
   - Proxied via `proxy-gateway` provider `brightdata`.  
   - Scopes (prod): `wallet:accounts:read`, `wallet:transactions:send` (exact list legal + Coinbase app review).

2. **poll_auth_status**  
   - Exchange code for token server-side.  
   - Mock: auto-complete after 2 polls.

3. **coinbase_send_preview** (confirm)  
   - Display send amount, network fee estimate from `POST /api/v3/brokerage/convert/quote` if conversion needed.

---

## token handling

| item | storage |
|------|---------|
| access_token | Redis session vault key `checkout:coinbase:{sessionId}` TTL 15m |
| refresh | not stored v1 |
| payer coinbase id | audit log only |

---

## differences vs Binance

| aspect | Coinbase | Binance |
|--------|----------|---------|
| Auth type | OAuth | API key + redirect |
| Proxy | yes | yes |
| Payer account | Coinbase login | Binance login |
| Typical user | USDC holders | USDT/BNB |

---

## failure modes

- **invalid_grant** — payer denied; show AUTH_DENIED  
- **rate_limit** — rotate proxy provider to `oxylabs` (orchestrator retry once)  
- **scope insufficient** — merchant misconfigured app — ops runbook section 4.2  

---

_callback URL registered in Coinbase dev portal: `https://pay.mixpay.io/checkout/*/auth/callback` — @rasmus owns cert_
