# Architecture Decision Records

Index of all ADRs. For context on how we got here, see `mixpay-docs/retros/`.

| ADR | Title | Status | Date | Author |
|-----|-------|--------|------|--------|
| ADR-001 | Node.js monolith for v1 API | Superseded (ADR-015) | 2021-03 | Markus |
| ADR-002 | MongoDB as primary datastore | Superseded (ADR-005) | 2021-03 | Markus |
| ADR-003 | React Native for consumer wallet | Abandoned (pivot) | 2021-04 | Markus |
| ADR-004 | WalletConnect v1 integration | Deprecated | 2021-06 | Markus |
| ADR-005 | Migrate to Azure SQL (MSSQL) | Accepted | 2022-06 | Dimitar |
| ADR-006 | Azure Container Apps for deployment | Accepted | 2022-07 | Dimitar |
| ADR-007 | HMAC-SHA256 for inter-service auth | Superseded (ADR-023) | 2022-09 | Markus |
| ADR-008 | Azure Service Bus for async messaging | Accepted | 2022-11 | Viktor |
| ADR-009 | OpenAPI contracts in mixpay-common | Accepted | 2023-01 | Ingrid |
| ADR-010 | Async event-driven data exports | Accepted | 2023-03 | Viktor |
| ADR-011 | Go for exchange connectors | Accepted | 2023-04 | Priya |
| ADR-012 | Remove Redis, use in-process caching | Superseded (ADR-019) | 2024-01 | Markus |
| ADR-013 | Structured logging (OpenTelemetry) | Accepted | 2023-06 | Jan |
| ADR-014 | Cursor-based pagination for list APIs | Accepted | 2023-08 | Viktor |
| ADR-015 | Rewrite payments API in C# .NET 8 | Accepted | 2023-11 | Viktor, Dimitar |
| ADR-016 | Admin API in C# (same stack as payments) | Accepted | 2024-01 | Viktor |
| ADR-017 | Shared Go exchange connector SDK | Accepted | 2023-04 | Priya |
| ADR-018 | Redis for rate/token caching only | Superseded (ADR-019) | 2024-05 | Dimitar |
| ADR-019 | Re-add Redis (reverting ADR-012) | Accepted | 2024-08 | Dimitar |
| ADR-020 | Multi-RPC fan-out for on-chain resolution | Accepted | 2024-09 | Dimitar |
| ADR-021 | Python for custody connectors | Accepted | 2023-02 | Priya |
| ADR-022 | Separate ledger service from payments API | Accepted | 2025-01 | Viktor |
| ADR-023 | Service key auth (replaces HMAC) | Accepted | 2025-02 | Rauf |
| ADR-024 | Compliance service as standalone Python service | Accepted | 2025-03 | Elena |
| ADR-025 | Pricing service in Go | Accepted | 2025-04 | Dimitar |

Note: ADR-002 and ADR-004 not written up — predated our ADR process. ADR-018 was a brief intermediate state during the Redis removal saga, superseded immediately by ADR-019 after INC-054.
