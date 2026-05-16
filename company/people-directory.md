# People directory

internal only. synced from bamboohr export apr 2026 — **not** for customer-facing bios.

format: `Name` · role · team tag · @slack · joined · notes

---

## leadership

| name | title | team | slack | joined |
|------|-------|------|-------|--------|
| Lena Kask | CEO & co-founder | @leadership | @lena | 2021-03 |
| Markus Võsu | CTO & co-founder | @leadership @platform | @markus | 2021-03 |
| Elena Petrova | CPO | @product | @elena | 2021-08 |
| Tomás Ruiz | CFO | @finance | @tomas | 2022-11 |
| Amira Hassan | Head of Compliance | @compliance | @amira | 2023-04 |
| Jana Moritz | Chief of Staff / Ops | @ops | @jana | 2021-06 |

**board observer (seed):** Viktor Lind — not in slack, email only.

---

## engineering — payments core (berlin)

owns `mixpay-payments-api`, `mixpay-admin-api`, `mixpay-ledger-service`. squad lead: **@nadia**.

| name | role | slack | joined | tags |
|------|------|-------|--------|------|
| Nadia Okonkwo | Eng manager, Payments | @nadia | 2022-09 | csharp, berlin, on-call |
| Priya Sharma | Staff engineer | @priya | 2023-01 | fees, conversion, adr author |
| Felix Brandt | Senior backend | @felix | 2023-06 | ef core, redis drama |
| Jonas Berg | Backend engineer | @jonas | 2024-02 | payment links v2 |
| Mika Tanaka | Backend engineer | @mika | 2024-08 | internal apis |
| Leila Ahmadi | Junior backend | @leila | 2025-03 | onboarding buddy: @jonas |

contractor (ended dec 2025): ~~@dave-monolith~~ — still in github, remove access ticket open.

---

## engineering — connectors (sofia)

owns exchange + custody + wallet connector repos. squad lead: **@dimitar**.

| name | role | slack | joined | tags |
|------|------|-------|--------|------|
| Dimitar Iliev | Eng manager, Connectors | @dimitar | 2022-05 | go, sofia |
| Georgi Stoyanov | Senior Go engineer | @georgi | 2022-11 | binance, coinbase |
| Ivana Horvat | Senior Python engineer | @ivana | 2023-03 | wallet-connector, custody |
| Chen Wei | Backend engineer | @chen | 2024-01 | kraken, okx |
| Sara Lindqvist | Backend engineer | @sara | 2024-11 | gemini, bitstamp |
| Oleg Petrov | Backend engineer | @oleg | 2025-06 | fireblocks, copper |
| Yuki Sato | Backend engineer (part-time) | @yuki | 2025-09 | gateio, kucoin |

**note:** chen and sara also tagged @connectors-oncall. oleg was hired after acme fireblocks upsell — see clients.

---

## engineering — platform & sre (tallinn)

owns terraform, observability, shared infra, `mixpay-pricing-service`. squad lead: **@kristjan**.

| name | role | slack | joined | tags |
|------|------|-------|--------|------|
| Kristjan Tamm | Eng manager, Platform | @kristjan | 2021-11 | tallinn, sre |
| Anu Lepik | Senior SRE | @anu | 2022-03 | azure, container apps |
| Rasmus Põld | Platform engineer | @rasmus | 2023-07 | terraform |
| Liis Koppel | SRE | @liis | 2024-05 | on-call rotation |
| Hugo Martins | Data platform (shared) | @hugo | 2023-09 | exports, sql reports |

---

## product

| name | role | slack | joined | owns |
|------|------|-------|--------|------|
| Elena Petrova | CPO | @elena | 2021-08 | strategy |
| Marco Bellini | PM, Merchant experience | @marco | 2022-07 | checkout, payment links |
| Zara Okello | PM, Connectors & treasury | @zara | 2023-05 | exchange onboarding |
| Nina Volkov | PM, Admin & ops tools | @nina | 2024-04 | admin portal |

marco still has old consumer roadmap bookmarked. please don't.

---

## design & marketing

| name | role | slack | joined | tags |
|------|------|-------|--------|------|
| Yasmin Cole | Head of Design | @yasmin | 2023-08 | figma, design system, checkout |
| Luca Ferretti | Marketing lead | @luca | 2024-01 | website, content, events |
| Anika Roth | Design contractor | @anika | 2025-02 | admin ui, part-time |

design files: figma `MixPay-Product-2026`. brand guidelines v3 in drive (luca owns).

---

## compliance & risk

| name | role | slack | joined |
|------|------|-------|--------|
| Amira Hassan | Head of Compliance | @amira | 2023-04 |
| Petra Novak | Compliance analyst | @petra | 2023-10 |
| Raj Mehta | Risk / fraud | @raj | 2024-06 |

amira reports dotted line to tomás for audit committee stuff.

---

## sales & customer success

| name | role | slack | joined | patch |
|------|------|-------|--------|-------|
| Klara Jensen | Head of Sales | @klara | 2022-04 | nordics, dach |
| Ben Okafor | Account executive | @ben | 2023-02 | enterprise |
| Sophie Laurent | Account executive | @sophie | 2024-03 | eu mid-market |
| Mateo García | Customer success | @mateo | 2023-08 | onboarding |
| Ingrid Falk | Support lead | @ingrid | 2022-01 | tickets, docs debt |

**open headcount:** 1 AE (berlin), approved in 2026 plan not filled yet.

---

## finance & people

| name | role | slack | joined |
|------|------|-------|--------|
| Tomás Ruiz | CFO | @tomas | 2022-11 |
| Eva Brătescu | Finance ops | @eva | 2023-03 |
| Helene Dupont | People ops | @helene | 2022-06 |

---

## alumni (still referenced in docs)

| name | left | reason |
|------|------|--------|
| Andrei Popescu | 2022-08 | consumer mobile lead, role eliminated |
| Jess Kim | 2024-09 | fiat ramp PM, project killed |
| Samir Haddad | 2025-01 | monolith maintainer, voluntary |

---

## how to tag people in wiki / jira

- eng incidents: cc @kristjan + relevant squad lead
- merchant escalations: @mateo → @ben if >$50k/mo
- compliance questions: @amira before promising custody language in contracts
- okr updates: squad leads post in #okr-monthly, elena rolls up

_last updated by @helene, missing contractor cleanup_
