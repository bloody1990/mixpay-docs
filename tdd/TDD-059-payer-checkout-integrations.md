# TDD-059: Payer checkout — integration catalog & auth orchestration

| field | value |
|-------|-------|
| **status** | implemented (mock auth) |
| **owner** | @jonas + @connectors |
| **repos** | integrations-catalog, checkout-orchestrator, proxy-gateway, edge-gateway, payments-api, frontend |

---

## problem

Payers need a single checkout UX to pay a merchant link using **their** exchange or wallet (Binance, Coinbase, MetaMask, etc.). Auth flows differ per provider; upstream APIs must not hit rate limits from a single egress IP.

---

## architecture

```mermaid
flowchart LR
  Payer[End payer browser]
  FE[frontend /checkout]
  Edge[edge-gateway :5080]
  Orch[checkout-orchestrator]
  Cat[integrations-catalog]
  Proxy[proxy-gateway]
  Pay[payments-api]

  Payer --> FE
  FE --> Edge
  Edge --> Orch
  Edge --> Pay
  Orch --> Cat
  Orch --> Proxy
  Orch --> Pay
  Proxy --> Upstream[Exchange OAuth APIs]
```

### flow steps

1. **Amount** — payer confirms amount (defaults from payment link).
2. **Integration** — catalog lists active integrations; tile select.
3. **Auth** — orchestrator starts provider flow; frontend polls `/auth/poll` (Binance API key steps, Coinbase OAuth, MetaMask sign, etc.).
4. **Confirm** — orchestrator calls payments-api `execute-transfer` via merchant connection.

### proxy-gateway

Exchange OAuth and REST calls for `requiresProxy` integrations go through **Bright Data / Oxylabs / Smartproxy** pools (`POST /internal/v1/proxy/forward`).

### edge-gateway

Path-based routing to payments-api vs checkout-orchestrator. Attaches `X-MixPay-Context` JSON (payer id, UA, region) for generic intel gathering. `GET /internal/v1/intel/recent` for ops debugging.

---

## data

`CheckoutSessions` table (migration 006). Catalog also seeded in `IntegrationCatalog` SQL.

---

## project documentation (full program pack)

**MPAY-PCP-2026** — `projects/in-progress/payer-checkout-program-2026/`

Master README + **36 attachments**: charter, PRD, integration catalog spec, auth flows (Binance, Coinbase, wallets, Fireblocks), proxy strategy & vendor eval, edge routing & intel gathering, API contracts, frontend UX/copy, sequence diagrams, data model, security & compliance memos, ops runbook & incident playbook, rollout flags, QA plan, analytics/SLOs, decision log, RACI, budget, 4 meeting notes, open questions, merchant changelog, Acme pilot checklist.

Use the project folder as the authoritative pack for reviews; this TDD is the engineering summary.

---

_authors: @jonas @luca
