# Ops runbook — payer checkout

**owner:** @tomás · **on-call:** #incidents · **v0.9**

---

## service map

| service | health | port |
|---------|--------|------|
| edge-gateway | GET /health | 5080 |
| checkout-orchestrator | GET /health | internal |
| integrations-catalog | GET /health | 8000 |
| proxy-gateway | GET /health | 8000 |
| payments-api | GET /health | 5100 |

---

## dashboards

- Datadog: `checkout.sessions.created`, `checkout.confirm.success`, `proxy.forward.502`  
- Grafana: local compose only

---

## common alerts

### checkout.confirm.error_rate &gt; 5%

1. Check payments-api logs for `execute-transfer` failures.  
2. Verify merchant has `Connections` row for selected integration.  
3. Check exchange connector health.

### proxy.forward.502 spike

1. Check Bright Data status page.  
2. Failover: set env `PROXY_FORCE_PROVIDER=oxylabs` on orchestrator (undocumented — ask @kristjan).  
3. Pause Binance/Coinbase tiles via catalog `active=false` emergency.

### edge-gateway 404 spike

1. Verify path prefix in `routing.py` matches client request.  
2. Redeploy orchestrator if route drift.

---

## manual session fix

```sql
UPDATE CheckoutSessions SET Status='failed' WHERE Id='...' AND Status='auth_in_progress';
```

Only with ticket approval.

---

## deploy order

1. integrations-catalog  
2. proxy-gateway  
3. payments-api (migration 006)  
4. checkout-orchestrator  
5. edge-gateway  
6. frontend  

---

_escalation matrix in incident doc 22_
