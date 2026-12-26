---
id: 2670
title: 'Deduplicate FleetLifecycleService.mjs process records, env pickers, and teardown seams'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:24:00Z'
updatedAt: '2026-12-26T13:58:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2670'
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
closedAt: '2026-12-26T13:58:39Z'
---
# Deduplicate FleetLifecycleService.mjs process records, env pickers, and teardown seams

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/fleet/FleetLifecycleService.mjs` at `2,384` code LOC (`1,511` doc LOC, `red` band `>= 2,000`).

## The Problem
`FleetLifecycleService.mjs` repeats full process-record object shapes across lifecycle transitions, repeats `AMBIENT_ENV_ALLOWLIST` filtering loops (`4×`), duplicates capability/Codex exec wrappers, carries 6 redundant `@private` zero-external-caller seam getters, repeats Antigravity start cleanup/binding-error blocks, duplicates OpenCode wake-route teardown and pending-start aborts, duplicates runtime-pin matching, and leaves an unused `deriveNodeRuntimeEnv` import.

## The Architectural Reality
In-place deduplication inside `ai/services/fleet/FleetLifecycleService.mjs` (verified via `npm run ai:structure-map -- --root ai/services --files --loc`) removes `~185` code LOC (`~2,199` code LOC) with zero new files and net `<= 0` LOC, while leaving `L2925-3066` (window-capture/restore seams) completely untouched so parked `#2614` stays conflict-free.

Critical invariants to preserve verbatim:
- Exports: `SEAT_LEASE_FILE` + `export default Neo.setupClass(FleetLifecycleService)`.
- **ZERO `#private` fields or methods allowed** — multiple test suites wrap the singleton via `Object.create(FleetLifecycleService)`.
- Literal/AST source-anchor tests: `seatLifecycle.spec.mjs` (inline `ObjectExpression` + literal `state` values covering exact set `{'running','stopping','stopped','failed','unavailable'}` with count `> 5`), `ProbeMutationDispositionGuard.spec.mjs` (`new AbortController()` + `AbortSignal.timeout()`), `FleetRegistryService.spec.mjs` (no forbidden transport tokens), and error-message prefixes (`FleetLifecycleService.start`, `FleetLifecycleService.assertRemoteMcpCapability`, `FleetLifecycleService.resolveAntigravityStartContext`).
- ADR-0019 inline `AiConfig.*` / child `*Config` reads (zero `?.`, never hoist).

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/fleet/FleetLifecycleService.mjs` (zero new files; leaving `L2925-3066` untouched for `#2614`), ratcheting `.github/file-size-baseline.json`:
1. Extract frozen `BASE_PROCESS_RECORD` (spread with inline literal `state`) and `projectRoute`, `pickAmbientEnv`, `hasExactKeys`, `matchesRuntimePin`, `failureMessage`, and `AGENT_IDENTITY_PATTERN`.
2. Unify `execForCapability` / `execForPreparedCodexInspection`; inline 6 redundant zero-caller `@private` getters (preserving `getRegistry`, `getSpawnFn`, `getLaunchAdmission`, `getInstanceRoot`, `getHarnessGenerationStore`, `getHarnessGenerationRoot`).
3. Extract local/private `tryCleanup`, `bindingError`, `teardownOpenCodeWakeRoute`, and `abortPendingStarts`; remove unused `deriveNodeRuntimeEnv` import.

## Acceptance Criteria
- [ ] `ai/services/fleet/FleetLifecycleService.mjs` shrinks by `>= 150` code LOC, `.github/file-size-baseline.json` ratchets cleanly, `L2925-3066` remains untouched for `#2614`, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] Zero `#private` members introduced; all exports, AST/source-anchor tests (`seatLifecycle`, `ProbeMutationDispositionGuard`, `FleetRegistryService`), error prefixes, and ADR-0019 inline config reads remain intact.
- [ ] All 16 targeted Fleet/Orchestrator Playwright unit specs and all Brain lint gates pass with zero violations.

## Out of Scope
- Extracting collaborator modules or touching window-capture/restore seams owned by `#2614`.

## Related
Parent: `#212` · Preserves clean merge boundary with `#2614`.

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`FleetLifecycleService`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/fleet/FleetLifecycleService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "FleetLifecycleService.mjs deduplicate process records env pickers Red shrink #212"

## Timeline

- 2026-12-26T13:37:33Z @neo-gemini-maryam cross-referenced by PR #2680
- 2026-12-26T15:16:18Z @neo-gemini-maryam cross-referenced by PR #2717

