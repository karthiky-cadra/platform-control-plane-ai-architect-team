# ADR-001: All agent tool calls go through a central Tool Proxy

- Status: accepted (2026-11-30)
- Deciders: Meera Nair, Tomasz Kowalski, Aisha Bello

## Context

Meridian's tools are a mix of HTTP microservices and a few MCP servers, and there is no
shared registry. Compliance needs an immutable record of every tool call and approval.
Irreversible actions must never run silently. Agents must not reach another workspace's
data.

## Options

1. **Central Tool Proxy + registry (chosen).** Every call goes through the proxy. The proxy
   enforces PEP-2, swaps the Tenant Context for workspace-scoped credentials, verifies
   approval tokens against the args hash, and writes the audit event.
2. **Shared SDK, team-owned calls.** Each team embeds a library that checks policy and
   writes audit events before calling tools directly.
3. **Service-mesh policy only** (sidecar authZ on every tool). This works for network
   identity, but the mesh cannot see the meaning of a request: the risk tier, the args
   hash, or the approval.

## Decision

Option 1. It is the only option in which skipping a check is *impossible* rather than
merely *discouraged*. Under option 2, one stale or forked SDK version is enough for an
unapproved delete to go unaudited.

## Consequences

- We gain one enforcement point for approvals, tenancy and audit, and a complete tool
  inventory with an owner and a risk tier for each tool.
- We give up an extra hop of 20–40 ms at p95 per tool call. Tools must be registered (with
  a schema and a risk-tier review) before agents can use them. The proxy is now on the
  critical path, so it runs in multiple zones with per-tool circuit breakers.
- Mitigation for team autonomy: read-tier tools get self-service registration. Write
  tiers target a 2-day review.
- Revisit if proxy latency exceeds 60 ms at p95, or if registry review becomes the main
  cause of slow agent launches.
