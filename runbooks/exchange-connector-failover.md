# Runbook: Exchange Connector Failover

**Owner:** Priya (connectors team)  
**Last updated:** February 2026

---

## Overview

When an exchange connector becomes unhealthy, the payments API will fail transfers routed to that exchange. There is currently no automatic failover — we route to backup manually.

RFC-032 (connector health scoring) proposes automated failover. Not built yet.

---

## Detecting a connector issue

Health endpoints for each connector:
```
http://mixpay-exchange-binance:8080/health
http://mixpay-exchange-coinbase:8080/health
http://mixpay-exchange-kraken:8310/health
http://mixpay-exchange-okx:8080/health
http://mixpay-exchange-gemini:8080/health
http://mixpay-exchange-bitstamp:8080/health
http://mixpay-exchange-bybit:8080/health
http://mixpay-exchange-kucoin:8080/health
http://mixpay-exchange-gateio:8080/health
```

Grafana: `grafana.mixpay.internal/d/connectors` — shows success rate, p99, last error per connector.

Error patterns to look for in logs:
- `connector: upstream timeout` — exchange API slow/down
- `connector: auth failure` — API key expired or rotated on exchange side
- `connector: rate limit` — hitting exchange rate limits (usually Binance)

---

## Connector-specific notes

### Binance

Most critical connector (highest merchant volume). Binance has rate limits per UID and per IP.
- Rate limit errors: connector has exponential backoff, usually self-resolves in 2–5 min
- API key expiry: keys are in Key Vault as `binance-api-key` and `binance-api-secret`. Rotation: page Priya.
- Binance maintenance windows: usually ~30 min at 00:00-02:00 UTC. Not announced well. Check https://binance.com/en/support/announcement/.

### Coinbase

Coinbase Advanced Trade API is generally reliable. If seeing 401:
- Check that the API key hasn't been regenerated in the Coinbase portal — Priya owns this
- Coinbase uses IP allowlists — check that the egress IP of the connector is still allowed

### Kraken

Kraken has aggressive withdrawal review for first-time destinations. If new merchant destinations are being flagged:
- This is expected Kraken behavior, not a connector bug
- CS team needs to inform merchant: Kraken may take 24h to approve new withdrawal address

### OKX (staging only as of May 2026)

Not yet in production. Staging testing ongoing.

---

## Failover procedure

If a connector is unhealthy and transfers are failing:

**Step 1:** Identify which merchants are affected
```sql
-- Merchants with failed transfers in last 1h via specific exchange
SELECT c.name, t.integration_id, COUNT(*) as failed_count
FROM transfers t
JOIN clients c ON c.id = t.client_id
WHERE t.status = 'failed'
  AND t.created_at > DATEADD(HOUR, -1, GETUTCDATE())
  AND t.integration_id LIKE 'binance%'  -- adjust exchange
GROUP BY c.name, t.integration_id;
```

**Step 2:** Notify CS team (#merchant-support Slack) with: affected merchants, estimated duration, what to tell them

**Step 3 (optional):** If merchant has a backup exchange configured, update routing
```
PATCH /internal/v1/clients/{clientId}/default-exchange
Body: { "exchangeId": "coinbase" }
```
This is an internal admin endpoint. Only do this if the merchant has Coinbase (or other exchange) connected.

**Step 4:** Page Priya if:
- Connector has been down >15 min
- The issue is auth (API key), not exchange availability
- Multiple connectors are affected simultaneously

**Step 5:** Post in #incidents (SEV-2 if >20% of active transfers affected, SEV-3 otherwise)

---

## Restarting a connector

If container is in a bad state:

```bash
az containerapp revision restart \
  --name mixpay-exchange-binance \
  --resource-group mixpay-prod \
  --revision $(az containerapp show --name mixpay-exchange-binance \
    --resource-group mixpay-prod \
    --query "properties.latestRevisionName" -o tsv)
```

Connectors are stateless — restart is safe. In-flight withdrawal requests will be re-polled on startup.

---

## After failover

- [ ] Root cause documented in #incidents
- [ ] If API key rotation needed: coordinate with Priya and update Key Vault
- [ ] If Binance maintenance caused it: add to the calendar so we can warn merchants next time
- [ ] Update connector health dashboard if a new error pattern was discovered
