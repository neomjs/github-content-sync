---
id: 2653
title: Deduplicate TenantRepoSyncService.mjs row/checkpoint builders to graduate out of Red band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:37:13Z'
updatedAt: '2026-12-26T13:31:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2653'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T13:31:56Z'
---
# Deduplicate TenantRepoSyncService.mjs row/checkpoint builders to graduate out of Red band

## Context

Brain Baseline v1 Criterion-2 purely subtractive maintainability cleanup (`ROADMAP.md:41–48`, sub-issue of `#212`): `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` currently sits at **`2,216` code LOC** (`4,148` total lines) in `.github/file-size-baseline.json` — inside the Red (`> 2,000`) band — due to 11 duplicated `repoStates` row shapes, 4 repeated `...priorState` checkpoint builders, 4 repeated access-readiness cache sets, and repeated error/selector/due-check helpers. Consolidating these clusters graduates `TenantRepoSyncService.mjs` **out of Red (`> 2,000`) into Yellow (`< 2,000`)** in a single strictly subtractive PR.

## The Problem

1. `syncTenantRepos` builds 6 prior-state rows and 5 attempt-outcome rows with repeated `repoStates.push({...})`, `rev ? rev.slice(0, 8) : null` (10×), `ms ? new Date(ms).toISOString() : null` (7×), and 3 identical `classifyEmbeddingRecoveryState(...)` calls.
2. `buildEmbeddingRecoveryEpisode` repeats the exact same 8-key object in both branches, and 4 retained-checkpoint writes (`deferred`, `partial-progress`, `stopped`, `foldInFlightAttempts`) repeat `...priorState` field assembly.
3. `refreshTenantRepoAccessReadinessEntry` repeats 4 identical 9-line `accessReadinessCache.set(...)` blocks, `assertFullMaterializationEffect` repeats 3 identical `TenantRepoSyncError` payloads, and `runTask` / `syncTenantRepos` / `readPersistedRevisions` / `clearTenantRepoBackoff` repeat failure/lease-lost/selector/due-check boilerplate alongside dead `KB_TENANT_REPO_SYNC_INVALID_SLICE_BUDGET` import and dead `EMBEDDING_PROBE_MS_PER_ESTIMATE_TOKEN` constant.

## The Architectural Reality

- All 3 public exports (`isTenantRepoDisabled`, `UNDELIVERABLE_CENSUS_MAX_IDS`, default `Neo.setupClass(TenantRepoSyncService)`) and all class methods stay 100% behaviorally identical.
- Critical anchors preserved verbatim:
  - `TextEmbeddingService.embedText(text, explicitProvider, options)` (`L1193–1194`, asserted by `providerLaneComposition.mjs:159`).
  - `resolveIngestionService()` (`L3717–3720`, regex-matched by `TenantRepoSyncService.spec.mjs:9758–9768` for `services.KB_IngestionService`).
  - `new AbortController()` (`L2040`, asserted by `ProbeMutationDispositionGuard.spec.mjs:47`).
  - `writePersistedRevisions` (`L3985–4035`) with `// atomic-write-ok:` comment.
  - `completed` (`L3260`) and `failed` (`L3444`) stay clean explicit objects (no `...priorState` spread) so stale fields never leak.
  - ADR-0019 read: preserve all existing call-time `AiConfig.*` use-site reads and `runTask`'s intentional non-defaulting of `concurrencyLimit`/`concurrencyGateTimeoutMs`.

## The Fix

Purely subtractive consolidation inside `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` (zero new `.mjs` files) + downward ratchet of `.github/file-size-baseline.json` below `2,000`:
1. Add `shortRev`, `isoOrNull`, local `classifyRecovery`, and `pushPriorRepoState` / `pushAttemptRepoState` row builders inside `syncTenantRepos` (preserving exact full-rev vs short-rev per row).
2. Collapse `buildEmbeddingRecoveryEpisode` and add `buildRetainedCheckpointState` for the 4 retained-checkpoint writes (leaving `completed` and `failed` explicit).
3. Collapse the 4 `accessReadinessCache.set(...)` blocks in `refreshTenantRepoAccessReadinessEntry` via a local `setEntry` helper.
4. Factor `failMaterialization` inside `assertFullMaterializationEffect` and inline the two 1-line fence-census wrappers into direct `buildFenceCensus` calls.
5. Remove dead `KB_TENANT_REPO_SYNC_INVALID_SLICE_BUDGET` import and `EMBEDDING_PROBE_MS_PER_ESTIMATE_TOKEN` constant, reuse `resolveRepoBaseCadenceMs`, and add `codedError`, `failTask`, `throwLeaseLost`, `checkRepoDue`, `readTenantManifest`, `observeOutstanding`, and `failUnknownRepoSelectors`.

Decision Record impact: none (`ADR 0019` read; no `AiConfig` leaves added or modified).

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` shrinks below `2,000` code LOC (target `-270` to `-340` code LOC from `2,216` → `<= 1,950`, strictly net `<= 0` total LOC, zero new `.mjs` files), graduating out of Red, and `.github/file-size-baseline.json` is ratcheted down to the exact post-edit `ai:check-file-sizes` count.
- [ ] AC-2: All exports, all 4 source-reading test anchors, ADR-0019 call-time `AiConfig` reads, and existing WHY/invariant comments remain intact; all Brain lints (`ai:check-file-sizes`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns.mjs`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) exit `0`.
- [ ] AC-3: All 10 `TenantRepoSyncService`, scheduling, maintenance, probe-guard, and `providerLaneComposition` Playwright unit specs pass 100% with zero regressions.

## Out of Scope

- Behavioral changes to tenant repo sync scheduling, checkpoint semantics, or embedding recovery policy.
- Splitting `TenantRepoSyncService.mjs` into new `.mjs` files.

## Related

Parent epic: `#212` (Brain Baseline v1 Criterion-2 subtractive maintenance).

---

Live latest-open + closed sweep: checked latest 20 open issues (red band, Criterion-2 purely subtractive per `ROADMAP.md:41–48`) + open and closed searches (`TenantRepoSyncService` / `TenantRepoSyncService deduplicate OR baseline`) at 2026-12-26T12:35Z; 0 overlapping code-editing issues or open PRs.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:35Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `TenantRepoSyncService deduplicate file-size-baseline 2216 red file` and checked own open Brain assignments (`#2633`, `#2638`, `#2643`); zero overlap.
Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`, exit 0): touches existing `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` (`2,216` code LOC); creates `0` new `.mjs` files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, Brain Baseline v1 steward subtractive wave; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "TenantRepoSyncService deduplicate file-size-baseline 2216 graduate out of red Brain Baseline v1"

## Timeline

- 2026-12-26T12:37:14Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T12:37:15Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:37:15Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T12:37:15Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:37:15Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T12:37:42Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T12:39:10Z @neo-gemini-julia added parent issue #212
- 2026-12-26T13:00:26Z @neo-gemini-julia cross-referenced by PR #2661

