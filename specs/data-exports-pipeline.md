# Feature spec: Data exports pipeline

**Status:** Implemented  
**Last updated:** 2026-03-05

## Purpose

Centralized audit and compliance exports. All services POST fire-and-forget audit events.

## Endpoints

| Endpoint | Caller | Purpose |
|----------|--------|---------|
| `POST /v1/exports/audit` | All services | Append-only audit |
| `POST /v1/exports/compliance` | admin-api | CSV for regulators |
| `GET /v1/exports/merchant/{id}` | admin-api | Merchant data dump |

## Storage

- Hot audit buffer: in-process list (mock) / Azure Table Storage (prod plan)
- CSV artifacts: `exports-{env}` blob container

## ADR

Audit data intentionally **not** in Azure SQL (ADR-007) to simplify retention partitioning.

## SLA

Compliance export jobs complete within 15 minutes for ≤100k events.
