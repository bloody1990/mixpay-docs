# ADR-007: Audit events outside Azure SQL

**Status:** Accepted  
**Date:** 2025-05-20

## Context

Audit volume growing; compliance wants cheap long-term retention.

## Decision

Route all audit events to `mixpay-data-exports` instead of SQL `AuditEvents` table (table never created).

## Consequences

- Cross-query transfers + audit requires export service or data warehouse ETL
- Simpler SQL schema and backup costs
