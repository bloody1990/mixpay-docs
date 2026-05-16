# ADR-009: REST-only inter-service communication

**Status:** Accepted  
**Date:** 2025-02-14

## Decision

All service-to-service calls use HTTPS + JSON REST. No gRPC, no message bus.

## Rationale

- Polyglot stack (C#, Go, Python)
- Easier onboarding and contract testing via OpenAPI in mixpay-common

## Exceptions

None approved. Any proposal must supersede this ADR.
