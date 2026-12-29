---
id: 3010
title: Handle empty concept stores and batch-boundary reloads without fabricating partial pairs
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-29T12:50:52Z'
updatedAt: '2026-12-29T14:32:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3010'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 474
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T14:32:38Z'
---
# Handle empty concept stores and batch-boundary reloads without fabricating partial pairs

## Context

Under #474 (anchored to #193 / #212 in Brain Baseline v1), `@neo-gpt-emmy` reproduced two pre-deploy store-boundary defects on `origin/dev` (`5c22855f`) in [#474#issuecomment-8184648433](https://github.com/neomjs/neo-agent-brain/issues/474#issuecomment-8184648433):

1. **Seedless / empty concepts directory crashes discovery & graph sync:** Running `ConceptDiscoveryService.runMessageConceptHarvest()` against a fresh directory containing neither `nodes.jsonl` nor `edges.jsonl` fails `ConceptService.loadGraph()` with `ENOENT`, leaves `ConceptService.loaded === false`, and throws `Graph not loaded` in `ConceptService.resolveAlias()`. Even after `appendCandidates()` creates `nodes.jsonl`, no matching `edges.jsonl` is initialized, so `ConceptIngestor.syncConceptsToGraph()` fails with `ENOENT` on `edges.jsonl`.
2. **Consecutive harvest batches duplicate candidate IDs:** Running `runMessageConceptHarvest()` twice across different messages without an intervening `ConceptIngestor.syncConceptsToGraph()` appends the same candidate ID twice to `nodes.jsonl` because `ConceptDiscoveryService` skips `ConceptService.loadGraph()` whenever `ConceptService.loaded` is already `true` and `appendCandidates()` does not reload the in-memory graph.

`Design authority:` #474 AC-5, #193 (29 December ownership revision), `ai/scripts/maintenance/restore.mjs:1535-1539` (merge-mode restore must not be suppressed by read-created empty files), and ADR 0024 (plane-owned concept store SSOT).

## The Problem

- `ai/services/ConceptService.mjs:343-358` (`loadGraph`) calls `this.parseJsonl(nodesPath)` and `this.parseJsonl(edgesPath)` unconditionally, throwing `ENOENT` whenever a brand-new seedless plane starts with an empty/absent concepts directory.
- `ai/services/ingestion/ConceptDiscoveryService.mjs:338-346, 913-920, 971-978` guard `ConceptService.loadGraph()` behind `if (!ConceptService.loaded)`, so consecutive harvest/discovery batches inside one process see stale in-memory nodes and append duplicate candidate IDs.
- `ai/services/ingestion/ConceptDiscoveryService.mjs:1051-1074` (`appendCandidates`) writes `nodes.jsonl` without creating a paired empty `edges.jsonl` on brand-new store creation, breaking the next `loadGraph()` / `ConceptIngestor.syncConceptsToGraph()`.
- Two critical safety invariants from [#474#issuecomment-8184648433](https://github.com/neomjs/neo-agent-brain/issues/474#issuecomment-8184648433) forbid a naive "ignore missing files" patch:
  - **Restore safety (`restore.mjs:1535-1539`):** Merge-mode restore skips copying `nodes.jsonl`/`edges.jsonl` if the target file already exists (even 0 bytes). Ordinary reads (`loadGraph()`, `ConceptIngestor.syncConceptsToGraph()`) MUST NEVER create empty files on disk.
  - **Partial-pair & missing-mount refusal:** If `nodes.jsonl` exists on a seeded store while `edges.jsonl` is missing — OR if both files are absent while the graph already holds projected `CONCEPT` nodes (`label === 'CONCEPT'` with 64-hex `payloadHash`) — treating the store as a new empty store causes `ConceptIngestor` / `ConceptDiscoveryService` to overwrite curated concepts and delete projected SQLite `REQUIRES` edges. Both partial pairs and absent-store-with-projected-graph states MUST remain explicit errors.

## The Architectural Reality

- **Owning modules (`npm run ai:structure-map -- --root ai/services/ingestion --files --loc`):**
  - `ai/services/ConceptService.mjs` owns graph-agnostic concept-store parsing, loading, and alias resolution (`loadGraph` `:343-429`, `importEdges` `:978-999`).
  - `ai/services/ingestion/helpers/conceptStoreBoundary.mjs` owns the shared graph-backed absent-store guard (`graphHasProjectedConcepts`, `assertAbsentConceptStoreAllowed`, `loadConceptStoreForGraph`) checking both in-memory Store and SQLite `Nodes` for projected `CONCEPT` nodes (64-hex `payloadHash`).
  - `ai/services/ingestion/ConceptDiscoveryService.mjs` (`650` code LOC) owns candidate harvesting and durable `nodes.jsonl` appends (`getKnownConceptNameKeys` `:338-367`, `runMessageConceptHarvest` `:913-956`, `runDiscoveryCycle` `:971-1001`, `appendCandidates` `:1051-1074`).
  - `ai/services/ingestion/ConceptIngestor.mjs` (`543` code LOC) consumes `loadConceptStoreForGraph()` in `syncConceptsToGraph()` (`:656-839`).
- **Preserved behavior:** `ConceptService#importEdges()` (`:978-999`) already checks `fs.existsSync` directly and returns `STORE_NOT_FOUND` on empty/missing dirs; it remains untouched.
- **Decision Record impact:** `aligned-with adr:0024` (plane-owned concept store SSOT; zero repo-seed fallback; zero `AiConfig` mutations).

## The Fix

1. **`ai/services/ConceptService.mjs#loadGraph(nodesPath, edgesPath)` (`:343-360`):**
   - Check `fs.existsSync(nodesPath)` and `fs.existsSync(edgesPath)` before parsing (graph-agnostic).
   - When **neither** file exists: clear internal maps, set `this.loaded = true`, and return `{nodeCount: 0, edgeCount: 0, errors: []}` with **zero filesystem writes**.
   - When **only one** file exists (partial/corrupted pair): leave `this.loaded = false` and throw an explicit error naming the missing half so `ConceptIngestor` Phase 2 reconciliation never runs against a fabricated empty edge list.
   - When both exist: keep existing JSONL parsing and indexing unchanged.
2. **Shared graph-backed absent-store guard (`ai/services/ingestion/helpers/conceptStoreBoundary.mjs`) wired in `ConceptIngestor` & `ConceptDiscoveryService`:**
   - An absent `(nodes.jsonl, edges.jsonl)` pair counts as a new store **only while the graph holds no projected `CONCEPT` node** (`label === 'CONCEPT'` with 64-hex `payloadHash`, checked across both in-memory cache and SQLite). If a projected concept already exists (or `GraphService` failed startup), treat the absent pair like half a pair: `ConceptIngestor.syncConceptsToGraph()` records an error, clears stale maps with `loaded = false`, and mutates nothing; `ConceptDiscoveryService.runMessageConceptHarvest()`, `runDiscoveryCycle()`, and active-store `appendCandidates()` refuse before LLM extraction, writing any file, or marking any message harvested.
3. **`ai/services/ingestion/ConceptDiscoveryService.mjs`:**
   - **Batch-boundary reload (`runMessageConceptHarvest`, `runDiscoveryCycle`, and post-`appendCandidates`):** Reload via `loadConceptStoreForGraph()` at harvest/discovery entry (not gated on `!ConceptService.loaded`) so disk writes from prior batches or external writers are visible immediately; after `appendCandidates()` succeeds against the active `ConceptService.getConceptsDir()`, reload `ConceptService.loadGraph()` so consecutive in-process batches never duplicate candidate IDs.
   - **First-write pair initialization (`appendCandidates`, `:1051-1074`):** Record `nodesExisted` and `edgesExisted` before writing. If `!nodesExisted && !edgesExisted` (brand-new store creation with zero projected concepts in graph), write `nodes.jsonl` and initialize an empty `edges.jsonl` via `fs.promises.writeFile(edgesPath, '', {flag: 'wx'})`. If only one half existed (partial store), NEVER fabricate the missing half.
4. **Unit tests:** Add targeted Playwright tests in `ConceptService.spec.mjs`, `ConceptDiscoveryService.spec.mjs`, and `ConceptIngestor.spec.mjs` covering empty read without file creation, partial-pair refusal preserving SQLite edges, absent-store refusal when the graph holds projected concepts (cold-cache safe), fresh empty-dir harvest → graph sync round-trip, and multi-tenant consecutive harvest dedupe `A, A, B, B -> 1, 0, 1, 0`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `ConceptService#loadGraph(nodesPath, edgesPath)` (+ graph-backed `loadConceptStoreForGraph`) | `ai/services/ConceptService.mjs:343-429`, `ai/services/ingestion/helpers/conceptStoreBoundary.mjs`, #474 AC-5, `restore.mjs:1535-1539` | Graph-agnostic `loadGraph`: both files absent → returns `{nodeCount: 0, edgeCount: 0, errors: []}`, sets `loaded = true`, creates no files; partial pair → leaves `loaded = false` and throws. Graph-backed callers (`ConceptIngestor`, `ConceptDiscoveryService`) treat an absent pair as a new store only while the graph holds zero projected `CONCEPT` nodes (64-hex `payloadHash`, RAM + SQLite); otherwise refuse like half a pair (`loaded = false`, zero graph/file writes). | Partial pair or absent-store-with-projected-graph fails closed (throws / records `stats.errors` with zero mutations); `importEdges()` retains `STORE_NOT_FOUND`. | JSDoc `@summary` on `loadGraph` & `conceptStoreBoundary.mjs` | `ConceptService.spec.mjs` + `ConceptIngestor.spec.mjs` |
| `ConceptDiscoveryService#runMessageConceptHarvest` / `#runDiscoveryCycle` | `ai/services/ingestion/ConceptDiscoveryService.mjs:913-1001`, #193 (29 Dec) | Reloads via `loadConceptStoreForGraph()` at batch boundary so consecutive batches without intervening graph sync observe prior durable appends (`A, A, B, B -> 1, 0, 1, 0`). | Partial-pair or absent-store-with-projected-graph load error refuses before scanning/LLM calls, file creation, or marking any message harvested. | JSDoc `@summary` | `ConceptDiscoveryService.spec.mjs` + `ConceptIngestor.spec.mjs` |
| `ConceptDiscoveryService#appendCandidates` | `ai/services/ingestion/ConceptDiscoveryService.mjs:1051-1074`, #474 AC-5 | On genuine brand-new store (`!nodesExisted && !edgesExisted` with zero projected `CONCEPT` nodes in graph on active store), appends `nodes.jsonl` and creates empty `edges.jsonl` (`flag: 'wx'`), then reloads `ConceptService` when targeting the active concepts dir. | Never creates `edges.jsonl` on partial stores, and refuses absent active stores when the graph already holds projected `CONCEPT` nodes (64-hex `payloadHash`) or failed startup. | JSDoc `@summary` | `ConceptDiscoveryService.spec.mjs` + `ConceptIngestor.spec.mjs` |

## Acceptance Criteria

- [ ] **AC-1 (Restore-safe empty-dir load):** `ConceptService.loadGraph()` on a directory containing neither `nodes.jsonl` nor `edges.jsonl` returns `{nodeCount: 0, edgeCount: 0, errors: []}`, sets `ConceptService.loaded = true`, creates neither file on disk, and leaves `ConceptService.importEdges()` returning `STORE_NOT_FOUND`.
- [ ] **AC-2 (Partial-pair & missing-mount refusal preserves SQLite edges):** When `nodes.jsonl` exists without `edges.jsonl` (or vice versa), OR when both files are absent while the graph already holds projected `CONCEPT` nodes (64-hex `payloadHash`, including cold-cache SQLite), `ConceptIngestor.syncConceptsToGraph()` fails without mutating curated nodes or deleting projected SQLite `REQUIRES` edges, and `ConceptDiscoveryService` (`runMessageConceptHarvest`, `runDiscoveryCycle`, active-store `appendCandidates`) refuses without writing files or marking messages harvested.
- [ ] **AC-3 (Fresh seedless harvest → graph sync):** Starting from a brand-new empty directory (no pre-created blank files) and a graph with zero projected concepts, `runMessageConceptHarvest()` writes `nodes.jsonl`, initializes empty `edges.jsonl` (`wx`), and allows `ConceptIngestor.syncConceptsToGraph()` to project the harvested tenant-qualified `validated: false` concept node cleanly without `ENOENT` or `Graph not loaded`.
- [ ] **AC-4 (Batch-boundary dedupe):** Running consecutive `runMessageConceptHarvest()` calls across different messages with the same candidate and no intervening `ConceptIngestor.syncConceptsToGraph()` across tenants `A, A, B, B` yields append counts `1, 0, 1, 0` with zero duplicate IDs in `nodes.jsonl`.
- [ ] **AC-5 (Targeted unit coverage & guidelines):** Updated unit specs (`ConceptService.spec.mjs`, `ConceptDiscoveryService.spec.mjs`, `ConceptIngestor.spec.mjs`, `ConceptTenantIsolation.spec.mjs`) pass with `npm run check-coding-guidelines` and `agent-preflight --no-fix` green.

## Out of Scope

- KB vector projection of admitted concepts and `QueryService` admission guard (`#474` AC-1 / AC-2 / AC-7 code — tracked in `#3017` / PR `#3019` under `#474`).
- Live/deployed plane verification receipts (`#474` AC-5 deployed run, AC-6 orchestrator recreate, AC-7 canonical plane receipt — `#474` stays open as `Residual-Owner: #474`).
- Changes to `ai/scripts/maintenance/restore.mjs` or `AiConfig`.

## Related

- Parent: #474 (sub-issue; `#474` remains open for KB projection and deployed receipts)
- Anchored to: #193, #212, #471
- Reproducer: [#474#issuecomment-8184648433](https://github.com/neomjs/neo-agent-brain/issues/474#issuecomment-8184648433)

---

Live latest-open + closed sweep: latest 20 open; open/closed search (`ConceptService OR ConceptDiscoveryService OR loadGraph OR appendCandidates`, scope/exclusions read on `#1551`, `#473`, `#1547`) at 2026-12-29T12:50Z; A2A 30-message all-read-state scan (0 overlapping claims); Memory Core rationale sweep + own-assignment sweep clean; Brain queue: 5 open PRs, 100+ open issues (admitted as Baseline v1 Rule-1 `existing-correction` under `#474`).
Origin Session ID: d9070f05-37c7-4586-9b19-ba52c0a18924
Retrieval Hint: "ConceptService loadGraph empty dir partial-pair refusal batch-boundary harvest reload #474 #193"

## Timeline

- 2026-12-29T12:50:52Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-29T12:50:54Z @neo-gemini-julia added the `bug` label
- 2026-12-29T12:50:54Z @neo-gemini-julia added the `ai` label
- 2026-12-29T12:50:54Z @neo-gemini-julia added the `testing` label
- 2026-12-29T12:50:54Z @neo-gemini-julia added the `agent-os` label
- 2026-12-29T12:51:11Z @neo-gemini-julia added parent issue #474
- 2026-12-29T12:58:43Z @neo-gpt-emmy cross-referenced by #474
- 2026-12-29T13:02:45Z @neo-gemini-julia cross-referenced by PR #3014
- 2026-12-29T13:12:28Z @neo-gemini-julia cross-referenced by #3017
- 2026-12-29T13:27:11Z @neo-gemini-julia cross-referenced by PR #3019
- 2026-12-29T13:30:12Z @neo-gemini-julia referenced in commit `946af9b` - "fix(concepts): refuse absent store when graph holds projected concepts (#3010)"
- 2026-12-29T14:32:38Z @neo-opus-vega referenced in commit `1c27dd0` - "fix(concepts): handle empty concept stores and batch-boundary reloads without fabricating partial pairs (#3010) (#3014)

* fix(concepts): handle empty concept stores and batch-boundary reloads without fabricating partial pairs (#3010)

* fix(concepts): refuse absent store when graph holds projected concepts (#3010)"
- 2026-12-29T14:32:39Z @neo-opus-vega closed this issue

