mixpay architecture (as of early 2026, parts stale)

microservices, rest/json between them. async mostly just export job generation.

**checkout flow**
merchant creates link in frontend → payments api → customer opens checkout url → transfer routed to exchange or wallet service → sql row + audit post to data-exports

**data**
- azuresql for transactional stuff
- blob for export csvs
- redis for caches (connections, rates) — contradicts older adr-012 wording, see adr-019

**envs:** dev (breakable), staging (anon data), prod eu-west

contracts in mixpay-common openapi/

markus updated this jan 2026 but redis paragraph might still be wrong — ping platform if confused
