# microservices / conversion — late 2024 onward

architecture review sept 12 2024 after MPAY-INC-88 (staging double-charged during migration rehearsal — see incidents folder).

drivers:
- deploy blast radius on monolith
- merchants need payer token ≠ settlement token
- enterprise fee schedules

outcomes:
- rest between services (no graphql, no rabbit — see rfc-025 and event bus proposal)
- payments in csharp
- connectors in go, exports in python
- conversion quotes + fee engine v2 in 2025-26

still open: cross-chain (elena's draft), kraken connector ("h2 2026" on roadmap since 2023).

monolith off nov 2025.
