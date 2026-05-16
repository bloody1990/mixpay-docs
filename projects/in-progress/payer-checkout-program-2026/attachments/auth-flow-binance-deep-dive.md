# Binance payer auth — deep dive

**owner:** @georgi · **v0.9** · **status:** mock in dev; prod OAuth Q3

---

## context

Binance does not offer a single “pay merchant” button. MixPay uses **merchant pre-linked API keys** on the backend; payer auth proves they control the **withdrawal** capability for the session (corporate treasury pattern).

---

## steps (v1 catalog)

1. **redirect** — `open_binance_oauth`  
   - Payer sent to Binance authorize URL (proxied).  
   - `state` = checkout `sessionId`.  
   - Callback: `/checkout/{linkId}/auth/callback?session=...&provider=binance`

2. **poll** — `poll_auth_status`  
   - Orchestrator checks mock “API key approved” after 1–2 polls.  
   - Prod: call `GET /sapi/v1/account/apiRestrictions` via proxy.

3. **confirm** — `confirm_withdraw_preview`  
   - Show fee network, min withdrawal, destination tag if XRP.  
   - Payer clicks Confirm on MixPay UI (not on Binance v1).

---

## proxy requirements

| call | why proxy |
|------|-----------|
| OAuth authorize | Geo + IP reputation |
| SAPI account endpoints | Rate limit per IP |
| Withdraw apply | **Critical** — ban risk |

`requiresProxy: true` in catalog. `proxyRouteId` stored on session.

---

## upstream references (real APIs)

| API | path |
|-----|------|
| Withdraw | `POST /sapi/v1/capital/withdraw/apply` |
| Account | `GET /api/v3/account` |

Connector repo: `mixpay-exchange-binance` — execution after confirm, not during auth.

---

## security notes

- Never return full API secret to frontend.  
- Payer auth is **delegation** to merchant’s existing Binance connection — legal reviewed doc 20.  
- IP whitelist on Binance key must include **proxy egress pool**, not MixPay app servers.

---

## test scenarios (doc 24)

- TC-BIN-01 happy path mock  
- TC-BIN-02 poll timeout  
- TC-BIN-03 proxy 502 fallback message  
- TC-BIN-04 merchant without binance connection → NO_CONNECTION  

---

@georgi to update when Binance changes SAPI withdraw whitelist rules (watch changelog monthly)
