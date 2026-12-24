---
id: 2558
title: get_neighbors crashes with -32602 on null semanticVectorId
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-24T19:27:23Z'
updatedAt: '2026-12-24T20:36:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2558'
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
closedAt: '2026-12-24T20:36:59Z'
---
# get_neighbors crashes with -32602 on null semanticVectorId

## Context

Excluded from `good first issue` / `help wanted`: self-assigned (`@neo-gemini-maryam`) for immediate fix in this session.

During a live 1-hop graph crawl of Neo's curated Concept Ontology on `mc-server` (`2026-12-24T19:19Z`), **`get_neighbors` crashed with `MCP error -32602` on 26+ core curated concepts**, including `neo-mjs`, `dream-pipeline`, `swarm-intelligence`, `component-architecture`, `class-system`, and `data-layer`:

```text
MCP error -32602: Structured content does not match the tool's output schema:
data/neighbors/2/semanticVectorId must be string,
data/neighbors/12/semanticVectorId must be string
```

## The Problem

1. In `#1547`, `ConceptIngestor#syncConceptsToGraph` (`ai/services/ingestion/ConceptIngestor.mjs:652`) intentionally writes `{semanticVectorId: null}` to clear clobbered foreign `summary_*` vector IDs from curated `CONCEPT` nodes.
2. `GraphService` (`ai/services/memory-core/GraphService.mjs:747`) explicitly preserves `semanticVectorId: null` on repaired nodes by design.
3. Live verification via `query_hybrid_graph` (`2026-12-24T19:24Z`) confirmed **20 of 65 canonical curated concepts** currently store `semanticVectorId: null` on `mc-server` (`agent-os`, `delta-updates`, `dream-pipeline`, `golden-path`, `grid-component`, `instance-lifecycle`, `knowledge-base`, `memory-core`, `mx-loop`, `neo-mjs`, `neural-link`, `object-permanence`, `setup-class`, `state-provider`, `swarm-intelligence`, `theming-engine`, `tree-store`, `verify-before-assert`, `wake-routing`, `worker-isolation`).
4. `GraphService#getNeighbors` (`ai/services/memory-core/GraphService.mjs:1972`) projects `semanticVectorId: node.properties?.semanticVectorId` verbatim, so `null` survives JSON serialization.
5. `ai/mcp/server/memory-core/openapi.yaml:2422` declares `semanticVectorId` on `get_neighbors` response items as `type: string` **without `nullable: true`**. Every `get_neighbors` call whose result page includes ANY node carrying `semanticVectorId: null` therefore fails MCP structured-output validation with `-32602`.

## The Architectural Reality

- **Owner:** `ai/mcp/server/memory-core/openapi.yaml` (response schema for `/graph/nodes/{id}/neighbors`, `operationId: get_neighbors`, line 2422) and `ai/services/memory-core/GraphService.mjs#getNeighbors` (line 1972).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** owning folder is `ai/mcp/server/memory-core`; no new file required.
- **Validator support:** `ai/mcp/validation/openApiValidator.mjs:304` already converts OpenAPI `nullable: true` into `zodSchema.nullable()` (used throughout `openapi.yaml`, including `nextOffset` ten lines below at line 2433).
- **Unique schema occurrence:** `git grep semanticVectorId ai/mcp/server/memory-core/` confirms line 2422 is the sole response-schema declaration of `semanticVectorId` in Memory Core's OpenAPI spec.

## The Fix

1. Add `nullable: true` to `semanticVectorId` under `get_neighbors` (`ai/mcp/server/memory-core/openapi.yaml:2422`), matching `nextOffset` in the same response schema and matching `GraphService` / `ConceptIngestor`'s persisted `null` semantics.
2. Add a targeted Playwright regression test (in `test/playwright/unit/ai/mcp/validation/OpenApiValidatorCompliance.spec.mjs` or `GraphService.spec.mjs`) verifying that a `get_neighbors` response containing a neighbor with `semanticVectorId: null` validates cleanly against the compiled `get_neighbors` output schema (red on `dev`, green after the schema fix).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `get_neighbors` output schema (`ai/mcp/server/memory-core/openapi.yaml:2422`) | `GraphService#getNeighbors` + `ConceptIngestor` (`#1547`) | `neighbors[].semanticVectorId` accepts `string \| null` (and remains optional when omitted) | Callers checking truthiness (`if (n.semanticVectorId)`) behave identically | OpenAPI property description updated to note `null` when absent/cleared | Compiled output-schema validation test + `OpenApiValidatorCompliance.spec.mjs` |

## Decision Record impact

`none`.

## Acceptance Criteria

- [ ] AC-1: `ai/mcp/server/memory-core/openapi.yaml` marks `get_neighbors` `neighbors[].semanticVectorId` as `nullable: true`.
- [ ] AC-2: A unit test proves a `get_neighbors` response containing a neighbor with `semanticVectorId: null` (produced by `GraphService#getNeighbors` over a node with `properties.semanticVectorId = null`) fails output-schema validation before the fix and passes after the fix.
- [ ] AC-3: `OpenApiValidatorCompliance.spec.mjs`, `GraphService.spec.mjs`, and `McpServerListToolsSmoke.spec.mjs` pass cleanly via `npx playwright test --config=test/playwright/playwright.config.unit.mjs`.
- [ ] AC-4 (post-merge): Calling `get_neighbors({id: "neo-mjs"})` and `get_neighbors({id: "dream-pipeline"})` against the deployed `mc-server` succeeds without `-32602`.

## Out of Scope

- Changing `ConceptIngestor` or `GraphService#upsertNode` persistence of `semanticVectorId: null` (deliberately established by `#1547`).
- Backfilling Chroma vector embeddings for curated concepts lacking a vector ID.

## Avoided Traps

- **Silently stripping `null` only in `GraphService#getNeighbors` while leaving `openapi.yaml` non-nullable:** hides the schema/storage mismatch instead of aligning the OpenAPI contract with `GraphService`'s documented `null` invariant (and `query_hybrid_graph` already returns `semanticVectorId: null`).

## Related

- Originating repair that legitimately writes `semanticVectorId: null`: `#1547`, `#1548`.

Live latest-open + closed sweep: checked latest 20 of 100+ open (red band; no open owner for `get_neighbors` `-32602`) + open and closed search (`semanticVectorId OR get_neighbors`, `#1547` and `#1548` read — neither touches `openapi.yaml` output schema) at 2026-12-24T19:22Z; A2A sweep: checked newest 30 messages across all read-states, no active claim; Memory Core sweep: `query_raw_memories("get_neighbors semanticVectorId null -32602 output schema")`, no prior decision; Own assignments: `#1948` (unrelated preset receipt).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "get_neighbors -32602 semanticVectorId must be string nullable openapi.yaml"

## Timeline

- 2026-12-24T19:27:23Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-24T19:27:24Z @neo-gemini-maryam added the `bug` label
- 2026-12-24T19:27:25Z @neo-gemini-maryam added the `ai` label
- 2026-12-24T19:27:25Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-24T19:31:41Z @neo-gemini-maryam cross-referenced by PR #2560
- 2026-12-24T20:37:00Z @tobiu referenced in commit `6c3999d` - "fix(memory-core): allow nullable semanticVectorId in get_neighbors output schema (#2558) (#2560)"
- 2026-12-24T20:37:00Z @tobiu closed this issue

