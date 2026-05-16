redis again

nov 2025 — platform

after adr-012 removed redis, connections endpoint got slow and quotes hammered sql. brought redis back for read-through cache only, short ttls.

adr-012 text still says "no redis" in system-overview.md — docs ticket DOCS-441 open forever probably.

not for source of truth. audit still not in sql per adr-007.
