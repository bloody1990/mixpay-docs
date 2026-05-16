mixpay over the years

compiled by @elena from board decks, retros, and @jana's okr spreadsheet. **numbers are internal estimates.**

for people + teams at each stage see people-directory.md.

---

## 2021 — consumer experiment

**founders:** @lena (ceo), @markus (cto) — met at tallinn dev meetup, previously fintech consultants.

**product:** "pay friends in stablecoins" mobile app. testflight ~500 users. monolith in node. mobile sdk repo.

**team:** 6 FTE + contractors. @jana joined jun as first ops hire.

**funding:** pre-seed €1.2M sep.

**motivation:** stablecoins felt ready for everyday payments; revolut wasn't crypto-native enough.

**what went wrong:** onboarding 12% completion, seed phrase support hell, legal uncomfortable with retail custody story, retention flat after week 2.

**artifacts:** mixpay-mobile-sdk, consumer routes in mixpay-api-legacy, 2021 genesis retro.

---

## 2022 — B2B pivot

**mar 14 board:** kill consumer, sell to businesses invoicing in crypto. pivot doc.

**product:** invoice API, checkout widget, jwt payment links.

**gtm:** @klara hired apr. first merchants: stellar host, openaid.

**team:** 12 EOY. mobile contractors cut.

**funding:** seed €4.5M oct — runway saved.

**okrs:** 2022.md · plan: 2022-annual-plan.md

**lena quote:** "we're abandoning the idea that our user is someone's cousin at a barbecue."

**EOY:** 31 paying merchants, ~$310k/mo volume. called a win vs shutdown.

---

## 2023 — exchange-native treasury

**insight from merchants:** "we don't want another deposit address — funds are already on binance."

**product:** binance + coinbase connectors (inside monolith first). wallet connector designed.

**compliance:** @amira joins apr. SOC2 type I oct.

**team:** @dimitar eng manager sofia. @zara pm connectors. ~18 headcount.

**incident:** MPAY-INC-41 keys in logs — trust hit, fixed.

**key client:** acme signed feb (amsterdam).

**okrs:** 2023.md · 2023 exchange retro

**EOY:** ~118 merchants, ~$2.1M/mo. same-asset conversion requests logged but not built.

---

## 2024 — microservices + focus

**strategy:** csharp payments-api, extract connectors to go/python, **kill fiat ramp** (€200k burn saved).

**product:** payments-api beta, admin-api, wallet connector prod, widget wind-down.

**enterprise:** nordledger signed jun.

**team:** @nadia eng manager berlin. @ben enterprise ae. ~26 headcount.

**tech drama:** redis removed (adr-012) then brought back (adr-019). monolith still ~15% traffic EOY.

**okrs:** 2024.md · platform rebuild retro

**EOY:** ~214 merchants. migration slipped but direction clear.

---

## 2025 — finish migration, ship conversion

**headline:** monolith off **nov 12**. conversion quotes + fee engine v2.

**product:** internal ledger, notifications, compliance, pricing services.

**clients:** helix churned briefly on bad conversion UX — won back with v2.

**team:** @oleg hired for fireblocks (acme). @chen connectors. ~34 headcount.

**compliance:** SOC2 type II clean (1 minor finding).

**okrs:** 2025.md · monolith postmortem

**EOY:** ~340 merchants, ~$16M/mo dec volume.

---

## 2026 — breadth & enterprise depth

**theme:** 9 exchange connectors + custody paths. cross-chain draft. profitability path 2027.

**product:** connector stubs shipped Q1; hardening kraken/gemini. compliance service beta for T1.

**incident:** MPAY-INC-88 staging double charge — staging parity work.

**okrs:** 2026.md · 2026 plan

**current tension:** connector sprawl vs small squad. docs chronically behind code (ingrid's pet peeve).

---

## headcount arc

6 (2021) → 12 (2022) → 18 (2023) → 26 (2024) → 34 (2025) → 38 (2026 Q1)

## dead products (repos still in github)

mixpay-api-legacy, checkout-widget, mobile-sdk, fiat-ramp-experiment, hmac inter-service auth, rabbitmq proposal, graphql rfc, nft hackathon code.

## where to read more

| era | docs |
|-----|------|
| pivots | pivots/ |
| okrs | okrs/ |
| plans | plans/ |
| retros | ../retros/ |
| rfcs | ../rfc/ |
| clients | clients.md |

_numbers in about-mixpay.md updated more often than this file — check both._
