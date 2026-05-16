# Integration catalog — technical specification

**service:** `mixpay-integrations-catalog` · **owner:** @markus · **v1.0**

---

## purpose

Single **read-only** catalog of payer-facing integrations. Payments-api, checkout-orchestrator, admin (future), and marketing site consume the same definitions. Prevents drift where frontend shows “Kraken” but orchestrator has no auth flow.

---

## data model (logical)

| field | type | notes |
|-------|------|-------|
| id | string | stable slug: `binance`, `metamask` |
| displayName | string | UI label |
| category | enum | `exchange` \| `wallet` \| `custody` |
| logoUrl | url | CDN path |
| authFlowType | enum | `oauth` \| `api_key` \| `wallet_connect` \| `custodian` |
| authSteps | array | ordered steps (see doc 04) |
| supportedAssets | string[] | filter hint |
| requiresProxy | bool | if true, orchestrator must use proxy-gateway |
| active | bool | soft delete |
| sortOrder | int | default display order |

SQL seed in migration `006_checkout_sessions.sql` table `IntegrationCatalog` mirrors this for reporting joins.

---

## API

### `GET /internal/v1/integrations`

Query: `category`, `asset` (optional filter).

Auth: `X-MixPay-Service-Key` (catalog key).

Response: `{ "integrations": [ ... ] }` — full objects including `authSteps` for orchestrator; public edge may strip steps for payer list endpoint on orchestrator.

### `GET /internal/v1/integrations/{id}`

Single integration.

### `GET /internal/v1/integrations/{id}/auth-flow`

Returns `{ integrationId, authFlowType, steps }` only.

---

## change process

1. PR to `mixpay-integrations-catalog/app/main.py` CATALOG list  
2. Update auth matrix doc 04  
3. QA scenario in doc 24  
4. Compliance review if new **custody** or **region**  

Adding provider #7 (OKX payer) targeted Q3 — placeholder row in catalog commented out.

---

## caching

- Orchestrator may cache catalog 5 min in-memory (not implemented v1).  
- CDN caches logos 24h.  

---

## related code

- Repo: `mixpay-integrations-catalog`  
- Docker: `integrations-catalog:8000`  
- Key: `dev-catalog-key` local  

_mock catalog in Python; prod reads from SQL replica eventually — ADR pending_
