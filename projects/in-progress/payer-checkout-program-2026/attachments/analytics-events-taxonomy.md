# Analytics events taxonomy — checkout

**owner:** @luca · **v0.8** · **tool:** Mixpanel + internal audit

---

## payer events (frontend → segment)

| event | properties | when |
|-------|------------|------|
| checkout_viewed | linkId, amount, currency | page load |
| checkout_amount_confirmed | sessionId, payerAmount | continue click |
| checkout_integration_selected | sessionId, integrationId | tile click |
| checkout_auth_started | sessionId, integrationId | start auth |
| checkout_auth_poll | sessionId, stepIndex | each poll |
| checkout_auth_completed | sessionId, durationMs | poll done |
| checkout_confirmed | sessionId, transferId | success |
| checkout_failed | sessionId, errorCode | any failure |

---

## server events (orchestrator)

| event | properties |
|-------|------------|
| checkout_session_created | clientId, linkId |
| checkout_proxy_used | provider, integrationId, routeId |
| checkout_transfer_executed | transferId, integrationId |

---

## dashboards

- Funnel: viewed → confirmed  
- Drop-off by integration  
- Proxy 502 rate overlay  

---

## GDPR

No payer email in events v1. `payerId` is anonymous UUID in sessionStorage.

---

_backlog: tie to HubSpot merchant campaigns — @klara_
