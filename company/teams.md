# Teams & squads

how we're organized in 2026. berlin reorg in jan shuffled reporting lines but **squads stayed the same** per @markus all-hands.

slack channels in backticks. on-call: pagerduty group names.

---

## @payments-core

**mission:** merchant-facing APIs, admin tools, ledger correctness, fees & conversion orchestration.

**repos:** mixpay-payments-api, mixpay-admin-api, mixpay-ledger-service, mixpay-frontend (shared ownership with product design)

**lead:** @nadia · **em:** @markus · **hub:** Berlin

**slack:** `#payments-core`, `#payments-oncall`, `#fees-and-conversion`

**2026 focus:** cross-chain quotes (draft), enterprise fee schedules, reduce p99 on quote endpoint.

**key partners:** @connectors for transfer execution, @platform for deploys, @compliance for travel rule fields.

---

## @connectors

**mission:** move money from exchanges, custody vaults, and wallets reliably; absorb provider API weirdness so payments-core doesn't have to.

**repos:** mixpay-exchange-*, mixpay-custody-*, mixpay-wallet-connector, mixpay-wallet-safe

**lead:** @dimitar · **em:** @markus · **hub:** Sofia (+ remote)

**slack:** `#connectors`, `#connectors-oncall`, `#provider-outages`

**2026 focus:** kraken/okx/gemini production hardening (stubs exist), fireblocks enterprise template, shared go module (perpetual todo).

**motivation (internal):** merchants don't want another binance tab open. we are the tab.

---

## @platform

**mission:** azure estate, ci/cd, observability, pricing feeds, internal developer experience.

**repos:** mixpay-terraform, mixpay-pricing-service, mixpay-database (migrations reviewed here), mixpay-common docker-compose

**lead:** @kristjan · **em:** @markus · **hub:** Tallinn

**slack:** `#platform`, `#incidents`, `#terraform`, `#dev-env`

**2026 focus:** container apps cost review, secret rotation automation, fix staging parity (again).

---

## @data-exports (virtual squad)

not a separate headcount bucket — **@hugo** + part-time from payments (@priya) and platform.

**repos:** mixpay-data-exports

**slack:** `#data-exports`, `#finance-reports`

owns audit export pipeline finance uses monthly. argument with @amira about whether audit lives in sql or s3 — see adr-007, still unresolved in practice.

---

## @product

**lead:** @elena

**slack:** `#product`, `#roadmap`, `#customer-voice`

PMs embedded with squads: @marco → payments, @zara → connectors, @nina → admin.

---

## @compliance

**lead:** @amira

**repos:** mixpay-compliance-service

**slack:** `#compliance`, `#aml-review`

blocks releases when provider due diligence folder incomplete. keeps list of which custody connectors are "sales only".

---

## @sales-cs

**lead:** @klara · cs: @mateo · support: @ingrid

**slack:** `#sales`, `#customer-success`, `#support`

feeds client profiles. every enterprise logo on website should map to a row in that doc (marketing doesn't always comply).

---

## @ops

**lead:** @jana

finance ops, vendor contracts, office, board prep, okr tracking spreadsheet nobody likes.

**slack:** `#ops`, `#okr-monthly`

---

## cross-team rituals

| ritual | when | owner |
|--------|------|-------|
| squad standup | daily async in slack | squad leads |
| incident review | weekly tue | @kristjan |
| connector provider review | monthly | @zara + @dimitar |
| okr check-in | monthly last friday | @jana |
| architecture office hours | thu 16:00 cet | @markus |

---

## hiring plan 2026 (approved feb board)

| squad | roles | status |
|-------|-------|--------|
| payments | +1 senior backend | open |
| connectors | +1 python custody | interviewing |
| platform | +0 | frozen |
| sales | +1 AE | open |
| compliance | +1 analyst | q3 |

— copied from notion, @tomás owns budget column
