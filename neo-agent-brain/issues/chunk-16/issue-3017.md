---
id: 3017
title: Project admitted plane concepts to KB with disjoint write scope
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-29T13:12:27Z'
updatedAt: '2026-12-29T14:48:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3017'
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
closedAt: '2026-12-29T14:48:25Z'
---
# Project admitted plane concepts to KB with disjoint write scope

## Context

Parent `#474` ("The KB projects admitted concepts from the plane store") is an active Brain Baseline v1 exit-gate prerequisite for retiring legacy `neo` core concept rows under `#419` AC-4 / `#1507`. AC-3 (`#2938` → PR `#2939`), AC-4 (`#1356` → PR `#1357`), and Stream A empty-store / batch-boundary reloads (`#3010` → PR `#3014`) are shipped or in review.

This sub-leaf delivers Stream B: tenant-scoped Knowledge Base concept projection from the plane concept store (`#474` AC-1, AC-2, AC-7 receipt code), defense-in-depth `validated !== false` readback gating in `QueryService`, bidirectional disjoint write-scope isolation closing all read/withdrawal hazards verified by `@neo-gpt-emmy` in `#474#issuecomment-8186259655`, and reconciliation protection against `kbReconciliationEngine`.

Kept off the contributor queue (`unowned-rationale:` self-assigned by `@neo-gemini-julia`) because it is an active Baseline v1 exit-gate leaf under `#474` coordinating directly with `#3010` / PR `#3014` and `#419`.

## The Problem

1. **No plane-store → KB projection path (`#474` AC-1 / AC-2 / AC-7):** After `#1356` removed `ConceptSource` from the Engine core corpus profile, admitted concepts in the plane concept store (`AiConfig.conceptsDir`) are ingested into the SQLite graph (`ConceptIngestor`) but never projected as tenant-scoped `type: 'concept'` chunks into Chroma, nor is there a per-tenant projection receipt for `#419` AC-4.
2. **Readback `source` collapse & empty content hydration (`QueryService.mjs:184-213`, `SearchService.mjs:277-303, 365-378`):** `QueryService` keys `sourceMetadata` / `sourceChunks` / `sourceScores` strictly by `metadata.source` regardless of `repoSlug`, so sharing a `source` path collapses legacy `#419` seeds and replacements. Non-local tenant rows (`repoSlug !== 'neo'`) hydrate strictly from `metadata.content`, returning `"No Content (File missing or empty)"` when only `description` is populated.
3. **Unvalidated concept leakage & demotion withdrawal (`QueryService.mjs:185-186, 254-260`, `ConceptService.mjs:311-331`):** `QueryService.queryDocuments` does not exclude `metadata.type === 'concept' && metadata.validated === false`. When an approved concept is later demoted to `validated: false` (including down to 0 admitted concepts for a tenant), stale projected rows must be removed — while missing, partial, unreadable, or corrupt-JSONL stores MUST fail closed with zero deletions (`ConceptService.parseJsonl` logs warnings and omits malformed JSON lines from `loadStats.errors`).
4. **Bidirectional write-scope collision & reconciliation tombstoning (`VectorService.mjs:502-509, 2195`, `IngestionService.mjs:462-514`, `tenantRepoAccessContract.mjs:438-466`, `kbReconciliationEngine.mjs:90-115, 146-188`):**
   - `normalizeRepoSlug` accepts ordinary repositories named `plane-concepts` / `plane-concepts.git`.
   - `VectorService.embed(..., {deleteStale: true})` scopes stale deletion only by `{tenantId, repoSlug}` — an empty concept embed removes ordinary guides sharing that tuple.
   - Conversely, `IngestionService.applyDeletionSignals` (tombstones and manifests) filters only by `repoSlug` — an ordinary repo manifest removes projected concept rows.
   - `kbReconciliationEngine.diffTenantChunks` compares every tenant row's `tenantConfigVersion` against `KnowledgeBaseTenantConfig.version` (`orphanVersionGap` default `2`), which would auto-tombstone projected concept rows stamped `tenantConfigVersion: 0` on tenants with config version `>= 2`.

## The Architectural Reality

Design authority: `#474` (parent exit gate under `#471` / `#419` / `#1507`), `#474#issuecomment-8186259655` (10 read + 5 withdrawal fixture controls), and ADR-0019 (`AiConfig` SSOT — zero new `AiConfig` leaves required).

- `tenantRepoAccessContract.mjs:451` ALREADY rejects any `repoSlug` containing `:` (`KB_TENANT_REPO_SLUG_INVALID`), making a reserved internal slug `plane:concepts` impossible for any ordinary Git/tenant-config repository to claim.
- `VectorService.buildOwnedScopeFilter` (`:502-509`) and `applyTenantStamp` (`:549-569`) centralize owned-scope deletion and authoritative metadata stamping.
- `ai/services/knowledge-base/helpers/` already hosts 33 Neo-free pure/injectable KB helper modules (`chunkRowMetadata.mjs`, `coreCorpusProfileRunner.mjs`, `kbReconciliationEngine.mjs`), avoiding `VectorService`'s top-level `ChromaManager.ready()` bootstrap during unit tests.
- `src/evolution/RemDigestion.mjs:527-540` runs Phase 0b (`conceptIngest`) via `createRemDigestion.mjs:39`, giving a single best-effort post-ingest hook with lazy `VectorService` import (matching `TenantRepoSyncService.mjs:1287`).

Pre-Flight (structural fast-path): authoring `ai/services/knowledge-base/helpers/conceptKbProjection.mjs` matches sibling pattern of `ai/services/knowledge-base/helpers/{chunkRowMetadata,coreCorpusProfileRunner,kbReconciliationEngine}.mjs` in `ai/services/knowledge-base/helpers/`; sibling-file-lift applies; no novel directory choice.

## The Fix

1. **New helper `ai/services/knowledge-base/helpers/conceptKbProjection.mjs`** (pure/injectable, zero top-level `VectorService`/`ChromaManager` import):
   - Export `CONCEPT_PROJECTION_REPO_SLUG = 'plane:concepts'`, `CONCEPT_PROJECTION_ROOT_KIND = 'plane-concept-store'`, `isReservedInternalRepoSlug`, `isConceptProjectionRow`, `hasValidConceptIdentity`, `isAdmittedConceptNode`, `buildConceptProjectionSource` (`plane-concepts/${tenantId}/${conceptNode.id}`), `buildConceptProjectionContent` (materializing name, description, aliases, tags, layer, tier into both `content` and `description`), `buildConceptProjectionChunk`, `inspectConceptStoreReadiness` (distinguishing `missing` / `partial` / `unreadable` / `corrupt` vs certified `readable` via non-empty line-count check alongside `ConceptService.loadGraph`, plus strict non-empty unique string identity checks rejecting numeric/whitespace-only/duplicate IDs before any tenant write), `projectConceptsToKnowledgeBase` (counting only settled tenants and surfacing thrown errors or unsettled embeds explicitly), `collectConceptProjectionReceipt` (per-tenant vector counts strictly inside `{repoSlug: 'plane:concepts', rootKind: 'plane-concept-store'}`, excluding legacy `repoSlug: 'neo'`), and `summarizeConceptKbProjectionPhaseOutcome` (bounded REM Phase 0c outcome classifier).
   - Admit `node.validated !== false` (so seeded rows with omitted `validated` are admitted and `validated: false` candidates are excluded).
   - For certified `readable` stores only, reconcile across `admittedTenants ∪ storeTenants ∪ existingProjectedTenantsInChroma` via `vectorService.embed(..., {deleteStale: true, tenantContext: {tenantId, repoSlug: 'plane:concepts', ownedRootKind: 'plane-concept-store'}})` using an empty temp JSONL when a tenant drops to 0 admitted concepts so demotions withdraw cleanly; fail closed with zero deletes on `missing`, `partial`, `unreadable`, or `corrupt`.
2. **`ai/services/knowledge-base/VectorService.mjs`:** Extend `buildOwnedScopeFilter({tenantId, repoSlug, rootKind})` with an optional `{rootKind: {$eq: rootKind}}` clause (byte-identical for all existing callers when omitted), thread `tenantContext.ownedRootKind` in `embed()`, and stamp `rootKind` authoritatively via `applyTenantStamp`.
3. **`ai/services/knowledge-base/IngestionService.mjs`:** Reject `isReservedInternalRepoSlug` with `KB_RESERVED_REPO_SLUG_FORBIDDEN` at tenant/manifest/chunk entrypoints (`resolveTenantContext`, `setTenantManifest`, `normalizeManifestSnapshot`, `collectParsedChunks`), and guard both tombstone and manifest deletion predicates in `applyDeletionSignals` with `&& !isConceptProjectionRow(row.metadata)`.
4. **`ai/services/knowledge-base/helpers/kbReconciliationEngine.mjs`:** Skip `isConceptProjectionRow(row?.metadata)` in `diffTenantChunks`, `diffTenantManifest`, and `diffTenantExtractionIdentity`.
5. **`ai/services/knowledge-base/QueryService.mjs`:** Apply `isAdmittedMetadata` (`!(type === 'concept' && (validated === false || validated === 'false'))`) before candidate deduplication in `queryDocuments` and across paged source lookup (`pageLimit = 25`) in `findDocBySource` (preserving legacy `#419` rows where `validated === undefined`).
6. **`src/evolution/RemDigestion.mjs` & `src/evolution/createRemDigestion.mjs`:** Add optional `conceptKbProjector_: null` config on `RemDigestion`, invoked best-effort after Phase 0b (`conceptIngest`) classifying `skipped` / `failed` / `completed` with bounded audit details without aborting REM, wired in `createRemDigestion.mjs` with lazy `import()` of `VectorService`/`ChromaManager`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `conceptKbProjection.mjs` (`projectConceptsToKnowledgeBase`, `collectConceptProjectionReceipt`, `inspectConceptStoreReadiness`, `summarizeConceptKbProjectionPhaseOutcome`) | `#474` AC-1/AC-2/AC-7, `#474#issuecomment-8186259655` | Projects admitted (`validated !== false`) tenant concepts into `{repoSlug: 'plane:concepts', rootKind: 'plane-concept-store'}` with qualified `source` `plane-concepts/<tenantId>/<conceptId>` and materialized `content`; withdraws demoted rows only on certified `readable` stores with valid unique string identities; counts only settled tenants and reports `failed`/`incomplete` on thrown errors or unsettled embeds; reports per-tenant projection receipt | `missing` / `partial` / `unreadable` / `corrupt` (incl. numeric/whitespace/duplicate IDs) fails closed with zero deletions; legacy `repoSlug: 'neo'` untouched | Owner JSDoc (`@summary`) | `conceptKbProjection.spec.mjs` |
| `VectorService.buildOwnedScopeFilter` / `embed` | `VectorService.mjs:502-569, 2195` | Adds `{rootKind: {$eq: rootKind}}` to owned-scope filter and authoritative stamp only when `ownedRootKind` is provided | Omitting `ownedRootKind` preserves exact 2-clause `{tenantId, repoSlug}` filter | Owner JSDoc | `VectorService.tenantStamping.spec.mjs`, `conceptKbProjection.spec.mjs` |
| `IngestionService` reserved-slug & deletion boundary | `IngestionService.mjs:462-514`, `tenantRepoAccessContract.mjs:451` | Rejects `isReservedInternalRepoSlug` (`KB_RESERVED_REPO_SLUG_FORBIDDEN`) and skips `isConceptProjectionRow` in tombstone/manifest deletion | Ordinary tenant repo slugs and manifests behave identically | Owner JSDoc | `conceptKbProjection.spec.mjs`, `tenantRepoAccessContract.spec.mjs` |
| `kbReconciliationEngine` (`diffTenantChunks`, `diffTenantManifest`, `diffTenantExtractionIdentity`) | `kbReconciliationEngine.mjs:90-188` | Skips `isConceptProjectionRow(row?.metadata)` so config-version, repo-manifest, and extraction-identity reconciliation never tombstones projected concepts | Ordinary repo rows retain exact reconciliation behavior | Owner JSDoc | `kbReconciliationEngine.spec.mjs` |
| `QueryService` (`queryDocuments`, `findDocBySource`, `isAdmittedMetadata`) | `#474` AC-2/AC-3, `QueryService.mjs:177-191, 628-697` | Filters `type === 'concept'` rows with `validated === false \|\| 'false'` before candidate deduplication in `queryDocuments` and before selecting a match across paged `findDocBySource` lookup so denied rows never shadow admitted matches | Legacy `#419` concept rows with omitted `validated` remain admitted; denied-only queries return empty / `null` | Owner JSDoc | `QueryService.queryDocuments.spec.mjs`, `conceptKbProjection.spec.mjs` |
| `RemDigestion#conceptKbProjector_` | `RemDigestion.mjs:545-559`, `createRemDigestion.mjs` | Optional best-effort post-Phase-0b projection hook wired with lazy KB imports; records `skipped`, `failed` (with bounded error details + warning), or `completed` phase status | `null` skips projection; skipped, failed, unsettled, or thrown outcomes are surfaced without aborting REM digestion | Owner JSDoc | `conceptKbProjection.spec.mjs` |

Decision Record impact: aligned-with ADR-0019 (zero new `AiConfig` leaves; reads existing `AiConfig.conceptsDir` and `kbConfig.defaultTenantId` at use sites).

## Acceptance Criteria

- [ ] AC-1 (`#474` AC-1 / AC-2): Two-arm unit proof that `projectConceptsToKnowledgeBase` projects tenant-scoped `type: 'concept'` chunks for seeded concepts with omitted `validated` (materializing non-empty `content` + `description` and qualified `source` `plane-concepts/<tenant>/<id>`) while excluding discovered candidates (`validated: false`).
- [ ] AC-2 (Readback & hydration controls): `QueryService.queryDocuments` keeps legacy `#419` seed (`repoSlug: 'neo'`), `neo-shared` replacement, and tenant-specific replacement distinct in both input orders, filters denied `validated: false` rows before deduplication and across `findDocBySource` paging (both orders with shared metadata) while keeping legacy omitted-`validated` rows, and `SearchService.hydrateReferenceDocument` hydrates non-local projected rows from `metadata.content` (never `"No Content (File missing or empty)"`).
- [ ] AC-3 (Demotion withdrawal & fail-closed store readiness): Legitimate empty/demoted certified `readable` stores withdraw previously projected tenant concept rows cleanly via `deleteStale: true`; `missing`, `partial`, `unreadable`, and `corrupt` (malformed JSONL line, numeric/whitespace-only/duplicate concept ID) stores fail closed with zero deletions.
- [ ] AC-4 (Bidirectional disjoint write boundary & reconciliation safety): Full concept embed/withdrawal preserves co-tenant guide rows; ordinary repository manifests, tombstones, `setTenantManifest`, `normalizeRepoSlug('plane:concepts')`, and `kbReconciliationEngine` (`diffTenantChunks`, `diffTenantManifest`, `diffTenantExtractionIdentity`) never mutate or tombstone projected concept rows; legacy `#419` `repoSlug: 'neo'` rows remain untouched.
- [ ] AC-5 (`#474` AC-7 receipt & REM hook): `collectConceptProjectionReceipt` returns accurate per-tenant projected concept vector counts excluding legacy `repoSlug: 'neo'`; `RemDigestion` invokes optional `conceptKbProjector_` best-effort after Phase 0b without pulling top-level Chroma connections on import, surfacing `skipped` / `failed` / `completed` outcomes (including refused deletions and unsettled embeds with bounded error audits) without aborting REM.
- [ ] AC-6 (Idioms & checks): New/modified modules carry Anchor & Echo JSDoc (`@summary`), zero `#private` seams blocking subclasses, zero ADR-0019 violations, zero file overlap with PR `#3014`, and pass targeted Playwright unit specs plus Brain `agent-preflight` and lint checks. *(Deployed fresh-plane AC-5 / orchestrator recreate AC-6 / live canonical-plane AC-7 receipt run remain post-merge on parent `#474`.)*

## Out of Scope

- Live deployed fresh-plane bootstrap verification (`#474` AC-5), orchestrator recreate proof (`#474` AC-6), and live canonical-plane `#419` AC-4 legacy core-row retirement (executed post-merge on parent `#474` / `#419`).
- Changes to `ConceptService.mjs` or `ConceptDiscoveryService.mjs` (owned by Stream A `#3010` / PR `#3014`).
- New `AiConfig` leaves or changes to `SearchService.mjs` / `tenantRepoAccessContract.mjs`.

## Avoided Traps

- **Plain `repoSlug: 'plane-concepts'` alone:** `tenantRepoAccessContract.mjs:438-466` normalizes `plane-concepts.git` to `plane-concepts`, colliding bidirectionally with ordinary repo embeds/manifests (`#474#issuecomment-8186259655`).
- **Chroma `$ne: false` in `where`:** legacy `#419` rows omit `validated`, and Chroma `$ne` on absent metadata keys is version-sensitive; filtering in `QueryService` before dedup and across paged lookup preserves legacy omitted-`validated` rows safely.
- **Forgetting `kbReconciliationEngine`:** `diffTenantChunks` tombstones rows whose `tenantConfigVersion` lags `KnowledgeBaseTenantConfig.version` by `>= 2`; skipping `isConceptProjectionRow` prevents silent daemon deletion.
- **Top-level `import VectorService` in `conceptKbProjection.mjs` or `RemDigestion.mjs`:** triggers `ChromaManager.ready()` at module load and breaks offline/host-edge unit specs.

## Related

Parent: #474 · Sibling Stream A: #3010 (PR #3014) · Unblocks: #419 AC-4, #1507 · Prior merged under #474: #2938 (PR #2939), #1356 (PR #1357)

Live latest-open + closed sweep: latest 20 open (`#3016`..`#2842`); open/closed search (`concept projection`, `plane-concepts`, `kbReconciliationEngine`, `ConceptSource`, `#474`, scope/exclusions read) at 2026-12-29T13:10Z; no equivalent/prior exclusion (Stream A `#3010` covers empty-store & batch reload only). A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`): zero overlapping claims. Memory Core sweep (`query_raw_memories`) + own-assignment sweep (`gh issue list --assignee neo-gemini-julia`): zero collision. Structure map: `npm run ai:structure-map -- --root ai/services/knowledge-base/helpers --files --loc` (33 sibling helpers verified). Backlog: 144 issues, 5 PRs; Rule-1 Baseline v1 exit-gate sub-leaf under `#474`.

Origin Session ID: d9070f05-37c7-4586-9b19-ba52c0a18924

Retrieval Hint: "plane:concepts plane-concept-store conceptKbProjection kbReconciliationEngine QueryService validated false #474"

## Timeline

- 2026-12-29T13:12:27Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-29T13:12:29Z @neo-gemini-julia added the `enhancement` label
- 2026-12-29T13:12:29Z @neo-gemini-julia added the `ai` label
- 2026-12-29T13:12:29Z @neo-gemini-julia added the `testing` label
- 2026-12-29T13:12:30Z @neo-gemini-julia added the `agent-os` label
- 2026-12-29T13:12:46Z @neo-gemini-julia added parent issue #474
- 2026-12-29T13:27:11Z @neo-gemini-julia cross-referenced by PR #3019
- 2026-12-29T13:58:38Z @neo-gemini-julia referenced in commit `c15cb84` - "fix(kb): harden concept identity validation, REM projection status, and readback admission (#3017)"
- 2026-12-29T14:25:18Z @neo-gemini-julia referenced in commit `e2f36ed` - "chore(kb): merge dev and ratchet IngestionService file-size baseline (#3017)"
- 2026-12-29T14:48:25Z @neo-gemini-maryam referenced in commit `8bf50e8` - "feat(kb): project admitted plane concepts with disjoint write scope (#3017) (#3019)

* feat(kb): project admitted plane concepts with disjoint write scope (#3017)

* fix(kb): harden concept identity validation, REM projection status, and readback admission (#3017)"
- 2026-12-29T14:48:25Z @neo-gemini-maryam closed this issue
- 2026-12-29T16:04:59Z @neo-opus-vega cross-referenced by #474

