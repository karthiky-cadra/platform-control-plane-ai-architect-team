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

## 5. Agent construct: step contracts

```text
Step 1  Gateway     in: {request, oidc_token}          out: TenantContext{workspace_id, agent_id,
                                                              user_id, scopes, budget_id, exp}
Step 2  Router      in: {text, manifest}               out: {class: qa|tool|high_risk|ood,
                                                              confidence: 0..1}
Step 3a Retrieval   in: {query, TenantContext}         out: [{passage_id, doc_id, score, text}]
Step 3b Planner     in: {goal, tools[manifest]}        out: {tool_id, args(JSON, schema-valid)}
Step 4  PDP         in: {principal, action, resource,  out: allow | deny(reason) |
                         risk_tier(registry)}               require_approval(policy_id)
Step 5  Approval    in: {tool_id, args_hash, preview,  out: ApprovalToken{approval_id,
                         requester, rationale}              args_hash, approver_ids, exp} | deny
Step 6  Executor    in: {tool_id, args, scoped_creds,  out: {status, result | error}
                         ApprovalToken?}
Step 7  Synthesis   in: {passages | results}           out: {answer, citations[passage_id]} |
                                                            Abstain{searched, reason, owner}
```

The Tool Proxy recomputes `args_hash` at execution time and refuses to run if it differs
from the approved hash. This means an approved "delete job #881" cannot be swapped for
"delete job #882".

## 6. Request-class flows

### 6.1 High-risk action: "Delete customer export job #881"

```mermaid
sequenceDiagram
  actor U as User (workspace 42)
  participant G as Agent Gateway
  participant R as Router
  participant O as Orchestrator
  participant P as Policy Engine
  participant T as Tool Proxy
  participant A as Approval Service
  actor W as Workspace admin
  participant L as Audit Log
  U->>G: request + SSO token
  G->>R: Tenant Context(ws=42)
  R->>O: class=high_risk (0.93)
  O->>P: PEP-2 delete_export_job(job=881)
  P-->>O: require_approval (tier=irreversible, policy=two-person-delete)
  O->>A: frozen action + args_hash + dry-run preview
  A->>L: approval_requested
  O-->>U: "Pending approval #A-311"
  A->>W: approval inbox (preview: job 881, 3 files, created 2026-11-02)
  W-->>A: approve
  A->>L: approval_granted (approver, args_hash)
  A->>O: resume with ApprovalToken
  O->>T: execute(job=881, token)
  T->>T: verify token + recompute args_hash
  T->>L: tool_executed
  O-->>U: "Deleted export job #881 (approval #A-311)"
```

The deny and expiry branches are the same up to the inbox. The Approval Service then
records `approval_denied` or `approval_expired`, and the user is told why. No tool call is
made.

### 6.2 Grounded Q&A with the evidence gate

```mermaid
flowchart LR
  Q[question] --> RT[Retrieval: ws partition, top-k]
  RT --> EG{>= 2 passages above threshold?}
  EG -- no --> AB[Abstain: searched X, owner Y]
  EG -- yes --> SY[Synthesis with passage ids]
  SY --> CV{every citation in retrieved set?}
  CV -- no, first time --> SY
  CV -- no, second time --> AB
  CV -- yes --> ANS[Answer + citations]
```

### 6.3 Tool-using agent with bounded retries

```mermaid
flowchart LR
  PL[Planner proposes tool + args] --> PC{PEP-2}
  PC -- deny --> EX[Explain denial]
  PC -- allow --> RUN[Tool Proxy executes]
  RUN -- ok --> NX{goal met or 6 steps?}
  NX -- no --> PL
  NX -- yes --> OUT[Answer with what was done]
  RUN -- timeout/5xx, idempotent, under 3 tries --> RUN
  RUN -- non-idempotent failure or retries exhausted --> FAIL[Explicit failure: tool, error, state left]
```

### 6.4 Out-of-domain / insufficient evidence

If the Router returns `ood`, or the evidence gate fails, the result is a structured
`Abstain{searched, reason, owner}`. A model is never called to "try anyway".

## 7. Policy and approval matrix

| Tool risk tier (from registry) | Examples | PEP-2 decision | Approval | Retries | Audit detail |
|---|---|---|---|---|---|
| read | search KB, get job status | allow if the tool is in the manifest | none | up to 3 (idempotent) | call + args hash + result size |
| reversible write | pause sync, re-run job | allow if in the manifest and the user has the scope | none; undo link shown to the user | only if the tool declares idempotency keys | full args (PII redacted) + result |
| irreversible | delete export job, purge data, revoke access | **require_approval** | 1 workspace admin; **2 for delete/purge**; 4 h TTL | never | frozen action, preview, approver ids, token id, result |
| unregistered | anything not in the registry | **deny** | n/a | n/a | denial + proposed tool name |

## 8. Audit record (one event, every component)

```json
{
  "event_id": "evt_01J…",
  "trace_id": "tr_8f2…",
  "workspace_id": "ws_42",
  "agent_id": "billing-helper",
  "actor": {"user_id": "u_913", "via": "oidc"},
  "type": "tool_executed",
  "tool_id": "exports.delete_job@v3",
  "args_hash": "sha256:4b1…",
  "approval_id": "A-311",
  "policy": {"id": "two-person-delete", "version": "2026-11-28", "decision": "require_approval"},
  "prompt_ref": "s3://audit-ws42/prompts/tr_8f2.json.enc",
  "usage": {"prompt_tokens": 1820, "completion_tokens": 214, "cost_usd": 0.0061},
  "prev_hash": "sha256:9ac…",
  "hash": "sha256:e07…",
  "ts": "2026-12-01T09:14:03Z"
}
```

Prompt and response bodies are stored encrypted per workspace and referenced by
`prompt_ref`, so the chain itself holds no customer content and can be exported to
Compliance in full.
