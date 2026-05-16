# Customer success playbook (draft)

**owner:** @mateo · **contributors:** @ingrid @klara  
**status:** living doc — not enforced in salesforce yet

---

## why this exists

After nordledger signed 2024, we realized **onboarding + expansion** matter as much as demo polish. This doc ties **merchant stories** to **squads** and **escalation paths**.

Client master list: clients.md

---

## onboarding phases

| phase | days | owner | exit criteria |
|-------|------|-------|---------------|
| kickoff | 0–3 | @mateo | api keys, compliance questionnaire started |
| first connection | 3–14 | @mateo + squad | ≥1 exchange or wallet connected in prod |
| first payment | 14–30 | @mateo | successful transfer or payment link paid |
| steady | 30+ | @ingrid support | csat baseline, qbr scheduled for T1 |

**T1 merchants:** slack connect channel with @ben + squad lead on invite.

---

## playbooks by segment

### exchange-heavy treasury (acme, bmc, helix)

**buyer:** head of treasury / ops  
**pain:** manual withdrawals, no audit trail  
**connectors:** @connectors  
**cs messaging:** "fewer logins, same balances"

| step | action | eng contact |
|------|--------|-------------|
| 1 | validate connection credentials | @georgi / @chen |
| 2 | test transfer small amount | on-call |
| 3 | enable conversion if needed | @priya |
| 4 | admin export for reconciliation | @jonas / @hugo |

**acme story:** fireblocks vault added 2025 after @oleg hire — reference architecture in notion (link broken).

---

### embedded / ISV (nordledger)

**buyer:** product + compliance  
**pain:** needs admin api + ledger webhooks without white-label rebuild  
**squads:** @payments-core + @compliance

| step | action | eng contact |
|------|--------|-------------|
| 1 | admin api keys + ip allowlist | @nadia |
| 2 | webhook endpoints | @mika |
| 3 | travel rule fields | @amira |
| 4 | monthly csv export format | @hugo |

---

### nonprofit / mission (openaid)

**buyer:** operations director  
**pain:** simple donation links, low technical staff  
**pricing:** discounted tier approved @lena 2022

keep support load low — @ingrid owns macro responses.

---

### legacy invoice merchants (stellar host)

**tag:** `#legacy-invoice`  
**pain:** jwt payment link urls, old copy  
**2026 goal:** migrate to payment links v2 (@marco campaign Q2)

do not upsell conversion until migrated — confusing UX.

---

## escalation matrix

| situation | first | then | exec |
|-----------|-------|------|------|
| transfer failed | #support → on-call | squad lead | @markus if >2h |
| compliance hold | @amira | @ben | @lena |
| data export wrong | @hugo | @priya | @tomás |
| angry T1 tweet | @klara | @lena | board if press |

---

## expansion signals

@mateo tracks in quarterly business reviews:

- volume up 20% q/q → discuss fee schedule (@tomás)
- new geography → compliance review (@amira)
- new provider request → @zara intake → connector roadmap
- finance asks for custom report → @hugo scoping

---

## churn post-mortems (template)

1. merchant name + tier  
2. primary owner (@ae)  
3. stated reason vs real reason  
4. product gap or execution gap  
5. jira epic link if applicable  

2024 luna retail churn: wanted fiat — pivot fiat killed anyway.

---

_feedback: #customer-success or @mateo_
