# ADR-001: Node.js monolith for v1 API

**Status:** Superseded by ADR-015  
**Date:** 2021-03-12  
**Author:** Markus  
**Deciders:** Markus, @stefan (left 2022)

---

## Context

We are three engineers building a consumer crypto wallet MVP. We need a backend API fast — testflight in 4 months was the stated goal. Node.js is what Markus and Stefan know best. MongoDB because we don't know the data model yet and schema flexibility sounded good at the time.

The plan was to build fast and refactor later. Classic.

---

## Decision

Build a single Node.js Express application with:
- MongoDB for storage (flexible schema, no migrations)
- JWT auth
- REST endpoints for wallet operations (balances, send, receive, QR generation)
- WalletConnect for dApp connections

Single repo, single deploy, single team.

---

## Consequences

**Positive:**
- Shipped testflight in 4 months as promised
- One codebase to understand, one deploy to manage
- Rapid iteration possible

**Negative:**
- MongoDB was the wrong call for relational merchant data after the B2B pivot (see ADR-005)
- Express routing patterns scaled poorly — by 2023 the router file was 1,200 lines
- No type safety. Countless bugs in production that TypeScript would have caught
- Async patterns were ad-hoc. Some routes used callbacks, some promises, some async/await. Nobody had time to clean it up
- Transaction support was impossible with MongoDB — double-settlement risk materialized in INC-041

---

## Notes (2023, Viktor)

Looking at this now: the decision was correct for the constraints in 2021. We needed to ship. The mistake was not writing the ADR saying "this is a 12-month scaffold, we will rewrite after series A." Markus verbally said this but nobody wrote it down, so by 2022 people were building features on top of it as if it was permanent.

ADR-015 (C# rewrite) took 18 months. Worth it, but painful.
