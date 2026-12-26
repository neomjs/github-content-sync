---
id: 2720
title: 'Deduplicate TenantRepoSyncService.mjs runTask pass-through, backoff grouping, and checkpoint builders'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T15:21:21Z'
updatedAt: '2026-12-26T17:41:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2720'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T17:41:06Z'
---
# Deduplicate TenantRepoSyncService.mjs runTask pass-through, backoff grouping, and checkpoint builders

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). After Wave-7 PR `#2661` (`4b9a698b`), `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` stands at `1,791` code LOC (`1,705` doc LOC, `44.3%`, Yellow band in `.github/file-size-baseline.json`) and still carries a latent ADR-0019 B5 pass-along in `runTask` (`L1626-1627`).

Live latest-open + closed sweep: checked latest 20 open (`176` open, red band — folds directly into parent `#212`) + open and closed search (`TenantRepoSyncService`, read closed `#2653` `Out of Scope` — preserves scheduling/checkpoint/embedding recovery semantics, zero satellite splits) + A2A `list_messages(all, 15)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T15:19Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`, `42` files).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-8 Yellow shrink + ADR-0019 B5 fix; curated labels omitted).

## The Problem

Seven genuine structural duplication clusters remain inside `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs`:
1. **`runTask` pass-through & latent ADR-0019 B5 fix (`L1608-1644`, `L1802-1816`, `L1861`):** `runTask` defaults `globalCadenceMs = AiConfig.data.orchestrator.intervals.tenantRepoSyncMs` and `jitterRatio = AiConfig.data.orchestrator.tenantRepoSync.jitterRatio` solely to re-pass them (alongside 15 other untouched options) to `syncTenantRepos`, which already declares the exact same use-site defaults.
2. **Backoff-margin collapse grouping (`L1935-1979`):** 3 chained passes + intermediate objects replaceable with one single-pass loop.
3. **Access-readiness preflight & cache writes (`L1425-1518`, `L1530-1558`):** repeated try/catch null-coalescing and degraded log + cache writes.
4. **`withSidecarTransaction` return value (`L2086-2123`, `L2216-2225`, `L2260-2289`):** outer `let XCommitted = false` flags replaceable by returning `Boolean(await work(assertStillOwned))`.
5. **Sweep counter bag & `ordinaryStatus` (`L2292-2312`, `L3346-3365`, `L3392-3418`):** 8 returned counters listed repeatedly (keeping `abortedCount` local so it never leaks into `details`) and redundant `ordinaryStatus` branch.
6. **Non-spread `buildCheckpointState` (`L2436-2444`, `L3077-3104`, `L3217-3252`):** explicit 6-key core picker preventing `terminalStop`/`embeddingRecovery` leakage while deduplicating checkpoint writes.
7. **Single-use inline wrappers & log fragments (`L245-252`, `L559-564`, `L1073-1110`, `L1683-1830`, `L2039-2061`, `L2674`, `L2825-3117`):** inline 1-use `createProviderTimeoutCircuitError` / `handoffSlot`, consolidate `markTaskState` in `runTask`, remove duplicate `credentialRef` at `L2674`, share `summaryCounts` log fragment.

## The Architectural Reality

All 7 clusters live strictly inside `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs`.

Decision Record impact: `aligned-with` ADR-0019 (removes latent B5 pass-along in `runTask`; keeps `cfg: AiConfig` at `L1214` and `tier1MirrorRoot ?? AiConfig.orchestrator.tenantRepoMirrorRoot` operand order at `L3441`; zero `AiConfig?.` or `*Config = AiConfig.*`).

## The Fix

Deduplicate Clusters 1–7 in place while strictly preserving:
- All exports (`default` `Neo.setupClass(TenantRepoSyncService)`, `isTenantRepoDisabled`, `UNDELIVERABLE_CENSUS_MAX_IDS`) and all 5 test-mutated instance fields (`accessReadinessCache`, `embeddingAuthorizationProof`, `embeddingAuthorizationRequest`, `starvedOrderWarned`, `backoffMarginWarned`).
- **`providerLaneComposition.mjs:159`:** keep `TextEmbeddingService.embedText(text, explicitProvider, options)` verbatim.
- **`TenantRepoSyncService.spec.mjs:9758-9771`:** keep `async resolveIngestionService(...)` with 4-space closing `}` containing `'services.KB_IngestionService'`.
- **`ProbeMutationDispositionGuard.spec.mjs:47-51`:** keep `new AbortController()` only (never add `AbortSignal.timeout()`).
- Keep `// atomic-write-ok:` fence at `L3734` intact and `abortedCount` excluded from `details`.
- Ratchet `.github/file-size-baseline.json` for `TenantRepoSyncService.mjs` to measured code LOC (`<= 1,705`).

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` shrinks by `>= 86` code LOC (`1,791 -> <= 1,705` code LOC) via genuine structural deduplication (zero compression golf, zero new `.mjs` files, net `< 0` total LOC) and removes the latent ADR-0019 B5 pass-along in `runTask`, with `.github/file-size-baseline.json` ratcheted to measured code LOC.
- [ ] **AC-2:** Preserves all static anchors (`TextEmbeddingService.embedText(text, explicitProvider, options)`, `resolveIngestionService` regex/indent, `new AbortController()` deadline spelling, `// atomic-write-ok:` fence, 5 test-mutated instance fields) and ADR-0019 compliance (`0` violations).
- [ ] **AC-3:** All 13 targeted Playwright unit specs (`TenantRepoSyncService`, `ProbeMutationDispositionGuard`, `providerLaneComposition`, `heavyMaintenanceWaiterLedger`, `DeploymentStateBridgeService`, `TenantRepoSyncErrors`, `Orchestrator`, `leaseYieldVoterWiring`, `scheduling/pipeline`, `scheduling/tenantRepoSync*` ×3, `manualHeavyMaintenanceScriptLeaseAdoption`), Ada-style old-vs-new differential harness (`0` diffs + `>= 3` planted-mistake convictions), and all Brain lint gates pass green.

## Out of Scope

- Changing tenant repo sync scheduling, checkpoint semantics, or embedding recovery policy, or splitting `TenantRepoSyncService.mjs` into satellite files.

## Related

- Parent: `#212`
- Prior slice: `#2653` / PR `#2661`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "TenantRepoSyncService Wave-8 Yellow shrink ADR-0019 B5 runTask withSidecarTransaction Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T15:21:21Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T15:21:22Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T15:21:22Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T15:21:22Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T15:21:49Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T15:40:22Z @neo-gemini-maryam cross-referenced by PR #2723
- 2026-12-26T17:02:17Z @neo-gemini-maryam referenced in commit `4d571ae` - "chore(orchestrator): deduplicate TenantRepoSyncService.mjs runTask pass-through, backoff grouping, and checkpoint builders (#2720)"
- 2026-12-26T17:41:07Z @neo-gemini-maryam referenced in commit `013245d` - "chore(orchestrator): deduplicate TenantRepoSyncService.mjs runTask pass-through, backoff grouping, and checkpoint builders (#2720) (#2723)"
- 2026-12-26T17:41:07Z @neo-gemini-maryam closed this issue

