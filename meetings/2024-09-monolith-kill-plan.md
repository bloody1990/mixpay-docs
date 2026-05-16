# Meeting: Monolith Kill Plan — Final Sprint

**Date:** September 18, 2024  
**Location:** Berlin office (Pretzfelder Str.) + Sofia remote + Tallinn remote  
**Attendees:** Markus, Viktor, Dimitar, Priya, Jan, Elena (observer)  
**Facilitator:** Markus  
**Note-taker:** Viktor

---

## Context

We are at 96% feature parity between the Node.js monolith and the C# payments-api + admin-api. The remaining 4% has been "remaining" for 6 weeks. This meeting is to commit to a kill date and a concrete plan for the last mile.

Markus has set a hard deadline: the monolith is dead before December 31, 2024. This has been the plan since Q1 2023. We are not slipping again.

---

## What's left (pre-meeting inventory, Viktor)

| Component | Status | Owner | Notes |
|-----------|--------|-------|-------|
| Legacy invoice export endpoint | 90% | Viktor | C# version exists but not all edge cases tested |
| Webhook retry handler (legacy) | 60% | Viktor | This one is subtle — see below |
| Monolith admin routes | 95% | Dimitar | 3 rarely-used admin routes not ported |
| Merchant session persistence | Done | Viktor | Confirmed in staging |
| Notifications pipeline | Done | Linh | Ported to Python notifications-service |
| Static assets (old checkout widget) | Done | Sara | Moved to CDN |

**The webhook retry handler is the scary one.** The old monolith had a cron job that ran every 5 minutes and retried failed webhook deliveries. The C# `payments-api` has a new retry worker (RFC-015 implementation) that is production-stable. BUT: there are ~840 failed webhooks in the old monolith's retry queue from before the C# worker came online. These need to either be replayed or explicitly abandoned.

If we kill the monolith without resolving this, those 840 webhooks are gone. Some merchants may be waiting on them (though given they're >6 months old, probably not).

---

## Decision 1: Legacy webhook queue

**Options discussed:**

A) Replay all 840 through the new C# worker — risk of confusing merchants with very old events  
B) Export the queue, review for any high-value merchants, abandon the rest  
C) Just kill them and document that webhooks older than 6 months are dropped  

**Decision:** Option B. Viktor and Jan will export the queue by end of week, flag any that are for current active merchants (check against client list), replay those, abandon the rest. ETA: 1 week.

Markus: "If a merchant hasn't noticed a missing webhook in 6 months, they're not depending on it."  
Elena: "Document this decision. If a client asks, we should be able to explain what happened."

---

## Decision 2: The 3 missing admin routes

Dimitar walked through them:

1. `/admin/merchants/:id/reset-api-key` — used by CS to reset a merchant's API key. Used ~2x/month.
2. `/admin/reports/fee-summary/:year/:month` — old fee summary report. Replaced by the new reporting dashboard. Nobody has used the old route since May.
3. `/admin/merchants/bulk-export` — exports all merchant data as ZIP. Used by Elena for compliance reporting. She uses it quarterly.

**Decision:**
- Route 1: Dimitar will port to admin-api by October 10. Straightforward.
- Route 2: Not porting. Anyone still using it will be redirected to the new dashboard. Marco to send a note to the 3 CS people who used it.
- Route 3: Elena uses this quarterly. Next use is January. Jan will build a replacement in admin-api before December.

---

## Decision 3: Kill date

**Proposed options:**
- November 1: Aggressive but achievable if nothing breaks
- November 15: More comfortable
- December 1: Too much buffer — leaves it open to slip to December 31

**Decision: November 15, 2024.**

Kill plan:
1. October 15: All remaining C# work complete and deployed to staging
2. October 22–31: Parallel running — both monolith and C# handling traffic. Compare outputs.
3. November 1: Monolith put in read-only (no new deploys, no config changes)
4. November 8: If no issues from parallel running, redirect 100% of traffic to C# (last merchants still hitting monolith endpoints — there are a few API key auth calls going to the old `/v1` path)
5. November 15: Decommission. Azure Container App stopped. Repo archived.

Jan owns the parallel running monitoring. Viktor owns the November 8 traffic cutover.

Markus: "November 15 is the date. Not 'by November 15.' November 15."

---

## Parallel running plan (Jan + Viktor)

During October 22–31, we will run shadow traffic: every payment link request and transfer request hits both services, but only the C# service response is returned to the client. The monolith response is logged and compared.

If there are more than 5% divergences, we stop and investigate before proceeding.

Jan will set up the traffic mirroring via Azure API Management. Takes 2 days to configure.

Viktor will write a comparison script that diffs the two responses and posts a daily summary to #engineering.

---

## Risk: What if something breaks during cutover?

**Rollback plan:** 
- If the November 8 cutover reveals issues, we can roll back within 4 hours — traffic is redirected, not rebuilt.
- The monolith will remain stopped but not deleted until December 1. If we need to bring it back, Jan can restart the Container App.
- After December 1, deletion is permanent.

Dimitar: "What if a client has a hardcoded URL to the old `/v1/` path?" Viktor: "That route is already proxied through API Management. We control the routing. We can keep the old URL alive pointing to new C# code."

---

## Celebration plan

Markus: "When the monolith is dead, we're doing dinner in Berlin. Not a standup. Dinner. The Sofia team gets €100 dinner vouchers."

Viktor: "Can we have a `RIP Node.js` Slack message?"  
Markus: "Yes. Make it count."

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| Export legacy webhook queue, review active merchant overlap | Viktor + Jan | Sept 25 |
| Port `/admin/merchants/:id/reset-api-key` to admin-api | Dimitar | Oct 10 |
| Port `/admin/merchants/bulk-export` to admin-api | Jan | Dec 1 |
| Set up Azure API Management traffic mirroring | Jan | Oct 20 |
| Write parallel-run comparison script | Viktor | Oct 22 |
| Legacy invoice export edge case testing | Viktor | Oct 15 |
| Send note to CS re: deprecated fee summary route | Marco | Sept 25 |

---

## Post-meeting note (Viktor, November 12)

We actually killed it November 12. The parallel running revealed one more edge case — a `PUT /v1/invoices/:id/archive` endpoint we'd forgotten about entirely — which took 2 extra days to port. Markus announced the kill at 14:32 CET. The Slack message happened. Dinner in Berlin was November 22 (Meridian team joined remotely from Amsterdam via video).

See `blog/internal/monolith-is-dead.md` for Markus's write-up.
