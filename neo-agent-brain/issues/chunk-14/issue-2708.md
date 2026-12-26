---
id: 2708
title: 'Deduplicate FleetLifecycleService.mjs leases, gates, window settlement, and generation helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:43:40Z'
updatedAt: '2026-12-26T16:11:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2708'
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
closedAt: '2026-12-26T16:11:40Z'
---
# Deduplicate FleetLifecycleService.mjs leases, gates, window settlement, and generation helpers

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). `ai/services/fleet/FleetLifecycleService.mjs` currently stands at `2,177` code LOC (`1,497` doc LOC, `4,208` total lines, Red band `> 2,000` in `.github/file-size-baseline.json`), only `-178` code LOC from exiting the Red band.

Live latest-open + closed sweep: checked latest 20 open (`160` open, red band — folds directly into parent `#212`) + open and closed search (`FleetLifecycleService`, read closed `#2670` `Out of Scope` — `#2614` is parked with zero open PR) + A2A `list_messages(all, 20)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T14:40Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`, `184` files).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-7 Red-band exit; curated labels omitted).

## The Problem

Six genuine structural duplication clusters remain inside `ai/services/fleet/FleetLifecycleService.mjs`:
1. **Seat-lease I/O, SHA-256 digest & PID-liveness duplication** (`L2266-2339`, `L2367-2444`, `L2553-2576`, `L3645-3679`): 5 repeated lease-path / read / parse / hash blocks and a re-implemented `getProcessSignalFn()(pid, 0)` liveness check duplicating `this.isProcessAlive(lease.pid)`.
2. **`start()` / `stop()` gate, Codex Desktop cleanup-retry & rollback flows** (`L960-971`, `L1009-1068`, `L1228-1251`, `L1471-1496`, `L1719-1732`): identical Codex Desktop cleanup-retry block in `start()`/`stop()`, duplicated post-spawn abort rollback sequences, duplicated Codex Desktop refusal builders, and duplicated 4 fleet-wide start-gate checks.
3. **Window-placement settlement & refusal boilerplate** (`L2939-3036`): 6 repeated `Object.assign(placement, {state: 'refused', ...})` calls and 3 duplicated `isWindowRefusal` warning branches inside `restoreSeatWindow`.
4. **Harness-generation family guards, store queries & pinned-binary lookups** (`L1670`, `L2285-2295`, `L2332`, `L3548-3862`, `L3875-3988`): 8 repeated generation-family / store-query / short-id expressions and 3 duplicated pinned-vs-configured binary resolutions.
5. **Runtime-pin verification cache & tracked-record predicates** (`L1598`, `L1742`, `L1881`, `L2665-2681`, `L2776-2783`, `L2993`, `L3349`, `L3379`): identical `JSON.stringify(start.runtime)` promise-map lookup in `recoverRuntimeCustodyUnderGuard` and `verifySurvivor`, 4 identical tracked-running-record predicates, and 2 unresolved-cleanup predicates.
6. **Env-map validation loops & `inspectPreparedRemoteMcpAdapter` error prefix** (`L1161-1211`, `L3210-3221`, `L4009-4024`, `L4045-4118`).

## The Architectural Reality

All six clusters live strictly inside `ai/services/fleet/FleetLifecycleService.mjs`. No new files or public contract changes are needed.

Decision Record impact: `aligned-with` ADR-0019 (all `AiConfig.fleet.*` and `*.exportEnv()` reads remain inline at use sites; zero module-scope leaf captures, zero `?.` on `AiConfig`, zero pass-throughs).

## The Fix

Deduplicate all six clusters in place with compact JSDoc'd helpers while preserving:
- `SEAT_LEASE_FILE` and `default` (`Neo.setupClass(FleetLifecycleService)`) exports verbatim.
- All 41 plain stubbed instance fields and getters (`getRegistry`, `getLaunchAdmission`, `getHarnessGenerationRoot`, `getHarnessGenerationStore`, `getSpawnFn`), zero `#private` members.
- `seatLifecycle.spec.mjs` Acorn AST invariant: keep all `record.state = '<literal>'` / `Object.assign(record, {state: '<literal>'})` writes using direct string literals (NEVER indirect `state` through a helper variable!).
- `ProbeMutationDispositionGuard.spec.mjs` (`new AbortController()` and `AbortSignal.timeout()` spellings intact) and `FleetRegistryService.spec.mjs` token-allowlist invariants.
- Ratchet `.github/file-size-baseline.json` for `ai/services/fleet/FleetLifecycleService.mjs` to its measured code LOC (`<= 1,999`, exiting the Red band).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/FleetLifecycleService.mjs` shrinks from `2,177` to `<= 1,999` code LOC (Red-band exit) via genuine structural deduplication (zero compression golf, zero new files, net `< 0` total LOC), and `.github/file-size-baseline.json` is ratcheted to the measured code LOC.
- [ ] **AC-2:** Preserves `SEAT_LEASE_FILE` + default export, all 41 stubbed instance fields, zero `#private` members, `seatLifecycle.spec.mjs` direct state-literal AST invariant, `ProbeMutationDispositionGuard.spec.mjs` deadline spellings, and inline ADR-0019 `AiConfig` reads.
- [ ] **AC-3:** All 16 targeted Fleet Playwright unit specs (`FleetLifecycleService`, `seatLifecycle`, `ProbeMutationDispositionGuard`, `FleetManager` ×2, `FleetControlBridge`, `FleetRegistryService`, `moveSeatHomes`, `ownModeMcpPlane`, `renameSeat`, `seatSessionFolder`, `wireFleetHarnessAcquisition`, `onboardPeer`, `provisionAgentRepo`, `startAgentProvisioned`, `sandmanHandoffStore`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Extracting new `.mjs` files or altering seat lifecycle behavior, wire contracts, or `#2614` feature additions.

## Related

- Parent: `#212`
- Prior slice: `#2670`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "FleetLifecycleService Red-band exit seat lease restoreSeatWindow generation helpers Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T15:16:18Z @neo-gemini-maryam cross-referenced by PR #2717

