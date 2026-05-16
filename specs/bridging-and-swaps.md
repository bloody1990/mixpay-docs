# Bridging & swaps — product & technical spec

**authors:** @priya @zara @elena · **legal gate:** ../legal/bridge-swap-regulatory-review.md  
**related TDDs:** TDD-003, TDD-025, TDD-033, TDD-034, TDD-035, TDD-038, TDD-046

---

## definitions

| term | meaning at MixPay |
|------|-------------------|
| **conversion** | same user intent, possibly different asset, often same chain — uses exchange convert or 0x quote |
| **swap** | exchange of one crypto asset for another on **same chain** |
| **bridge** | move value across chains; may include swap on destination |

---

## architecture (target state)

```
payments-api ConversionQuoteService
        │
        ├── pricing-service (reference rates)
        ├── exchange connector POST /v1/convert  (CEX native)
        ├── 0x Swap API (dex same-chain)         (optional per merchant)
        └── bridge-orchestrator (future)         (Li.Fi / Socket quote only)
```

---

## same-chain swap routes (implemented + planned)

| provider | upstream API | connector | status |
|----------|--------------|-----------|--------|
| Binance | `POST /sapi/v1/convert/getQuote`, `acceptQuote` | mixpay-exchange-binance | prod |
| Coinbase | `POST /api/v3/brokerage/convert/quote` | mixpay-exchange-coinbase | prod |
| Kraken | `POST /0/private/AddOrder` (pair trade) | mixpay-exchange-kraken | beta |
| OKX | `POST /api/v5/trade/order` + convert | mixpay-exchange-okx | stub |
| Gemini | `POST /v1/order/new` | mixpay-exchange-gemini | stub |
| 0x | `GET /swap/v1/quote` | payments-api inline client | T1 addendum |

---

## cross-chain bridge routes (planned 2026 H2)

| bridge aggregator | API | role |
|-------------------|-----|------|
| Li.Fi | `GET https://li.quest/v1/quote` | primary eval |
| Socket (Bungee) | `GET https://api.socket.tech/v2/quote` | backup |
| Wormhole Connect | widget + REST | **not approved** legal |

**flow (model B):**

1. `POST /v1/conversion/quotes` with `crossChain: true` + `destinationChainId`
2. payments-api calls bridge orchestrator (new internal service or module)
3. quote returns: bridge provider, est. time, fees, **merchant wallet** as executor
4. merchant/custody connector signs & broadcasts — MixPay never holds funds

---

## slippage & fees

- default slippage 50 bps (`ConversionEngine:DefaultSlippageBps`)
- platform fee via `FeeEngine` on notional out
- bridge gas estimates surfaced in checkout (@yasmin disclosure UI)

---

## failure modes

| error | meaning |
|-------|---------|
| `SWAP_QUOTE_EXPIRED` | ttl exceeded |
| `BRIDGE_UNSUPPORTED_ROUTE` | no route Li.Fi |
| `BRIDGE_LEGAL_BLOCKED` | jurisdiction |
| `EXCHANGE_CONVERT_MIN_NOTIONAL` | binance min |

---

## repos

| repo | responsibility |
|------|----------------|
| mixpay-payments-api | quote orchestration, fee attach |
| mixpay-exchange-* | CEX convert/trade upstream |
| mixpay-pricing-service | mid-market reference |
| mixpay-bridge-orchestrator | **planned** Q3 2026 |

---

## project links

- completed: ../projects/completed/conversion-engine-v2.md
- planned: ../projects/planned/cross-chain-pilot-2026.md
- planned: ../projects/planned/bridge-orchestrator-2026.md

---

_old draft: multi-chain-support-draft.md — elena's, superseded by this doc for eng_
