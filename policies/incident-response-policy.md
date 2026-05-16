# Incident response policy

## Severity levels

| SEV | Definition | Example |
|-----|------------|---------|
| SEV1 | Funds at risk or wide outage | Erroneous double payout |
| SEV2 | Partial outage or data leak risk | Exchange connector down |
| SEV3 | Degraded performance | Slow exports |

## Roles

- **IC** — incident commander (on-call engineer)
- **Comms** — updates `#status` and status.mixpay.io
- **Legal** — engaged for SEV1 involving PII or funds

## Response SLA

| SEV | Acknowledge | Mitigate |
|-----|-------------|----------|
| SEV1 | 15 min | 4 hours |
| SEV2 | 30 min | 1 business day |
| SEV3 | 4 hours | best effort |

Post-incident reviews required for SEV1–2 within 5 business days.
