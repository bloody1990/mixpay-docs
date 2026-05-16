# Runbook: Incident Response

**Owner:** Jan (SRE), Rauf (Security incidents)  
**Last updated:** January 2026  
**PagerDuty rotation:** see pd.mixpay.io (internal)

---

## Severity levels

| Level | Definition | Response time | Example |
|-------|-----------|---------------|---------|
| SEV-1 | Complete service outage, all payments failing, data loss | Immediate (24/7) | API down globally, DB unreachable |
| SEV-2 | Major degradation, significant % of merchants affected, financial impact | 30 min (business hours), 1h (off hours) | INC-054 (latency spike), INC-041 (double settlement) |
| SEV-3 | Isolated issue, limited merchant impact, no financial loss | Next business day | INC-067 (fee miscalculation) |
| SEV-4 | Minor bug, no merchant impact | Sprint planning | Configuration drift, stale docs |

---

## On-call rotation

Primary on-call covers payments-api, exchange connectors, and custody services. Rotation via PagerDuty.

Current schedule: Dimitar, Viktor, Priya, Jan (weekly rotation, Mon 09:00 CET handoff)

Escalation path:
1. On-call engineer (PagerDuty)
2. Markus (CTO) — for SEV-1 or if on-call doesn't respond within 15 min
3. Elena — for anything affecting merchant data or compliance
4. Tomás — for any financial impact >€5k

---

## Incident response steps

### Declare

1. Identify severity
2. Post in #incidents: `🚨 SEV-[N] — [brief description] — [IC: @you] — investigating`
3. For SEV-1/2: page Markus immediately, don't wait to investigate first

### Investigate

Common first checks:
```bash
# Container health
az containerapp show --name mixpay-payments-api --resource-group mixpay-prod \
  --query "properties.latestRevisionName"

# Recent logs (last 100 lines)
az containerapp logs show --name mixpay-payments-api \
  --resource-group mixpay-prod --tail 100

# Check Redis
redis-cli -u $REDIS_URL ping

# Check DB connectivity (from payments API health endpoint extended)
curl https://api.mixpay.io/health/detailed
```

Grafana dashboards:
- API overview: `grafana.mixpay.internal/d/payments-overview`
- Exchange connector health: `grafana.mixpay.internal/d/connectors`
- DB slow queries: `grafana.mixpay.internal/d/sql-perf`

### Mitigate

- For connector issues: see `exchange-connector-failover.md`
- For DB issues: page Viktor (C# data layer) or Dimitar (infrastructure)
- For auth issues: check Key Vault secret freshness, JWT signing key
- Reduce blast radius: consider routing traffic back to monolith — **this is no longer possible** (monolith decommissioned Nov 2025)

### Communicate

**Merchant-facing (for SEV-1/2):**

> MixPay is currently experiencing [brief description]. Our team is actively investigating. We will provide an update within 30 minutes.

Send via: status page (statuspage.mixpay.io, credentials in 1Password), and direct email to enterprise merchants if SEV-1.

Do not speculate on root cause in external communications.

**Internal (Slack #incidents):** update every 30 min during active incident.

### Resolve

1. Confirm resolution (smoke tests, Grafana showing normal)
2. Post in #incidents: `✅ SEV-[N] resolved — [summary of fix] — duration: Xh Ym`
3. Update status page

### Post-mortem

- SEV-1, SEV-2: mandatory, within 5 business days
- SEV-3: optional but encouraged
- Template: `mixpay-docs/incidents/TEMPLATE.md` (TODO: create this — Rauf)
- Publish to `mixpay-docs/incidents/INC-NNN-description.md`

---

## Security incidents

If incident involves suspected data breach, unauthorized access, or vulnerability exploitation:

1. Do NOT discuss in regular Slack channels — use #security-incidents (private)
2. Page Rauf immediately (24/7 for any suspected breach)
3. Do not attempt to fix without Rauf's coordination — preserving evidence matters
4. Elena must be looped in within 1 hour (regulatory notification requirements apply)

See: `mixpay-docs/policies/incident-response-policy.md` for GDPR notification timeline requirements.

---

## Known issues / recurring patterns

- Redis connection pool exhaustion under high load: increase `connectTimeout` in StackExchange.Redis config. Jan has a runbook in Notion (TODO: migrate here).
- Pricing service returns 503 when rate aggregation takes too long: payments API has 5s timeout, falls back to cached rate. This is by design.
- Binance connector rate limits at high volume: connector has backoff, but if many merchants hit at once, queue builds up. Consider scaling connector replicas.
