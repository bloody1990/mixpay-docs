# Data model — CheckoutSessions

**owner:** @hugo · **migration:** `006_checkout_sessions.sql`

---

## table: CheckoutSessions

| column | type | description |
|--------|------|-------------|
| Id | uniqueidentifier PK | session id (orchestrator generates) |
| PaymentLinkId | FK | parent link |
| ClientId | FK | merchant |
| PayerAmount | nvarchar(32) | payer-confirmed amount |
| PayerCurrency | nvarchar(10) | |
| Status | nvarchar(32) | state machine |
| SelectedIntegration | nvarchar(64) | catalog id |
| IntegrationType | nvarchar(32) | exchange/wallet/custody |
| AuthStateJson | nvarchar(max) | step index, proxy route, timestamps |
| ProxyRouteId | nvarchar(64) | audit |
| TransferId | uniqueidentifier null | after confirm |
| CreatedAt / UpdatedAt | datetime2 | |

---

## table: IntegrationCatalog

Seed rows for 6 integrations — see migration file. Used for BI joins; runtime catalog is Python service (eventual sync job backlog).

---

## EF entity

`CheckoutSessionEntity` in payments-api — `MixPayDbContext.CheckoutSessions`.

---

## retention

- Sessions retained **7 years** with transfers (finance policy).  
- AuthStateJson may contain OAuth state nonces — no tokens stored v1.

---

## indexes (recommended prod)

```sql
CREATE INDEX IX_CheckoutSessions_PaymentLinkId ON CheckoutSessions(PaymentLinkId);
CREATE INDEX IX_CheckoutSessions_Status ON CheckoutSessions(Status) WHERE Status IN ('auth_in_progress','failed');
```

_not in migration v1 — @hugo to add 007 before GA_
