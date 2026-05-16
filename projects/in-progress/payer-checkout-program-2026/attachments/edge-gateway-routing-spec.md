# Edge gateway — routing specification

**service:** `mixpay-edge-gateway` · **owner:** @rasmus · **v1.0**

---

## role

Single **north-south** HTTP entry for:

- Payer checkout (orchestrator)  
- Merchant API (payments-api)  
- Future: admin BFF (not v1)

Port local: **5080**. Prod: Application Gateway / Front Door (terraform module `edge_gateway`).

---

## route table

| path prefix | upstream | strip prefix |
|-------------|----------|--------------|
| `/v1/checkout` | checkout-orchestrator:8080 | no |
| `/v1/payment-links` | payments-api:8080 | no |
| `/v1/auth` | payments-api:8080 | no |
| `/v1/transfers` | payments-api:8080 | no |
| `/v1/connections` | payments-api:8080 | no |
| `/v1/conversion` | payments-api:8080 | no |
| `/v1/fees` | payments-api:8080 | no |
| `/v1/tokens` | payments-api:8080 | no |
| `/internal/v1/catalog` | integrations-catalog:8000 | no |

Unmatched → 404 JSON `{ "error": "no route", "path": "..." }`

---

## headers injected

| header | source |
|--------|--------|
| `X-MixPay-Context` | JSON blob from `build_context()` |
| `X-MixPay-Request-Id` | preserved or generated UUID |

Downstream services may log context for fraud rules (future).

---

## intel API

`GET /internal/v1/intel/recent?limit=50`

Ring buffer last 500 requests through gateway — **no bodies**, metadata only. Ops debugging only; not GDPR production without retention policy (doc 12).

---

## deployment

- Docker image in compose after `payments-api`  
- Health: `GET /health` on edge itself (not proxied)  
- HPA: min 2 replicas prod (terraform TBD)

---

_code: `mixpay-edge-gateway/app/routing.py`_
