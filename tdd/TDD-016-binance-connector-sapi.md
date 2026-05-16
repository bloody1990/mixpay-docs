# TDD-016: Binance Connector Sapi

| field | value |
|-------|-------|
| **status** | implemented |
| **target** | 2024 |
| **owner** | @georgi |
| **repo** | `mixpay-exchange-binance` |
| **primary interface** | `/sapi/v1/capital/withdraw/apply` |

---

## problem

Binance SAPI withdraw and convert integration.

---

## design summary

Connector signs Binance SAPI requests with merchant API key/secret from encrypted `ExchangeCredential` store (GORM). Internal `POST /v1/transfers` maps to Binance withdraw; returns `externalRef` = Binance `id`.

### request flow

```
payments-api → POST /v1/transfers (service key)
  → mixpay-exchange-binance
    → HMAC sign POST /sapi/v1/capital/withdraw/apply
    → poll GET /sapi/v1/capital/withdraw/history
```

### convert / swap

`POST /v1/convert` → `getQuote` (fromAsset, toAsset, fromAmount) → merchant accepts → `acceptQuote` → quoteId stored.

### error mapping

| Binance | MixPay |
|---------|--------|
| -4028 MIN_AMOUNT | `CONVERT_MIN_NOTIONAL` |
| 429 | `TRANSFER_RATE_LIMITED` |
| -1021 timestamp | retry with sync |

### code

- handler: `internal/handlers/api.go`, `conversion.go`
- upstream client: `internal/upstream/binance.go` (prod)
- cache: redis `binance:creds:{clientId}` 10m TTL

---

## upstream APIs

See ../specs/exchange-upstream-apis.md and ../specs/wallet-custody-upstream-apis.md where applicable.

---

## rollout

| phase | description |
|-------|-------------|
| design | this TDD |
| build | squad implementation |
| beta | T1 merchants optional |
| ga | feature flag removal |

---

## related

- project plan: ../projects/
- legal: ../legal/ where regulated
- OKRs: ../company/okrs/

---

_authors per owner · export from notion_
