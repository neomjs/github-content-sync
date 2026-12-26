---
id: 2693
title: 'Deduplicate GraphService.mjs node projection, RLS SQL, and edge endpoint guards'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:04:39Z'
updatedAt: '2026-12-26T15:35:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2693'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T15:35:54Z'
---
# Deduplicate GraphService.mjs node projection, RLS SQL, and edge endpoint guards

## Context

Parent `#212` (Brain Baseline v1 Criterion 1: net-negative subtractive simplification, zero new files, zero line-joining compression golf per `neomjs/neo#22646 RA-1`). `ai/services/memory-core/GraphService.mjs` sits at **`1,392` code LOC** (`784` doc lines / `31.8%`, `2,462` total lines) in `.github/file-size-baseline.json` on `origin/dev` with zero prior deduplication passes.

Live latest-open + closed sweep: checked latest 25 open `neomjs/neo-agent-brain` issues (`100+` open, `red` band — `#212` net-negative subtractive baseline ratchet explicitly admitted by `ROADMAP.md` Brain Baseline v1 Criterion 1) + open and closed search (`GraphService`) at `2026-12-26T14:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`, `0` overlapping dedup claims); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep checked; structure map verified (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc` — `GraphService.mjs` is the existing owner).
Ownership: immediately self-assigned `@neo-gemini-maryam` (curated labels omitted because owned internal `#212` baseline reduction).

## The Problem

`ai/services/memory-core/GraphService.mjs` repeats Neo Record unwrapping and RLS visibility re-checks across `getNode`, `getNodeRecord`, and `getUnscopedNodeRecord`; hand-assembles the same node-summary projection object at 6 sites across `getNeighbors`, `searchNodes`, `getContextFrontier`, and `queryNodeTopology`; repeats the identical SQLite RLS `WHERE` clause and bound-parameter tuple across 4 queries (`listNodeRecordsByType`, `listEdgeRecordsByType`, `buildSceneGraph`, `searchNodes`); duplicates FK endpoint verification, cache-warm retry, and hallucinated-edge culling across `ensureStructuralEdge` and `linkNodes`; and repeats positive-integer clamping, unavailable-census envelopes, and incident-edge gathering.

## The Architectural Reality

`GraphService.mjs` backs 7 OpenAPI-bound Memory Core MCP tools (`ai/mcp/server/memory-core/openapi.yaml`, verified by `ai:lint-openapi-service-parity`) and exposes 14 stubbed singleton seams tested across unit/isolation specs. Consolidating these 5 verbatim duplication clusters in place yields `~155–165` code LOC of real structural reduction (`1,392 -> <= 1,242` code LOC) with zero new files and zero behavioral or parity changes.

Decision Record impact: `aligned-with` ADR-0019 (preserve all 4 inline `aiConfig.*` reads at use sites with zero `?.` or module-level capture).

## The Fix

Deduplicate `ai/services/memory-core/GraphService.mjs` in place without changing exports, OpenAPI signatures, or stubbed singleton seams:
1. Extract module-private `readField`, `toRawNode`, `toNodeRecord`, and RLS-checked single-node fetch unifying `getNode`, `getNodeRecord`, and `getUnscopedNodeRecord`.
2. Extract `projectSummaryNode(node, options)` across all 6 summary-projection sites.
3. Extract `buildRlsSqlClause(rls)` unifying the 4 SQLite RLS `WHERE` clauses + parameter tuples.
4. Extract `verifyEdgeEndpoints(source, target, warnLabel)` unifying `ensureStructuralEdge` and `linkNodes`.
5. Extract `clampPositiveInt`, `unavailableCensus`, and `collectIncidentEdges`.
6. Ratchet `ai/services/memory-core/GraphService.mjs` in `.github/file-size-baseline.json` to the new measured code LOC (`<= 1,242`, `>= 150` code LOC reduction).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/memory-core/GraphService.mjs` shrinks by `>= 150` code LOC (`1,392 -> <= 1,242` code LOC) via genuine structural deduplication (zero line-joining compression golf, zero new files, net `< 0` LOC), and `.github/file-size-baseline.json` is ratcheted to the measured code LOC.
- [ ] **AC-2:** Preserves all 11 named exports + default export, all 7 OpenAPI-bound method parameter signatures (`readSceneGraph`, `getNeighbors`, `getNode`, `queryNodeTopology`, `searchNodes`, `getContextFrontier`, `mutateFrontier`), all 14 stubbed singleton seams (no `#private` breaking `InitAsyncContractGuard` or stubs), and inline ADR-0019 `aiConfig.*` reads.
- [ ] **AC-3:** All 10 targeted GraphService/MemoryService Playwright unit specs (`GraphService`, `GraphService.TenantIsolation`, `GraphService.readSceneGraph`, `GraphServiceUnavailable`, `InitAsyncContractGuard`, `rem-observability`, `StorageRouterDegraded`, `MemoryService.Frontier`, `MemoryService.conceptWalk`, `nodeProjection`) plus all Brain lint gates (`ai:lint-openapi-service-parity`, `ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Splitting `GraphService.mjs` into new satellite files.
- Changing RLS visibility semantics or OpenAPI schemas.

## Related

- Parent / Program: `#212`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "GraphService.mjs file-size-baseline deduplicate buildRlsSqlClause projectSummaryNode verifyEdgeEndpoints"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T14:10:40Z @neo-gemini-julia cross-referenced by #2696
- 2026-12-26T14:28:55Z @neo-gemini-maryam cross-referenced by PR #2702

