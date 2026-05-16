# API Spec: Compliance Case Service

**Version:** v1  
**Owner:** Elena Vasquez, Linh Nguyen  
**Last updated:** February 2026  
**Status:** Stable  
**Base URL:** `http://compliance-service.internal:5700`  
**Auth:** `X-Service-Key` header (see ADR-023)

---

## Overview

The compliance-service exposes a REST API for managing KYB/AML compliance cases and running transaction screening checks. It is consumed by:

- `payments-api` — to trigger transaction screening on transfer events
- `admin-api` — to allow compliance team (Elena, future Compliance Analyst) to review and resolve cases
- `checkout-orchestrator` — to check merchant risk level at session creation (planned Q3 2026)

The service stores data in Azure SQL (same subscription as payments-api, separate database `mixpay-compliance`).

---

## Authentication

All requests must include:

```
X-Service-Key: <service-key>
```

Service keys are stored in Azure Key Vault under `compliance-service-key`. Rotating keys requires updating Key Vault + redeploying callers. See ADR-023 for rationale.

---

## Compliance Cases

### `POST /v1/cases`

Create a new compliance case.

**Request body:**

```json
{
  "client_id": "string (required)",
  "case_type": "kyb | aml | sanctions | travel_rule",
  "trigger_ref": "string (optional — transfer_id, session_id, etc.)",
  "notes": "string (optional)",
  "risk_level": "low | medium | high | critical"
}
```

**Response `201 Created`:**

```json
{
  "id": "3f8a1d22-...",
  "client_id": "M-047",
  "case_type": "aml",
  "status": "open",
  "risk_level": "high",
  "risk_score": null,
  "trigger_ref": "txn_8871abc",
  "notes": "High-value transfer above €10k threshold",
  "reviewer_id": null,
  "external_ref": null,
  "created_at": "2026-02-11T09:14:00Z",
  "resolved_at": null
}
```

**Validation errors `400`:**

- `case_type` must be one of the allowed enum values
- `client_id` is required
- `risk_level` is required

---

### `GET /v1/cases`

List compliance cases with optional filtering.

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `client_id` | string | Filter by client |
| `status` | string | `open`, `under_review`, `resolved`, `escalated` |
| `case_type` | string | Filter by case type |
| `risk_level` | string | Filter by risk level |
| `limit` | int | Default 50, max 200 |
| `offset` | int | For pagination |

**Response `200 OK`:**

```json
{
  "items": [{ ... }],
  "total": 142,
  "limit": 50,
  "offset": 0
}
```

---

### `GET /v1/cases/{case_id}`

Fetch a single case by ID.

**Response `200 OK`:** Full case object (same shape as POST response).

**Response `404`:**

```json
{ "error": "case_not_found", "case_id": "..." }
```

---

### `PATCH /v1/cases/{case_id}`

Update a case's status, reviewer, or notes. Partial updates are supported — only provided fields are changed.

**Request body (all optional):**

```json
{
  "status": "under_review | resolved | escalated",
  "reviewer_id": "string",
  "notes": "string",
  "risk_score": 0.0,
  "external_ref": "string (e.g. ComplyAdvantage case ID)"
}
```

**Response `200 OK`:** Updated case object.

**Transition rules (enforced server-side):**

| From | Allowed transitions |
|------|---------------------|
| `open` | `under_review`, `resolved` |
| `under_review` | `resolved`, `escalated` |
| `escalated` | `resolved` |
| `resolved` | — (terminal) |

Invalid transitions return `422 Unprocessable Entity`.

---

### `POST /v1/cases/{case_id}/escalate`

Shorthand to escalate a case to Elena (compliance lead). Sets status → `escalated`, sends internal Slack alert. Equivalent to `PATCH` with `status: escalated` but also triggers a notification.

**Response `200 OK`:** Updated case object.

> **Note:** Slack notification is a side effect — it will fire even if the subsequent DB write partially fails. This is a known issue (TD-014 in technical-debt-register.md). Elena is aware; we alert on the Datadog dashboard if the notification count doesn't match escalation counts over a 1h window.

---

## Transaction Screening

### `POST /v1/checks/transaction`

Run a transaction screening check against configured rule set.

**Request body:**

```json
{
  "transfer_id": "string (required)",
  "client_id": "string (required)",
  "amount": 12500.00,
  "currency": "EUR",
  "direction": "inbound | outbound",
  "counterparty_address": "0xabc... (optional)",
  "counterparty_country": "RU (optional ISO 3166-1)"
}
```

**Response `200 OK`:**

```json
{
  "transfer_id": "txn_8871abc",
  "risk_level": "high",
  "flags": [
    { "rule": "high_value", "detail": "Amount 12500 EUR exceeds threshold 10000 EUR" },
    { "rule": "sanctioned_country", "detail": "Counterparty country RU on sanctions list" }
  ],
  "screening_result_id": "sr_99a2...",
  "case_id": "3f8a1d22-... (if auto-case was created)"
}
```

**Rules currently implemented** (see `transaction_screening.py`):

| Rule | Threshold | Notes |
|------|-----------|-------|
| `high_value` | > €10,000 | Auto-creates AML case |
| `sanctioned_country` | Hardcoded list | TODO: replace with OFAC live feed — Rauf |
| `velocity` | > 5 transfers/hour | Per client |
| `risky_address` | Pattern stub | Not production-grade — Rauf |

> **Warning:** The current rule implementation is explicitly flagged as not production-grade AML by Rauf. ComplyAdvantage integration is planned Q2 2026 to replace the rule stubs.

---

## Internal Worker: Transfer Events

The compliance service also runs a background worker (`case_events_worker.py`) that subscribes to the `transfer.completed` Azure Service Bus topic. It auto-screens any transfer above the high-value threshold without a manual API call from payments-api.

This is not an API endpoint — it's internal — but it produces the same `TransactionScreeningResult` records as `POST /v1/checks/transaction`.

---

## Health

### `GET /health`

```json
{ "status": "ok", "db": "ok", "service_bus": "ok" }
```

Returns `503` if database connectivity fails.

---

## Error format

All errors follow:

```json
{
  "error": "snake_case_code",
  "detail": "Human-readable description",
  "field": "field_name (for validation errors only)"
}
```

---

## Known limitations / open items

- No pagination cursor support — offset-based only. Becomes slow past ~50k rows. (TD-016)
- Slack notification side effect on escalate is not idempotent (TD-014)
- Transaction screening rules are placeholder — ComplyAdvantage integration pending (Elena, Q2 2026)
- No audit trail on case status changes — who changed what is not logged. Raised in pentest-report-2024.
