# Approach: Meridian Agent Control Plane

## Problem Summary

Meridian's product teams each wire their own prompts, tools and model calls into internal
agents. That has produced four failures:

- guardrails are duplicated, team by team;
- audit trails are inconsistent;
- token spend is unbounded;
- nothing stops an agent from taking an irreversible action on its own.

We are designing the **Agent Control Plane**: one shared layer that every internal agent
calls through. It owns identity and tenancy, policy, tool access, approvals, model access,
spend and audit. Teams keep ownership of what their agents do.

This is an approach-only submission. The deliverables are this document, the architecture
artefact (`ARTEFACT.md`), and the diagrams in both formats (see Design Artefacts). There is
no production code, by design.

## Team and ownership

| Member | Owned | Where |
|---|---|---|
| **Meera Nair** | Problem framing, success criteria and scope (A); the design trade-off and ADR-001 (E); editing the whole document for consistency | Sections A and E, `docs/adr/001-central-tool-proxy.md` |
| **Tomasz Kowalski** | Architecture (B): component catalogue, tenancy model, spend observability, audit design; both diagram formats | Section B, `ARTEFACT.md` sections 1–4, `docs/control-plane.svg`, `docs/control-plane.png` |
| **Aisha Bello** | Agent construct (C): router, retrieval and tool steps, policy checks, approval gate, failure and abstain paths; risks (D); policy and approval matrix | Sections C and D, `ARTEFACT.md` sections 5–7 |

All three of us walked through the four request classes end to end, against the diagram,
before signing off.

## Section A: Problem framing

**Who the control plane serves:**

- **Product teams** building internal agents. They want to ship quickly without rebuilding
  guardrails each time.
- **Workspace admins** at Meridian's customers. They approve high-risk actions in their own
  workspace.
- **Compliance.** They need an immutable trail of prompts, tool calls and approvals.
- **Finance.** They need per-workspace spend held under the monthly cap, with overage seen
  before the invoice.
- **The platform on-call engineer**, who has to explain any single agent decision
  afterwards.

**The four request classes behave differently, and the design treats them differently:**

| Class | Example | What must happen | What must never happen |
|---|---|---|---|
| Grounded Q&A | "What is our SLA for export jobs?" | Retrieve from *this* workspace's knowledge base and answer with citations | Cite a passage that was not retrieved, or one from another workspace |
| Tool-using agent | "Re-run last night's failed sync for workspace 42" | Multi-step tool selection with bounded retries and an explicit failure message | Retry a non-idempotent call, or loop without limit |
| High-risk action | "Delete customer export job #881" | Freeze the action, route it to an approver, execute only with a matching approval | Execute silently, or execute something different from what was approved |
| Out-of-domain / insufficient evidence | "What will our churn be next year?" | Abstain explicitly, saying what was searched and who owns the answer | Make up an answer |

**Success criteria (measurable, checked monthly):**

1. **Zero** cross-tenant reads or tool calls. This is enforced by construction (Section B)
   and probed weekly with canary workspaces holding marker documents.
2. **100%** of irreversible tool executions carry an approval record bound to the exact
   argument hash.
3. **100%** of prompts, tool calls, policy decisions and approvals are in the audit log
   within 60 s, and the hash chain verifies daily.
4. Spend: a breach is forecast **at least 7 days ahead** for at least 90% of the workspaces
   that go on to breach, and no workspace exceeds its cap by more than 2%.
5. Grounded Q&A: at least 95% of answers on the evaluation set carry valid citations, and
   at least 90% of out-of-domain probes are abstained.
6. Adoption: a team onboards a new agent in **2 days or less**, and the control plane adds
   **at most 300 ms at p95** on top of model time.

**Hard out of scope (v1):**

- Training or fine-tuning models.
- Agents that act across workspaces. These are prohibited in v1, not deferred.
- Customer-facing (external) agents.
- Autonomous execution of irreversible actions under any configuration.
- Replacing SSO.
- Rewriting the existing tool microservices or MCP servers. They are registered, not rebuilt.
- Any UI beyond the operator surfaces named in Section B.
