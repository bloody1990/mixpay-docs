fee engine

platform default schedule in db (FeeSchedules / FeeRules). overrides per client.

types:
- platform — 80 bps default, min $0.25
- conversion — 35 bps when swap needed
- fx_spread — 15 bps
- network_pass_through — estimate gas, pass through

calculation modes in FeeRules: percent, flat, tiered json for enterprise.

`POST /v1/fees/estimate` for previews. quotes embed FeeBreakdownDto.

admin: GET /internal/v1/fee-schedules, POST fee-overrides (admin role).

merchants got confused during v1 → v2 migration dec 2025 because wiki still said flat 1% — see fee-engine-v1.md in archived folder for the old story.
