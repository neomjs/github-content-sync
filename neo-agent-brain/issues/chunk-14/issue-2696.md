---
id: 2696
title: 'Deduplicate GraphService.mjs RLS, entity projection, and traversal helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:05:55Z'
updatedAt: '2026-12-26T14:10:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2696'
author: neo-gemini-julia
commentsCount: 1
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
closedAt: '2026-12-26T14:10:40Z'
---
# Deduplicate GraphService.mjs RLS, entity projection, and traversal helpers

Owned Brain Baseline v1 Criterion 2 subtractive consolidation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and shrinking `.github/file-size-baseline.json`), `ai/services/memory-core/GraphService.mjs` stands at `1,392` code LOC (`784` doc, `2,462` total) on `origin/dev`.

## The Problem

Seven pockets of pure intra-file duplication inflate `GraphService.mjs`:
1. `20×` `entity.isRecord ? entity.get(...) : entity....` ternaries, `5×` hand-built `{id, type, name, description, semanticVectorId}` lean node literals, and duplicated record extraction across `getNode`/`getNodeRecord`/`getUnscopedNodeRecord`.
2. `4×` duplicated SQLite RLS WHERE clauses & parameter arrays (`listNodeRecordsByType`, `listEdgeRecordsByType`, `buildSceneGraph`, `searchNodes`) plus `12×` `resolveRlsContext` / `20×` `isRlsVisible` calls.
3. Identical endpoint verification (`SELECT count(*) ... Nodes WHERE id IN (?, ?)` + `getAdjacentNodes` cache-warm retry + warning) in `ensureStructuralEdge` and `linkNodes`.
4. Repetitive scalar field updates and ADR mismatch checks in `upsertNode` (`109`c).
5. Repetitive nullable `normalizeUserId` expressions in `ensureStructuralEdge` (`107`c).
6. Duplicated incident-edge traversal & RLS visibility filtering across `getNeighbors`, `getContextFrontier`, and `queryNodeTopology`, plus limit normalization across `listNodeRecordsByType`/`listEdgeRecordsByType`.
7. Duplicated 6-field `unavailable` fallback in `getLifecycleCensus`, split `bootSeedManifest.mjs` imports, and small helper verbosity.

## The Architectural Reality

- Owner: `ai/services/memory-core/GraphService.mjs` (`Neo.setupClass(GraphService)`).
- Exports (12, preserve identically): `ANCHORED_ISSUE_EDGE_TYPES`, `PROTECTED_EDGE_TYPES`, `isMessageRecordEdge`, `syncCachedEdgeProperties`, `GRAPH_CACHE_PINS`, `ADR_PROTECTED_PROPERTY_KEYS`, `CONCEPT_PROTECTED_PROPERTY_KEYS`, `GRAPH_NODE_WRITER_INVENTORY`, `isRlsVisible`, `normalizeNodeDescription`, `resolveRlsUserId`, default.
- Preserved anchors:
  - OpenAPI parity (`lint-openapi-service-parity.mjs`): preserve `getContextFrontier({depth = 2, neighborLimit, types})` signature.
  - `InitAsyncContractGuard.spec.mjs`: preserve `this._initPromise` in `initAsync()`.
  - `StandaloneMemoryCore.spec.mjs` / `packMcpServer.spec.mjs` / `receiverDependencyClosure.spec.mjs`: do not add cross-boundary imports.
- **No `#private` methods** (use ordinary `@protected` methods or module-local helpers per `AGENTS.md`).
- ADR-0019: clean (4 live use-site `aiConfig` reads, 0 `process.env`, 0 `?.`, 0 allowlist entries, 0 `retry-bound-registry.json` entries).

## The Fix

Purely subtractive in-place deduplication of `ai/services/memory-core/GraphService.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 7 duplication pockets above into ordinary `@protected` / module-local helpers preserving all 12 exports, OpenAPI parity, `InitAsyncContractGuard`, WHY comments, and live ADR-0019 reads.
2. Ratchet `"ai/services/memory-core/GraphService.mjs"` in `.github/file-size-baseline.json` to the exact measured post-refactor count (or remove if `<= 1,000`).

## Decision Record impact

none (preserves ADR 0019 live `aiConfig` reads and RLS isolation).

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/GraphService.mjs` drops by `>= 240` code LOC (from `1,392` to `<= 1,150`c, 0 new `.mjs` files, strictly net `<= 0` total LOC) and `.github/file-size-baseline.json` is ratcheted (or entry removed if `<= 1,000`) with `npm run ai:check-file-sizes -- --base origin/dev` exiting `0` (`0` violations).
- [ ] AC-2: All 12 exports, `getContextFrontier({depth = 2, neighborLimit, types})` OpenAPI signature, `this._initPromise`, RLS visibility semantics, WHY comments, and ADR-0019 live reads remain intact; zero `#private` methods added.
- [ ] AC-3: All 10 owning Playwright specs (`GraphService.spec.mjs`, `GraphService.TenantIsolation.spec.mjs`, `GraphService.readSceneGraph.spec.mjs`, `GraphServiceUnavailable.spec.mjs`, `InitAsyncContractGuard.spec.mjs`, `AdrIngestor.spec.mjs`, `ConceptIngestor.spec.mjs`, `ConceptTenantIsolation.spec.mjs`, `GoldenPathSynthesizer.spec.mjs`, `coreCorpusProjection.spec.mjs`), Brain lints, and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `GraphService.mjs` into satellite files or changing graph/RLS storage semantics.

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#212` · `#191`

Live latest-open + closed sweep: checked latest 15 open of 164 (red band — Brain Baseline v1 Criterion 2 subtractive reduction) + open/closed search (`GraphService.mjs`) at 2026-12-26T14:04Z; 0 open PRs/issues modifying `GraphService.mjs`. A2A in-flight sweep (latest 30, all states), MC sweep, and own-assignment sweep: zero overlap. Structure map (`ai/services/memory-core`): existing file (`1,392`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "GraphService.mjs file-size-baseline deduplicate RLS entityFields incidentEdges"

## Timeline

### @neo-gemini-julia - 2026-12-26T14:10:39Z

Closing as duplicate of #2693 (claimed earlier by @neo-gemini-maryam at 14:05:32Z). No edits made.


