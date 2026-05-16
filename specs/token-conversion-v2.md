token conversion

march 2026 notes — payments + connectors

**problem:** payer has USDT on binance, merchant only settles USDC. need quote + fees before checkout completes.

tables (migration 003): ClientSupportedTokens, PayerAcceptedTokens, ConversionQuotes, ConversionRoutes, ConversionExecutions, ClientConversionConfig.

flow:
1. checkout sees from ≠ to token
2. POST /v1/conversion/quotes
3. fee engine attaches line items
4. accept quote → transfer → maybe POST /v1/convert on exchange or data-exports /v1/conversion/execute

config per merchant in ClientConversionConfig (auto convert, slippage bps, quote ttl, cross-chain flag).

caching: redis rates 30s, binance convert cache ~2min.

cross-chain off by default. elena's multi-chain draft not approved.

older doc conversion-v1-swap-only in specs/archived/ assumed same symbol — ignore.
