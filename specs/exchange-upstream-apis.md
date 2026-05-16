# Exchange upstream API reference

**owner:** @dimitar · **compliance:** @petra (vendor DD)  
Maps MixPay connector methods → **real exchange REST APIs**. Mock repos simulate responses; prod uses these paths.

---

## Binance (`mixpay-exchange-binance`)

**Base:** `https://api.binance.com` (spot) · `https://api.binance.com/sapi` (wallet/convert)  
**Auth:** HMAC SHA256 `X-MBX-APIKEY` + signature query params  
**Docs:** https://binance-docs.github.io/apidocs/spot/en/

| MixPay endpoint | Upstream API | method | notes |
|-----------------|--------------|--------|-------|
| `POST /v1/transfers` | `/sapi/v1/capital/withdraw/apply` | POST | `coin`, `network`, `address`, `amount` |
| transfer status | `/sapi/v1/capital/withdraw/history` | GET | poll by `id` |
| `GET /v1/balances/{client}` | `/sapi/v1/capital/config/getall` + `/api/v3/account` | GET | free balances |
| `POST /v1/convert` | `/sapi/v1/convert/getQuote` → `/sapi/v1/convert/acceptQuote` | POST | convert v2 |
| credentials validate | `/sapi/v1/account/apiRestrictions` | GET | permissions check |

**Rate limits:** 429 → map `TRANSFER_RATE_LIMITED` (implemented Q3 2025)

---

## Coinbase (`mixpay-exchange-coinbase`)

**Base:** `https://api.coinbase.com` (Advanced Trade / Brokerage)  
**Auth:** CDP API key JWT or legacy key + passphrase  
**Docs:** https://docs.cdp.coinbase.com/advanced-trade/docs/welcome

| MixPay | Upstream | method |
|--------|----------|--------|
| `POST /v1/transfers` | `/api/v3/brokerage/orders` (market sell) + `/api/v3/brokerage/withdrawals` | POST |
| balances | `/api/v3/brokerage/accounts` | GET |
| `POST /v1/convert` | `/api/v3/brokerage/convert/quote` + `convert/trade` | POST |
| validate | `/api/v3/brokerage/key_permissions` | GET |

**Note:** coinbase prime travel rules API separate for T1 — nordledger path.

---

## Kraken (`mixpay-exchange-kraken`)

**Base:** `https://api.kraken.com`  
**Auth:** HMAC-SHA512 `API-Key` + `API-Sign`  
**Docs:** https://docs.kraken.com/rest/

| MixPay | Upstream | method |
|--------|----------|--------|
| `POST /v1/transfers` | `/0/private/Withdraw` | POST |
| status | `/0/private/WithdrawStatus` | POST |
| balances | `/0/private/Balance` | POST |
| `POST /v1/convert` | `/0/private/AddOrder` | POST |
| validate | `/0/private/GetWebSocketsToken` | POST |

---

## OKX (`mixpay-exchange-okx`)

**Base:** `https://www.okx.com`  
**Auth:** OK-ACCESS-KEY, SIGN, TIMESTAMP, PASSPHRASE  
**Docs:** https://www.okx.com/docs-v5/en/

| MixPay | Upstream | method |
|--------|----------|--------|
| `POST /v1/transfers` | `/api/v5/asset/withdrawal` | POST |
| status | `/api/v5/asset/withdrawal-history` | GET |
| balances | `/api/v5/account/balance` | GET |
| `POST /v1/convert` | `/api/v5/trade/order` + one-click convert endpoints | POST |
| validate | `/api/v5/account/config` | GET |

---

## Gemini (`mixpay-exchange-gemini`)

**Base:** `https://api.gemini.com`  
**Auth:** HMAC base64 payload headers  
**Docs:** https://docs.gemini.com/rest-api/

| MixPay | Upstream | method |
|--------|----------|--------|
| `POST /v1/transfers` | `/v1/withdraw/{currency}` | POST |
| status | `/v1/transfer/{transferId}` | GET |
| balances | `/v1/balances` | POST |
| `POST /v1/convert` | `/v1/order/new` | POST |
| validate | `/v1/account` | POST |

---

## Bitstamp (`mixpay-exchange-bitstamp`)

**Base:** `https://www.bitstamp.net/api/v2/`  
**Auth:** HMAC SHA256 v2 headers  
**Docs:** https://www.bitstamp.net/api/

| MixPay | Upstream | method |
|--------|----------|--------|
| `POST /v1/transfers` | `/withdrawal/open/` | POST |
| balances | `/account_balances/` | POST |
| convert | `/buy/market/` or `/sell/market/` | POST |

---

## Bybit (`mixpay-exchange-bybit`)

**Base:** `https://api.bybit.com`  
**Docs:** https://bybit-exchange.github.io/docs/v5/intro

| MixPay | Upstream | method |
|--------|----------|--------|
| withdraw | `/v5/asset/withdraw/create` | POST |
| balances | `/v5/account/wallet-balance` | GET |
| trade | `/v5/order/create` | POST |

**DD status:** incomplete @petra Q2 2026

---

## KuCoin (`mixpay-exchange-kucoin`)

**Base:** `https://api.kucoin.com`  
**Docs:** https://www.kucoin.com/docs-new/

| MixPay | Upstream | method |
|--------|----------|--------|
| withdraw | `/api/v1/withdrawals` | POST |
| balances | `/api/v1/accounts` | GET |
| trade | `/api/v1/orders` | POST |

---

## Gate.io (`mixpay-exchange-gateio`)

**Base:** `https://api.gateio.ws/api/v4`  
**Docs:** https://www.gate.io/docs/developers/apiv4/

| MixPay | Upstream | method |
|--------|----------|--------|
| withdraw | `/withdrawals` | POST |
| balances | `/spot/accounts` | GET |
| trade | `/spot/orders` | POST |

---

## internal contract (all connectors)

MixPay services call connectors only:

```
POST {connector}/v1/transfers
POST {connector}/v1/convert
GET  {connector}/v1/balances/{clientId}
POST {connector}/internal/v1/credentials/validate
```

Connectors own upstream auth, retries, id mapping → `externalRef`.

---

_see per-exchange TDDs TDD-016–TDD-024 · vendor DD ../legal/vendor-due-diligence-index.md_
