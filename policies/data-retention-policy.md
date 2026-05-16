# Data retention policy

| Data type | Retention | System |
|-----------|-----------|--------|
| Transfer records | 7 years | Azure SQL |
| Audit events | 7 years | Data exports (blob + index) |
| Payment link metadata | 2 years after expiry | Azure SQL |
| Application logs | 90 days | Datadog |
| Support tickets | 3 years | Zendesk |

Deletion requests processed per GDPR within 30 days where legally permissible.

**Note:** On-chain transaction hashes are immutable public ledger data; we cannot delete blockchain records.
