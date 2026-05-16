# API Spec: Ledger Service

**Version:** v1  
**Owner:** Viktor Hristov, Dimitar Georgiev  
**Last updated:** March 2026  
**Status:** Stable  
**Base URL:** `http://ledger-service.internal:5600`  
**Auth:** `X-Service-Key` header (see ADR-023)

---

## Overview

The ledger service is a double-entry bookkeeping system for MixPay settlements. It records all financial movements: settlements, fees, reversals, and adjustments.

**Callers:**

- `payments-api` — posts settlement and fee entries on every completed transfer
- `admin-api` — reads balances and entries for merchant statements and reconciliation
- `data-exports` — reads entries for compliance exports and client statements

**Important caveat:** As of March 2026, the double-entry validation is incomplete. Viktor's TODO comment in `LedgerService.cs`:

> "double-entry validation is currently incomplete — we only post the credit side on settlements. The debit to the fee account is tracked separately by PostFeeEntryAsync but there's no consistency check that both sides exist."

This means the ledger is accurate for reporting but does not enforce double-entry integrity at the DB level. Tracked as TD-011.

---

## Authentication

All requests must include:

```
X-Service-Key: <service-key>
```

Stored in Azure Key Vault under `ledger-service-key`.

---

## Entries

### `POST /v1/entries/settlement`

Post a settlement entry for a completed transfer.

**Request body:**

```json
{
  "client_id": "M-047",
  "transfer_id": "txn_8871abc",
  "amount": 1250.00,
  "currency": "EUR",
  "external_ref": "binance_withdrawal_id_XYZ"
}
```

**Behavior:**
- Posts a `Credit` entry of type `Settlement` to the client's ledger account
- Creates or updates a `LedgerAccount` record for the client/currency pair
- All within a DB transaction — atomic

**Response `201 Created`:**

```json
{
  "id": "le_a1b2c3...",
  "client_id": "M-047",
  "transfer_id": "txn_8871abc",
  "amount": 1250.00,
  "currency": "EUR",
  "direction": "credit",
  "entry_type": "settlement",
  "external_ref": "binance_withdrawal_id_XYZ",
  "original_entry_id": null,
  "created_at": "2026-03-14T11:00:00Z"
}
```

**Idempotency:** Currently NOT idempotent by `transfer_id`. If called twice with the same `transfer_id`, it will create two entries. Callers must not retry without deduplication. Tracked as TD-012.

---

### `POST /v1/entries/fee`

Post a fee entry (deducted from the settlement).

**Request body:**

```json
{
  "client_id": "M-047",
  "transfer_id": "txn_8871abc",
  "amount": 12.50,
  "currency": "EUR"
}
```

**Behavior:**
- Posts a `Debit` entry of type `Fee` to the client's account
- Reduces the running balance

**Response `201 Created`:** Same shape as settlement entry, with `entry_type: "fee"` and `direction: "debit"`.

---

### `POST /v1/entries/reverse/{entry_id}`

Reverse an existing entry. Used when a transfer is cancelled post-settlement or a manual adjustment is required by compliance.

**Path parameter:** `entry_id` — the ledger entry to reverse.

**Request body:**

```json
{
  "reason": "string (required)"
}
```

**Behavior:**
- Looks up the original entry
- Creates a new entry with the opposite direction and `entry_type: "reversal"`
- Sets `original_entry_id` to point at the reversed entry
- Both entries exist in the DB (audit trail preserved)

**Response `201 Created`:**

```json
{
  "id": "le_rev_99x...",
  "entry_type": "reversal",
  "direction": "debit",
  "amount": 1250.00,
  "original_entry_id": "le_a1b2c3...",
  ...
}
```

**Response `404`:** If original entry not found.

**Response `409 Conflict`:** If the entry has already been reversed.

---

## Accounts

### `GET /v1/accounts/{client_id}/balance`

Get the current balance for a client across all currencies.

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `currency` | string | Optional — filter to single currency |

**Response `200 OK`:**

```json
{
  "client_id": "M-047",
  "balances": [
    {
      "currency": "EUR",
      "balance": 47250.00,
      "last_updated": "2026-03-14T11:00:00Z",
      "entry_count": 892
    },
    {
      "currency": "USDC",
      "balance": 8200.00,
      "last_updated": "2026-03-12T08:33:00Z",
      "entry_count": 201
    }
  ]
}
```

**Note:** `balance` is a running total maintained in the `LedgerAccount` table, updated atomically with each entry post. It is not recomputed from entries on read (that would be too slow). If the running balance diverges from the entry sum, it indicates a bug — the reconciliation report catches this.

---

### `GET /v1/accounts/{client_id}/entries`

List ledger entries for a client.

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `currency` | string | Optional filter |
| `entry_type` | string | `settlement`, `fee`, `reversal`, `adjustment` |
| `from` | ISO 8601 | Start of date range |
| `to` | ISO 8601 | End of date range |
| `limit` | int | Default 100, max 1000 |
| `offset` | int | Pagination |

**Response `200 OK`:**

```json
{
  "client_id": "M-047",
  "items": [{ ... }],
  "total": 892
}
```

---

## Reports

### `GET /v1/reports/daily`

Get a daily reconciliation report. Uses raw Dapper SQL (not EF Core) for performance.

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `date` | `YYYY-MM-DD` | Required — the report date |
| `currency` | string | Optional |

**Response `200 OK`:**

```json
{
  "date": "2026-03-14",
  "currency": "EUR",
  "total_settled": 284750.00,
  "total_fees": 2847.50,
  "total_reversals": 1250.00,
  "net_movement": 280652.50,
  "entry_count": 182,
  "client_breakdown": [
    { "client_id": "M-047", "settled": 47250.00, "fees": 472.50, "reversals": 0 },
    ...
  ]
}
```

---

### `GET /v1/reports/unreconciled`

Return entries where the running balance on `LedgerAccount` does not match the sum of all entries for that client/currency.

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `currency` | string | Optional |
| `limit` | int | Default 50 |

**Response `200 OK`:**

```json
{
  "items": [
    {
      "client_id": "M-011",
      "currency": "EUR",
      "balance_on_account": 14200.00,
      "sum_of_entries": 14187.50,
      "delta": 12.50,
      "oldest_unreconciled_entry": "2026-01-08T..."
    }
  ]
}
```

This endpoint is called by the nightly reconciliation job (runs at 02:00 UTC via Azure Container Jobs). Alerts are sent to `#ops-alerts` Slack if `items` is non-empty.

---

## Health

### `GET /health`

```json
{ "status": "ok", "db": "ok" }
```

---

## Error format

```json
{
  "error": "snake_case_code",
  "detail": "Human-readable message"
}
```

Common codes: `entry_not_found`, `entry_already_reversed`, `invalid_currency`, `client_not_found`.

---

## Known issues

| Issue | Severity | Tracked |
|-------|----------|---------|
| No idempotency on POST /entries — duplicate entries possible | High | TD-012 |
| Double-entry credit/debit not enforced at DB level | Medium | TD-011 |
| `LedgerAuditLog` table planned but never implemented | Low | TD-013 |
| Reconciliation report uses OFFSET pagination — slow past 1M rows | Low | — |
