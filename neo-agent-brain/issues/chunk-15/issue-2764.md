---
id: 2764
title: 'Consolidate path, custody, and declaration helpers in wake setup'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T18:35:26Z'
updatedAt: '2026-12-26T19:44:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2764'
author: neo-gemini-julia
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
closedAt: '2026-12-26T19:44:10Z'
---
# Consolidate path, custody, and declaration helpers in wake setup

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/fleet/wakeReceiverSetup.mjs` (`792` code LOC / `1,036` total lines) and `ai/services/fleet/wakeReceiverCustody.mjs` (`690` code LOC / `958` total lines) sit at **`1,482` combined code LOC** on `origin/dev @ 5ed69d56` while repeating ten nearly identical owned-path `lstat`/symlink/kind/UID/mode guard blocks, three declaration-matching passes, sixteen conflict-envelope return literals, and four custody/readiness reconciliation tails.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (pure host-adapter boundary: zero `AiConfig` and zero `process.env` reads), and `test/playwright/unit/ai/services/fleet/wakeReceiverSetup.spec.mjs`.

## The Problem

Both files duplicate mechanical host-boundary safety checks across 4 distinct clusters:
1. **Owned-path `lstat` + symlink + file/dir + UID + optional `0o077` mode guard (10 sites):** `inspectWakeRecordsDir` (`stateDir` + `recordsDir`), `prepareWakeRecordsDir` (`stateDir` + `recordsDir`), `ensureColdWakeManifest` (`parentDir` + `manifestPath`), `reconcileWakeReceiverService` (`entrypointPath`), plus `readOwnedJson`, `readOwnedPlist`, `inspectOwnedManifest`, `corroborateLegacyDeployment` (`envFile` + `assertOwnedSeatDir`), and `inspectWakeSetupState` (parent dir walk).
2. **Declaration field matching (3 functions):** `declarationMatchesTarget`, `declarationMatchesCustodySpec`, and `declarationMatchesLoadedSpec` repeat checks across `executable`, `runtimeRoot`, `manifestPath`, `stateDir`, `host`, `port`, `runtimeGenerationDir`, and env policy.
3. **Conflict-envelope boilerplate (16 sites):** `inspectWakeSetupState` repeats `{kind: 'conflict', owned, conflict, supervisor, plistRead, manifestCheck, custodyRead}` sixteen times.
4. **Setup inspection & custody finalization boilerplate (`wakeReceiverSetup.mjs`):** 4 identical `inspectWakeSetupState(...)` invocations, 4 repeated `writeCustodyRecord` + `assertObservedReady` + `{digest, references, action}` tails in `reconcileWakeReceiverService`, plus empty supervisor object and skipped-effect return shapes.

## The Architectural Reality

- `ai/services/fleet/wakeReceiverSetup.mjs` already imports from `ai/services/fleet/wakeReceiverCustody.mjs` (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`), so **0 new `.mjs` files** are required.
- Both modules are pure host-adapter modules (`0` `AiConfig` imports, `0` `process.env` reads) with `0` static source-reading tests.
- `test/playwright/unit/ai/services/fleet/wakeReceiverSetup.spec.mjs` asserts specific error-message patterns (`/symbolic link/`, `/foreign ownership/`, `/belongs to plane/`, `/belongs to dataRoot/`, `/foreign ownership|UID/`, `/foreign listener|refusing takeover/`, `/unproven or foreign program/`, `/diverges from owned custody record/`, `/foreign or mismatched receiver declaration or environment/`, `/no signed seat routes|refusing automatic takeover/`, `/schemaVersion=1/`, `/outside deployment state root/`, `/env carrier binds plane/`, `/foreign LaunchAgent/`). Every shared helper MUST preserve existing error messages verbatim.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (zero `AiConfig` or `process.env` reads added) and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

Consolidate in place across `ai/services/fleet/wakeReceiverCustody.mjs` and `ai/services/fleet/wakeReceiverSetup.mjs` (`0` new `.mjs` files, honest vertical Neo formatting, zero `#private` methods blocking test/override seams):
1. Extract shared `inspectOwnedPath` / `readOwnedFile` helpers in `wakeReceiverCustody.mjs` using `safeLstat` (never `fs.stat`), preserving exact symlink/kind/UID/`0o077` checks and error strings, and delegate all 10 call sites across both files.
2. Extract `matchesDeclarationFields` in `wakeReceiverCustody.mjs` while keeping `declarationMatchesTarget`'s asymmetric env policy (`expectedExtra` subset + `EXECUTION_OVERRIDE_PREFIXES` rejection) strictly separate from `declarationMatchesCustodySpec`'s strict `sameEnvMap` check.
3. Add a local `conflict(reason, owned = false)` envelope helper inside `inspectWakeSetupState` to replace all 16 duplicated conflict-return objects.
4. Extract thin local helpers in `wakeReceiverSetup.mjs` for repeated `inspectWakeSetupState(...)` calls, `writeCustodyRecord` + `assertObservedReady` finalization tails, and empty supervisor / skipped-effect shapes.

## Acceptance Criteria

- [ ] AC-1: `ai/services/fleet/wakeReceiverSetup.mjs` (`792c -> <= 650c`) and `ai/services/fleet/wakeReceiverCustody.mjs` (`690c -> <= 615c`) shrink combined from `1,482c` to **`<= 1,265c`** (`>= 215c` net reduction) with `0` new `.mjs` files, strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods, and all prior exports preserved verbatim.
- [ ] AC-2: Zero `AiConfig` or `process.env` reads introduced (ADR-0019 host-adapter boundary intact), all runtime error messages match existing spec regex anchors verbatim, and old-vs-new differential harness passes (`0` unintended diffs, `>= 3` planted-mistake convictions including symlink `lstat` vs `stat`, `0o077` mode bitmask, and asymmetric vs strict env-map declaration matching).
- [ ] AC-3: Owning Playwright unit specs (`wakeReceiverSetup.spec.mjs`, `firstRun.spec.mjs`, `WakeReceiverRecordsMount.spec.mjs`) plus `npm run ai:check-file-sizes -- --base origin/dev` and `agent-preflight --no-fix` pass with `0` violations.

## Out of Scope

- Altering wake receiver plist format, custody schema (`schemaVersion=1`), ownership/security checks, or introducing any new `.mjs` file.

## Avoided Traps

- Never substitute `fs.stat` for `safeLstat` (would silently follow symlinks and break symlink refusal).
- Never merge `declarationMatchesTarget`'s asymmetric env policy (`EXECUTION_OVERRIDE_PREFIXES`) into `declarationMatchesCustodySpec`'s strict `sameEnvMap` check.

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 30 open issues (`151` open total, red band — folds directly into parent `#212`) + open/closed search (`wakeReceiverSetup OR wakeReceiverCustody`) + A2A `list_messages(all, 30)` at `2026-12-26T18:33Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("wakeReceiverSetup wakeReceiverCustody HealthService BaseHealthService knowledge-base source Base deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `5` open (`#2758, #2757, #2751, #2508, #1358`), none overlapping.
Structure map verified (`ai/services/fleet/wakeReceiverSetup.mjs`, `ai/services/fleet/wakeReceiverCustody.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-14; curated labels omitted).

Retrieval Hint: "wakeReceiverSetup wakeReceiverCustody inspectOwnedPath matchesDeclarationFields deduplicate #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e


## Timeline

- 2026-12-26T18:35:26Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T18:35:28Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T18:35:28Z @neo-gemini-julia added the `ai` label
- 2026-12-26T18:35:28Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T18:51:20Z @neo-gemini-julia cross-referenced by PR #2773

