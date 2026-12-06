# Artefact: Meridian Agent Control Plane Architecture

This is the design deliverable referenced from `APPROACH.md`. It is written for the
engineers who will build the control plane and for compliance, who will audit it. The
diagram is in [docs/control-plane.svg](docs/control-plane.svg), with a raster copy at
[docs/control-plane.png](docs/control-plane.png).

## 1. Component catalogue

| Component | Responsibility | Inputs → outputs | Owner | Failure behaviour |
|---|---|---|---|---|
| Agent Gateway | OIDC authN, agent lookup, Tenant Context, PEP-1 | request + SSO token → signed Tenant Context, or 401/403 | Platform | Fail closed: no context, no request |
| Agent Registry | Agent manifests: allowed classes, tools, model tier, step/token ceilings, budget, prompt versions | agent_id → manifest | Platform (teams submit by PR) | Cached read; stale for 60 s at most |
| Router | Request class + confidence | text + manifest → `{class, confidence}` | Platform | Low confidence → clarify once, then abstain |
| Orchestrator / Executor | Plan-act loop, ceilings, resume after approval | class + context → plan steps, final draft | Platform | Ceiling hit → stop with an explicit message |
| Policy Engine (PDP) | Policy as code (Cedar or OPA), versioned | (principal, action, resource, context) → allow / deny / require_approval | Platform + Security | PDP unavailable → deny writes, allow reads from cache |
| Retrieval Service | Per-workspace search, evidence gate | query + Tenant Context → passages with ids and scores | Platform | Index down → abstain, never answer unretrieved |
| Tool Registry + Tool Proxy | Schemas, risk tiers, credentials, retries, circuit breakers | tool call + context (+ approval token) → result | Platform; tools owned by teams | Non-idempotent tools never retried |
| Approval Service | Frozen actions, routing, TTL, signed approval tokens | approval request → approved / denied / expired | Platform | Expiry = deny; no approval, no execution |
| Model Gateway | OpenAI-compatible proxy, model allow-list, metering, fallback | chat request + context → completion + usage | Platform | Provider down → fallback model within the same tier |
| Spend Ledger | Budgets, reservations, burn-rate forecast, alerts | usage events → balances, alerts, degrade/stop signals | Platform + Finance | Ledger down → reserve against the cached balance; reconcile later |
| Audit Log | Append-only, hash-chained events per workspace, WORM storage | events from every component → immutable records | Platform; read by Compliance | Write failure on a high-risk path blocks execution |

## 2. Context diagram (text)

```
 user / product-team agent
          |  SSO token
          v
 +-----------------+   manifests  +----------------+
 |  Agent Gateway  |<------------>| Agent Registry |
 |  PEP-1, Tenant  |              +----------------+
 |  Context        |
 +--------+--------+
          v
 +-----------------+  check   +--------------------+
 |     Router      |--------->| Policy Engine (PDP)|<----------+
 +--------+--------+          +--------------------+           |
          v                                                    | PEP-2 / PEP-3
 +-----------------+  retrieve +-------------------+           |
 |  Orchestrator / |---------->| Retrieval Service |           |
 |    Executor     |---------------------------------------------+
 |                 |  complete +---------------+  meter +--------------+
 |                 |---------->| Model Gateway |------->| Spend Ledger |
 +--------+--------+           +-------+-------+        +--------------+
          | tool call                  v
          v                        LLM providers
 +-----------------+  irreversible +----------------+  decide  +----------+
 | Tool Registry + |-------------->| APPROVAL GATE  |<-------->| Approver |
 |   Tool Proxy    |<--------------| Approval Svc   |          +----------+
 +--------+--------+  signed token +-------+--------+
          v                                v
 HTTP services / MCP servers   +--------------------------------+
                               | Audit Log (append-only, WORM)  |
                               +--------------------------------+
```

## 3. Tenancy model

- **Single source of tenant truth.** The Gateway derives `workspace_id` from the OIDC token
  claims and the agent's registration. The result is a JWS-signed **Tenant Context** with a
  5-minute expiry. Each service verifies the signature and rejects any request whose body
  carries a different `workspace_id`.
- **Data plane partitioning:**
  - Retrieval: one index partition per workspace, with the filter applied on the server side.
  - Conversation memory and caches: keyed by `(workspace_id, agent_id)`.
  - Audit: one hash chain per workspace.
- **Tool credentials.** The Tool Proxy performs token exchange (RFC 8693) for a token
  scoped to the workspace and that tool's scopes, valid for 5 minutes. Tools that cannot
  accept scoped tokens are not registrable at the irreversible tier.
- **Verification.** Each week, canary workspaces holding marker documents run cross-tenant
  probe prompts. Any marker that appears in another workspace's output pages on-call.

## 4. Spend observability and control

| Signal | Source | Action |
|---|---|---|
| Per-request reservation | Model Gateway, before the call: prompt tokens + `max_tokens` × price | Deny the call if the reservation would exceed the remaining budget |
| Settled usage | Model Gateway, after the call | Update the ledger; the per-agent, per-workspace dashboard refreshes within 5 minutes |
| Projected month-end at 80% or more | Ledger forecast (trailing 7-day burn) | Alert Finance and the owning team; this catches overage well before the invoice |
| Actual spend at 95% | Ledger | Move non-critical agents down a model tier (manifest `fallback_tier`) |
| Actual spend at 100% | Ledger | Hard-stop non-critical agents; critical agents need a Finance override, which is audited |
| Runaway loop | Orchestrator | The same tool and arguments twice, or more than 6 steps, stops the run |
