exchange connectors

**API reference:** exchange-upstream-apis.md · **TDDs:** ../tdd/README.md (TDD-016–024)

## live (go microservices)

| provider | repo | port | upstream API family |
|----------|------|------|---------------------|
| binance | mixpay-exchange-binance | 5301 | Binance SAPI + Spot |
| coinbase | mixpay-exchange-coinbase | 5302 | Coinbase Advanced Trade / Brokerage |
| kraken | mixpay-exchange-kraken | 5310 | Kraken REST private |
| okx | mixpay-exchange-okx | 5311 | OKX API v5 |
| gemini | mixpay-exchange-gemini | 5312 | Gemini REST |
| bitstamp | mixpay-exchange-bitstamp | 5313 | Bitstamp HTTP API v2 |
| bybit | mixpay-exchange-bybit | 5314 | Bybit v5 |
| kucoin | mixpay-exchange-kucoin | 5315 | KuCoin REST |
| gate.io | mixpay-exchange-gateio | 5316 | Gate API v4 |

Each connector implements internal REST then calls provider withdraw/convert/trade endpoints per vendor docs.

## swaps & convert

`POST {connector}/v1/convert` wraps native exchange convert where available:

- binance: `/sapi/v1/convert/*`
- coinbase: `/api/v3/brokerage/convert/*`
- others: market order or pair trade endpoints

See bridging-and-swaps.md for cross-chain (Li.Fi) — not exchange connector.

## custody (python)

wallet-custody-upstream-apis.md

## routing

payments-api `Connections.Provider` → `ExchangeClient.SubmitExchangeTransferAsync`

config: `Exchanges:{provider}` in appsettings.

## legal

vendor DD: ../legal/vendor-due-diligence-index.md
