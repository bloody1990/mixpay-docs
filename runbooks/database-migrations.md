# Runbook: Database Migrations

**Owner:** Viktor Hristov, Jan Kovář  
**Last updated:** January 2026  
**Applies to:** mixpay-payments-api (EF Core), mixpay-compliance-service (Alembic), mixpay-ledger-service (EF Core)

---

## Overview

We have two migration systems:

| Service | Tool | Database |
|---------|------|----------|
| payments-api | EF Core Migrations | Azure SQL `mixpay-prod` |
| admin-api | EF Core (same DbContext, same DB) | Azure SQL `mixpay-prod` |
| ledger-service | EF Core Migrations | Azure SQL `mixpay-ledger-prod` |
| compliance-service | Alembic | Azure SQL `mixpay-compliance` |

The `mixpay-database/migrations/` directory contains raw SQL files that document historical schema changes — these are **reference only** and do not run automatically. The EF Core and Alembic migration files are the source of truth for schema state.

---

## Running EF Core migrations (payments-api / ledger-service)

### Standard deploy flow

Migrations run as part of the production deploy workflow (`deploy-prod.yml`). The deploy job has a `run_migration` input — when set to `true`, it runs:

```bash
dotnet ef database update \
  --project src/MixPay.Payments.Api \
  --connection "${{ secrets.AZURE_SQL_CONNECTION_STRING }}"
```

This is the preferred path. Do not run migrations manually unless the deploy pipeline is broken.

### Manual migration (break-glass)

If you need to run a migration outside the pipeline:

1. **Get a bastion connection** to the Azure VNet. Migrations must run from within the VNet — the Azure SQL server has no public endpoint.

```bash
# Via Azure Bastion
az network bastion tunnel \
  --name mixpay-prod-bastion \
  --resource-group mixpay-prod-rg \
  --target-resource-id <vm-resource-id> \
  --resource-port 22 \
  --port 2222
```

2. **Set the connection string:**

```bash
export CONNECTIONSTRINGS__DEFAULT=$(az keyvault secret show \
  --vault-name mixpay-prod-kv \
  --name payments-api-sql-connection \
  --query value -o tsv)
```

3. **List pending migrations:**

```bash
dotnet ef migrations list \
  --project src/MixPay.Payments.Api \
  --connection "$CONNECTIONSTRINGS__DEFAULT"
```

4. **Run migrations:**

```bash
dotnet ef database update \
  --project src/MixPay.Payments.Api \
  --connection "$CONNECTIONSTRINGS__DEFAULT"
```

5. **Verify:** Check the `__EFMigrationsHistory` table in the database.

---

## Running Alembic migrations (compliance-service)

### Standard flow

Alembic runs at container startup — the compliance-service entrypoint runs `alembic upgrade head` before starting the API. This is intentional (Python services are stateless and the migration is fast).

### Manual migration

```bash
# Get connection string from Key Vault
export DATABASE_URL=$(az keyvault secret show \
  --vault-name mixpay-prod-kv \
  --name compliance-service-sql-connection \
  --query value -o tsv)

# Check current revision
alembic current

# List history
alembic history

# Apply
alembic upgrade head

# Rollback one revision
alembic downgrade -1
```

> **Warning:** Alembic downgrade is rarely safe in production. Check the migration carefully — many migrations are not reversible (e.g., column drops, data migrations). When in doubt, do not downgrade; instead create a new migration that reverses the change.

---

## Creating a new migration

### EF Core (C#)

1. Add or modify entities in the appropriate `DbContext`
2. Generate the migration file:

```bash
dotnet ef migrations add <MigrationName> \
  --project src/MixPay.Payments.Api \
  --output-dir Data/Migrations
```

3. Review the generated migration file carefully — especially `Down()` — before committing
4. Test locally with the dev database first
5. PR must include both the migration file and any entity changes

**Naming convention:** `PascalCase`, descriptive. Examples: `AddTransferFeeColumns`, `CreateFeeEngineV2Tables`, `AddComplianceCaseRef`.

### Alembic (Python)

```bash
# Auto-generate from model changes
alembic revision --autogenerate -m "add_risk_score_index"

# Or blank revision for data migrations
alembic revision -m "backfill_client_risk_tier"
```

Review the generated file in `alembic/versions/`. Autogenerate is not always correct — verify column types match exactly.

---

## Large table migrations

For tables with >1M rows (transfers, ledger_entries, screening_results), standard `ALTER TABLE` blocks. Use the following approach:

### Adding a nullable column — safe

```sql
ALTER TABLE transfers ADD new_column NVARCHAR(100) NULL;
```

This is safe on Azure SQL without table lock (online DDL).

### Adding a NOT NULL column — always use a default

```sql
ALTER TABLE transfers ADD new_column NVARCHAR(100) NOT NULL DEFAULT '';
```

Or add as nullable, backfill, then add the constraint:

```sql
ALTER TABLE transfers ADD new_column NVARCHAR(100) NULL;
-- backfill in batches
UPDATE transfers SET new_column = 'default_value' WHERE new_column IS NULL;
ALTER TABLE transfers ALTER COLUMN new_column NVARCHAR(100) NOT NULL;
```

### Adding an index — always use ONLINE

```sql
CREATE INDEX IX_transfers_client_settled
  ON transfers (client_id, settled_at DESC)
  WITH (ONLINE = ON);
```

Omitting `ONLINE = ON` on a large table will take a full table lock and cause downtime.

### Backfilling in batches

For data migrations, never run a single large `UPDATE`. Use batches:

```sql
DECLARE @batch_size INT = 5000;
DECLARE @rows_affected INT = 1;

WHILE @rows_affected > 0
BEGIN
    UPDATE TOP (@batch_size) transfers
    SET some_column = computed_value
    WHERE some_column IS NULL;

    SET @rows_affected = @@ROWCOUNT;
    WAITFOR DELAY '00:00:01'; -- 1s pause between batches
END
```

---

## Rollback procedure

### EF Core rollback

EF Core migrations can be rolled back to a specific migration:

```bash
dotnet ef database update <PreviousMigrationName> \
  --project src/MixPay.Payments.Api \
  --connection "$CONNECTIONSTRINGS__DEFAULT"
```

This runs the `Down()` method of all migrations after the target. **Only do this if the Down() method is safe.** Check it before proceeding.

For migrations that are not safely reversible (e.g., dropped columns, renamed tables), the rollback is: deploy the previous application version and create a forward migration to restore the desired state.

### Application rollback without schema rollback

If a migration is additive (new columns, new tables), you can roll back the application to a previous image without rolling back the schema. The old code will just ignore the new columns.

This is the preferred approach when a migration is backward-compatible.

---

## Known problem migrations

| Migration | Issue |
|-----------|-------|
| `015_fee_engine_v2.sql` | `enterprise_billing_agreements` table was not included — caused INC-067. See technical-debt-register.md TD-006 |
| `007_rename_invoices_to_transfers` | `invoices_deprecated_20231001` table still exists, was never dropped. TD-005 |
| EF Core `AddRiskScoreIndex` (compliance-service) | Alembic autogenerate included a column that was already in migration 001 — idempotent but noisy |

---

## Staging environment

Always run migrations in staging first:

```bash
export CONNECTIONSTRINGS__DEFAULT=$(az keyvault secret show \
  --vault-name mixpay-staging-kv \
  --name payments-api-sql-connection \
  --query value -o tsv)

dotnet ef database update \
  --project src/MixPay.Payments.Api \
  --connection "$CONNECTIONSTRINGS__DEFAULT"
```

Staging uses a clone of the production schema (refreshed weekly via automated backup restore on Sundays). If a migration causes issues in staging, it will almost certainly cause issues in production.

---

## Contacts

- Schema questions: Viktor (payments-api), Jan (infra/Azure SQL config)
- EF Core migration generation: Viktor or Sara
- Alembic: Linh
- Break-glass access to Azure SQL: Jan (KeyVault + Bastion access)
- Production migration approval: Markus (final sign-off for any migration outside the deploy pipeline)
