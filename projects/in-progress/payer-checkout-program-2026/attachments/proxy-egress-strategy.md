# Proxy egress strategy — exchange API protection

**owner:** @kristjan · **v1.0** · **service:** `mixpay-proxy-gateway`

---

## problem

Binance and Coinbase rate-limit and **IP-ban** datacenter ranges used by cloud providers. MixPay Container Apps egress in `westeurope` hit **403 bursts** in Jan 2026 during connector testing (incident MPAY-INC-91).

---

## solution

Dedicated **proxy-gateway** microservice:

- Accepts `POST /internal/v1/proxy/forward` with `integration_id`, `upstream_url`, `method`, optional `body`.  
- Selects provider pool: `brightdata`, `oxylabs`, `smartproxy`.  
- Returns `routeId`, `egress_ip`, `status_code`, truncated `body`.  
- Orchestrator stores `proxyRouteId` on checkout session.

---

## routing rules (v1)

| integration_id | default provider | fallback |
|----------------|------------------|----------|
| binance | brightdata | oxylabs |
| coinbase | brightdata | oxylabs |
| kraken | oxylabs | smartproxy |
| other | oxylabs | — |

---

## what goes through proxy

| traffic | proxy? |
|---------|--------|
| OAuth authorize HTML | yes |
| OAuth token exchange | yes |
| Exchange REST (SAPI) | yes |
| Wallet JSON-RPC | no |
| Fireblocks API | no |
| Internal MixPay services | no |

---

## observability

- Log `routeId` + `provider` + `integration_id` (no response bodies with secrets).  
- Datadog metric: `mixpay.proxy.forward.total` by provider/status.  
- Alert if 502 &gt; 5% over 15m.

---

## cost controls

- €6.2k/mo budget cap — throttle non-checkout traffic to direct egress in dev.  
- @eva reviews invoice monthly.

---

_see vendor comparison doc 10_
