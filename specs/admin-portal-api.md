# Feature spec: Admin portal internal API

**Status:** Implemented  
**Last updated:** 2025-12-01

## Access

VPN + mTLS. No public DNS. Hostname: `admin-api.internal.mixpay.io`.

## Capabilities

- List / suspend merchants
- Search transfers by status
- Retry failed transfers (delegates to payments API)
- Trigger compliance exports

## UI

Internal Retool app **MixPay Ops** (not in mock repos) consumes this API.

## Audit

All suspend and retry actions logged to data-exports with `eventType` prefix `admin.`.
