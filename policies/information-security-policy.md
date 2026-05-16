Information security policy

effective sept 2025 — elena / security

older copies: policies/archived/ (2022 still mentions shared 1password for exchange keys… don't do that)

**access** — okta + mfa for prod. no standing admin.

**secrets** — key vault, no git. exchange keys envelope encrypted. wallet signing stays client-side.

**classification** — public / internal / confidential / restricted. token catalog images are internal unless on public marketing site.

**vulns** — critical internet-facing patch within 72h.

**incidents** — security@mixpay.io + #incidents within an hour.

questions → elena or #security
