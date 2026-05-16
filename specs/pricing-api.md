# API Spec: Pricing Service

**Version:** v1  
**Owner:** Dimitar Georgiev, Priya Nair  
**Last updated:** January 2026  
**Status:** Stable  
**Base URL:** `http://pricing-service.internal:5900`  
**Auth:** `X-Service-Key` header (see ADR-023)

---

## Overview

The pricing service aggregates exchange rates from connected exchange connectors, caches them in Redis (ADR-019), and serves rate quotes to other services.

**Callers:**

- `payments-api` — get rate at checkout session creation and transfer execution
- `checkout-orchestrator` — get rate for displaying quote to payer
- `admin-api` — get rates for the merchant dashboard rate display
- `data-exports` — get historical rates (pass-through, not cached)

**Rate freshness:**
- Redis cache TTL: 90 seconds
- Background refresh loop: every 2 minutes (covers all known pairs)
- On cache miss: fetches from aggregator in real time (adds ~200–400ms latency)

**Spread:** Currently a flat global spread is applied. Per-client-tier spread is not yet implemented. Dimitar's TODO in `service.go`: "spread config per client tier." Enterprise clients (Nordledger, Meridian) get better rates via a separate out-of-band negotiation today — this is a manual process and a known gap.

---

## Authentication

All requests must include:

```
X-Service-Key: <service-key>
```

Stored in Azure Key Vault under `pricing-service-key`.

---

## Rates

### `GET /v1/rates/{base}/{quote}`

Get the current mid-market rate for a currency pair.

**Path parameters:**

| Param | Description |
|-------|-------------|
| `base` | Source currency (e.g. `BTC`, `ETH`, `USDC`) |
| `quote` | Target currency (e.g. `EUR`, `USD`, `USDC`) |

**Response `200 OK`:**

```json
{
  "base": "BTC",
  "quote": "EUR",
  "mid_price": 58240.50,
  "bid": 58180.00,
  "ask": 58301.00,
  "spread_pct": 0.0021,
  "sources": ["binance", "kraken"],
  "fetched_at": "2026-01-15T14:22:00Z",
  "cache_hit": true
}
```

**Response `404`:** If the pair is not supported or no rate data available.

```json
{ "error": "rate_not_found", "pair": "BTC/EUR" }
```

**Response `503`:** If all connectors fail and no cached rate exists.

```json
{ "error": "rate_unavailable", "detail": "All exchange connectors failed, no cached rate" }
```

**Supported pairs:** Dynamically determined by which connectors are healthy. Common pairs: BTC/EUR, ETH/EUR, USDC/EUR, BTC/USDC, ETH/USDC, LTC/EUR, SOL/EUR (Kraken only). Pairs supported by only one exchange are marked with `"sources": ["kraken"]` — these have no fallback if that connector goes down.

---

### `POST /v1/rates/batch`

Fetch rates for multiple pairs in a single request.

**Request body:**

```json
{
  "pairs": [
    { "base": "BTC", "quote": "EUR" },
    { "base": "ETH", "quote": "EUR" },
    { "base": "USDC", "quote": "EUR" }
  ]
}
```

**Response `200 OK`:**

```json
{
  "rates": [
    {
      "base": "BTC",
      "quote": "EUR",
      "mid_price": 58240.50,
      ...
    },
    {
      "base": "ETH",
      "quote": "EUR",
      "mid_price": 3142.20,
      ...
    },
    {
      "base": "USDC",
      "quote": "EUR",
      "mid_price": 0.9182,
      ...
    }
  ],
  "failed": []
}
```

If a pair fails, it's added to `"failed"` with an error code — the rest are still returned. Callers should handle partial results.

**Limit:** 20 pairs per request.

---

### `POST /v1/rates/refresh` (internal)

Force a refresh of all cached rates. Called by the background loop internally and also by the deploy runbook before smoke tests.

> **Access:** This endpoint is only callable with the admin service key. It is not meant for regular callers.

**Response `200 OK`:**

```json
{
  "pairs_refreshed": 14,
  "pairs_failed": 0,
  "duration_ms": 842
}
```

---

## Aggregation logic

The aggregator (`aggregator.go`) fetches rates from all healthy connectors concurrently and:

1. Collects all mid prices for the pair
2. Filters outliers where any single source deviates more than 2% from the median
3. Averages the remaining sources for the final `mid_price`
4. Computes `bid` and `ask` from the spread config

If only one source responds, its price is used directly (no filtering). If zero sources respond, the aggregator returns an error.

**Dead code note:** There is a commented-out `fetchFromCoinGecko` function in `aggregator.go` from before the exchange connector SDK was built (pre-2023). It should be deleted; it has been dead for 2+ years. Tracked as TD-015.

---

## Prometheus metrics

The pricing service exposes Prometheus metrics at `GET /metrics`:

| Metric | Type | Description |
|--------|------|-------------|
| `pricing_cache_hit_total` | counter | Cache hits |
| `pricing_cache_miss_total` | counter | Cache misses |
| `pricing_fetch_duration_seconds` | histogram | Aggregator fetch duration |
| `pricing_connector_errors_total` | counter | Labeled by connector |
| `pricing_rate_staleness_seconds` | gauge | Age of oldest cached rate |

These feed the Datadog dashboard. Alerts fire if `pricing_rate_staleness_seconds` > 300 for any pair (means refresh loop is stuck).

---

## Health

### `GET /health`

```json
{
  "status": "ok",
  "redis": "ok",
  "connectors": {
    "binance": "ok",
    "kraken": "degraded",
    "coinbase": "ok"
  }
}
```

Returns `200` even if individual connectors are degraded (the service can still serve from cache or remaining connectors). Returns `503` only if Redis is down AND all connectors are unhealthy.

---

## Known limitations

| Issue | Notes |
|-------|-------|
| Flat spread for all clients | Enterprise clients need per-tier config — Dimitar, backlog |
| Pairs hardcoded in `RefreshAll` | New pairs only picked up after redeploy |
| No historical rate storage | We only store current rates; data-exports uses rates-at-time-of-transfer from payments-api transfer records |
| CoinGecko dead code | Should be deleted — TD-015 |
