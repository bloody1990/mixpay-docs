token catalog

sql tables Blockchains, Tokens, TokenImages, TokenPriceSnapshots.

cdn `cdn.mixpay.io/tokens/{symbol}/logo_128.png`

public `GET /v1/tokens` on payments-api.

admin search `GET /internal/v1/tokens` on admin-api.

images need sha256 after virus scan — process doc in notion not exported.

risk tiers: standard / elevated / restricted.

prices refreshed every **5 minutes** by batch job `mixpay-price-sync` — **job doesn't exist, prices are manual seed + stale snapshots**

listing status: listed, delisted, pending.
