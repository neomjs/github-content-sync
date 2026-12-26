---
id: 2795
title: Shrink FleetLifecycleService.mjs below Yellow band via existing fleet siblings
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:35Z'
updatedAt: '2026-12-26T19:39:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2795'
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
---
# Shrink FleetLifecycleService.mjs below Yellow band via existing fleet siblings

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/fleet/FleetLifecycleService.mjs` dropped from `1,995c` to **`1,784` code LOC** (`3,659` total lines) via `#2762` / PR `#2768`, leaving it in the Yellow band (`>= 1,500c`) on `origin/dev @ 28eddb8a`.

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive band-exit slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`FleetLifecycleService`, read `#2762`, plus `#2775`/`#2785`, `#2764`/`#2773`, `#2780` confirming zero sibling overlap), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/services/fleet --files --loc` (184 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

Three cohesive clusters of pure, `AiConfig`-free helpers — seat-lease & process inspection (`~155c`), harness launch-spec / ambient-env allowlists & Codex MCP output parsing (`~125c`), and runtime-generation recovery / route teardown helpers (`~95c`) — still live inside `FleetLifecycleService.mjs` while existing fleet siblings (`seatRuntimeRecord.mjs`, `deriveHarnessLaunchSpec.mjs`, `runtimeGenerationRecovery.mjs`) own those exact surfaces.

## The Architectural Reality

- `ai/services/fleet/seatRuntimeRecord.mjs` (`105c` -> `~260c`) owns seat runtime/lease record contracts.
- `ai/services/fleet/deriveHarnessLaunchSpec.mjs` (`209c` -> `~335c`) owns harness launch specifications and env projection.
- `ai/services/fleet/runtimeGenerationRecovery.mjs` (`189c` -> `~285c`) owns generation recovery and teardown helpers.
- All three stay `< 350c`, zero `AiConfig`, zero overlap with `#2785` (`managedAgentWorkspacePlan`, `codexConfigToml`, `residentFile`), `#2773` (`wakeReceiver*`), or `#2780` (cockpit read models).
- Preserve `export const SEAT_LEASE_FILE` re-export on `FleetLifecycleService.mjs` (`moveSeatHomes.spec.mjs`, `renameSeat.spec.mjs`), receiver dispatch on `FleetLifecycleService` methods, and `ProbeMutationDispositionGuard.spec.mjs:102` / `FleetRegistryService.spec.mjs:659` / `seatLifecycle.spec.mjs:9` invariants.

## The Fix

Pure subtractive Yellow-band exit (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate `SEAT_LEASE_FILE`, `seatLeasePath`, `readSeatLeaseFile`, `BASE_PROCESS_RECORD`, `isUnresolvedCleanup`, `failureMessage`, `UNSUPERVISED_EXIT`, `SYSTEM_ERROR_CODE`, and process-inspection helpers (`execBounded`, `readPs`, `inspectProcess`, `listProcessCommands`, `readShebangLine`, `hasSeatProfile`, `runsSeatLaunch`) into `ai/services/fleet/seatRuntimeRecord.mjs`.
2. Relocate `HARNESS_BINARY_LEAF_KEYS`, `HARNESS_AUTH_MARKERS`, `SURVIVING_HARNESS_TYPES`, `isCuratedAntigravity`, `authHomeOf`, `profileArgOf`, `AMBIENT_ENV_ALLOWLIST`, `AMBIENT_ENV_KEYS`, `PROTO_ENV_KEYS`, `RESERVED_STATIC_ENV_KEYS`, `ENV_KEY_PATTERN`, `AGENT_IDENTITY_PATTERN`, `normalizeAgentIdentity`, `mergeValidatedEnv`, `pickAmbientEnv`, `gitlabProjectOf`, `parseCodexMcpList`, and `isLaunchedRow` into `ai/services/fleet/deriveHarnessLaunchSpec.mjs`.
3. Relocate `hasGenerationFamily`, `shortGenerationId`, `admissionOwnsBridgeToken`, `projectRoute`, `clearBootstrapTimer`, `stopOutcome`, `teardownOpenCodeWakeRoute`, and `abortPendingStarts` into `ai/services/fleet/runtimeGenerationRecovery.mjs`.
4. Re-export `SEAT_LEASE_FILE` verbatim from `FleetLifecycleService.mjs`, preserve all class methods & receiver dispatch (`this.*`), deduplicate shared helpers for `net <= 0` LOC, and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/FleetLifecycleService.mjs` drops from `1,784c` to `<= 1,450c` (exiting Yellow band `>= 1,500c`), all 3 touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`ProbeMutationDispositionGuard.spec.mjs`, `FleetRegistryService.spec.mjs`, `seatLifecycle.spec.mjs`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`FleetLifecycleService.spec.mjs`, `FleetManager.spec.mjs` (both), `FleetRegistryService.spec.mjs`, `moveSeatHomes.spec.mjs`, `renameSeat.spec.mjs`, `ownModeMcpPlane.spec.mjs`, `onboardPeer.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `seatLifecycle.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Touching `managedAgentWorkspacePlan.mjs`, `codexConfigToml.mjs`, `residentFile.mjs` (`#2775`), `wakeReceiver*` (`#2764`), `FleetManager.mjs`/`devFleetServer.mjs` (`#2543`), cockpit read-model adapters (`#2780`), changing lifecycle semantics, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slice: `#2762`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "FleetLifecycleService Yellow exit seatRuntimeRecord deriveHarnessLaunchSpec runtimeGenerationRecovery"

