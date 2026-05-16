# Runbook: Deploy mixpay-payments-api to Production

**Owner:** Jan (DevOps)  
**Last updated:** March 2026  
**Applies to:** mixpay-payments-api, `main` branch → prod

For automated deploys, this is run via `.github/workflows/deploy-prod.yml`. This runbook is for manual deploys and for understanding what the pipeline does.

---

## Pre-deploy checklist

- [ ] PR is merged and CI is green (check Actions tab)
- [ ] No open SEV-1 or SEV-2 incidents (check #incidents)
- [ ] Review EF Core migrations: `git diff origin/main -- migrations/` — any new `.cs` migration files?
- [ ] If migrations exist: coordinate with Viktor, do not deploy during business hours EU without a migration plan
- [ ] Check Nordledger / PayrollChain / Helix are not in active payment flows (check Grafana "active checkout sessions" dashboard)
- [ ] Announce in #deploys: `@here deploying payments-api <sha> to prod, estimated 8min, migration: yes/no`

---

## Step 1: Run EF Core migration (if any)

**Must run BEFORE deploying new container image.**

```bash
# SSH into migration runner (or use Azure Cloud Shell)
# Connection string is in Key Vault: kv-mixpay-prod / conn-mixpaydb

cd /deploy/migrations
dotnet ef database update \
  --project src/MixPay.Payments.Api \
  --connection "$MIXPAY_DB_CONN"
```

Verify migration applied:
```sql
SELECT TOP 5 MigrationId, ProductVersion 
FROM [dbo].[__EFMigrationsHistory] 
ORDER BY MigrationId DESC;
```

If migration fails: **do not proceed with deployment**. Page Viktor.

---

## Step 2: Build and push Docker image

This is handled by CI, but if doing manually:

```bash
docker build -t mixpay.azurecr.io/payments-api:$GIT_SHA \
  -f mixpay-payments-api/Dockerfile \
  mixpay-payments-api/

docker push mixpay.azurecr.io/payments-api:$GIT_SHA
```

---

## Step 3: Update Azure Container App

```bash
az containerapp update \
  --name mixpay-payments-api \
  --resource-group mixpay-prod \
  --image mixpay.azurecr.io/payments-api:$GIT_SHA \
  --subscription $AZURE_SUBSCRIPTION_ID
```

Monitor rollout:
```bash
az containerapp revision list \
  --name mixpay-payments-api \
  --resource-group mixpay-prod \
  --query "[].{name:name, active:properties.active, replicas:properties.replicas}" \
  -o table
```

---

## Step 4: Smoke tests

Run after new revision is active (2–3 min):

```bash
# Health
curl https://api.mixpay.io/health

# Auth (use test API key from Key Vault: kv-mixpay-prod/smoke-test-api-key)
TOKEN=$(curl -s -X POST https://api.mixpay.io/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"apiKey":"'$SMOKE_TEST_API_KEY'"}' | jq -r '.token')

# List tokens (should return 20+ tokens)
curl -H "Authorization: Bearer $TOKEN" https://api.mixpay.io/v1/tokens | jq length
```

If any smoke test fails: rollback immediately (Step 5).

---

## Step 5: Rollback

```bash
# List recent revisions
az containerapp revision list \
  --name mixpay-payments-api \
  --resource-group mixpay-prod

# Activate previous revision
az containerapp revision activate \
  --name mixpay-payments-api \
  --resource-group mixpay-prod \
  --revision <previous-revision-name>
```

If migration was run and rollback is needed: **call Viktor immediately**. Schema rollback is manual and painful. There's no automated down migration.

---

## Post-deploy

- [ ] Check Grafana: error rate, p99 latency, active sessions (5-min window)
- [ ] Check Datadog APM for any new exception types
- [ ] Post in #deploys: `payments-api deployed successfully, sha: <sha>`
- [ ] If this included a migration, notify #platform channel

---

## Notes

- Deploy takes ~8 minutes from push to healthy replicas
- Zero-downtime: Container Apps does rolling replacement (old replicas serve until new are healthy)
- Redis connection: after first deploy of new revision, Redis connections warm up — minor latency spike for ~30s is normal
- The `DevDataSeeder` only runs in Development environment — not a prod concern
