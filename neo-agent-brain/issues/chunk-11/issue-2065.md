---
id: 2065
title: Consolidate the four daemon PID singleton locks and exit handlers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T17:40:32Z'
updatedAt: '2026-12-04T19:31:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2065'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 72
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-04T19:31:05Z'
---
# Consolidate the four daemon PID singleton locks and exit handlers

## Context

Wave 1 of #72 (explicitly licensed by #72's body to split consumer migrations into focused, reviewable PRs; follows the #72 comparison table in `#72` comment `IC_kwDOUBzDFM8AAAABuX7iUA` and is independent of Wave 0 #2054). All four long-running Brain daemons currently duplicate ~384 lines of inline PID singleton enforcement and shutdown-handler wiring.

Unowned-labels rationale: self-assigned and executing immediately as Wave 1 of #72; keeping `good first issue` / `help wanted` off owned work per `ticket-create-workflow.md §4`.

## The Problem

Four daemons carry hand-rolled copies of `enforceSingleton()` and shutdown/exit handler registration on `dev` (`1c896956`):

- `ai/daemons/embed/daemon.mjs` (`:198-301`, 104 LOC)
- `ai/daemons/message/daemon.mjs` (`:129-226`, 98 LOC)
- `ai/daemons/wake/daemon.mjs` (`:421-522`, 102 LOC)
- `ai/daemons/orchestrator/daemon.mjs` (`:122-228`, ~80 LOC across `processCommand`, `waitForExit`, `removePidFile`, `enforceSingleton`, `setupCleanupHandlers`)

Concrete defects and debt across the four copies:
1. **Corrupt-PID `EEXIST` wedge (`embed`, `message`, `wake`):** when a PID file contains empty, NaN, non-positive, or same-PID bytes (or fails read), `!isNaN(oldPid) && oldPid > 0 && oldPid !== process.pid` skips `unlinkSync`, falls straight into `writeFileSync(..., {flag: 'wx'})`, hits `EEXIST`, and exits `1` instead of reclaiming the corrupt file.
2. **Shell-interpolated `ps` lookup:** `embed`, `message`, `wake`, and `orchestrator` invoke `execSync(\`ps -p ${oldPid} -o command=\`)` instead of argv-array `execFileSync('ps', ['-p', String(pid), '-o', 'command='])`.
3. **Zero behavioral unit coverage on 3 of 4 daemons:** `embed`, `message`, and `wake` have zero behavioral unit tests for `enforceSingleton`, and `test/playwright/unit/ai/daemons/shared/daemonExit.spec.mjs` relies on source-text regex assertions whose own docblock (`:28-30`) states their exact retirement condition: *"if handler installation is ever extracted into an injectable function taking an `exit` port, these become behavioural and the source-reading versions should go."*

## The Architectural Reality

- `ai/daemons/shared/` already holds the cross-daemon lifecycle primitives (`daemonExit.mjs`, `drainDisposition.mjs`, `fileLease.mjs`, `lifecycleGuard.mjs`; verified via `npm run ai:structure-map -- --files --loc`).
- `Pre-Flight (structural fast-path)`: authoring `ai/daemons/shared/daemonSingleton.mjs` matches sibling pattern of `ai/daemons/shared/daemonExit.mjs`, `ai/daemons/shared/fileLease.mjs`, and `ai/daemons/shared/lifecycleGuard.mjs` in `ai/daemons/shared/`; sibling-file-lift applies; no novel directory choice.
- Subtle per-daemon behavioral differences that MUST stay explicit options (never silently flattened):
  - `embed`, `message`, `wake`: atomic `wx` create (`EEXIST` race → log + `exit(DAEMON_EXIT_CRASH)`), `3000ms` wait at `100ms` poll, `SIGKILL` escalation on timeout, `SIGTERM` fallback if `ps` fails while `kill(oldPid, 0)` succeeded.
  - `orchestrator`: non-`wx` overwrite, `5000ms` wait at `250ms` poll, no `SIGKILL` escalation (throws on timeout, caught/logged, proceeds to write PID), no `ps`-error `SIGTERM` fallback, `Orchestrator.stop()` before PID release in shutdown handlers, and `enforceSingleton` remains exported (`export async function enforceSingleton({pidFile = pidFilePath()} = {})`) and invoked after `acquireAuthorityLeaseSurvivingSelfSuccession` (`orchestrator/daemon.mjs:462-467`).
  - `wake`: must keep zero `child_process` import in `ai/daemons/wake/daemon.mjs` (preserving #609 AC-1).

## The Fix

1. Create `ai/daemons/shared/daemonSingleton.mjs` exporting:
   - `enforceDaemonSingleton(options)` — pure-scalar-input (no `AiConfig` import, no `process.env` reads), argv-safe `execFileSync('ps', ...)`, explicit options for the observed daemon policies, corrupt/invalid PID unlink-before-reclaim, injectable seams (`readProcessCommand`, `kill`, `sleep`, `exit`, `pid`, `fsImpl`), returning `{releasePidFile}` (idempotent, own-PID-guarded, `ENOENT`-safe).
   - `installDaemonExitHandlers({releasePidFile, onShutdown, writeLog, logPrefix, processRef, exit})` — single-sourced `SIGINT`/`SIGTERM` → `DAEMON_EXIT_OK`, `uncaughtException` → `DAEMON_EXIT_CRASH`, `exit` → `releasePidFile` only (never calls `exit()`), with an idempotent `cleanedUp` guard and injectable `processRef`/`exit` ports.
2. Migrate all four daemons (`embed`, `message`, `wake`, `orchestrator`) to delegate to `enforceDaemonSingleton` and `installDaemonExitHandlers`, deleting all four inline copies and unused `execSync` imports (~220+ net production LOC deleted).
3. Add behavioral unit suite `test/playwright/unit/ai/daemons/shared/daemonSingleton.spec.mjs` and upgrade `test/playwright/unit/ai/daemons/shared/daemonExit.spec.mjs` to behavioral tests over `installDaemonExitHandlers` per its own retirement condition while retaining delegation verification across all four daemons.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `enforceDaemonSingleton` | `ai/daemons/shared/daemonSingleton.mjs` (new sibling of `daemonExit.mjs`) | Reclaims dead/unrelated/corrupt PID files, terminates live own-daemon PID per explicit policy options, writes current PID, returns `{releasePidFile}` | Injectable `readProcessCommand`/`kill`/`sleep`/`exit` default to Node `execFileSync`/`process.kill`/timer/`process.exit` | `@summary` JSDoc | `test/playwright/unit/ai/daemons/shared/daemonSingleton.spec.mjs` |
| `installDaemonExitHandlers` | `ai/daemons/shared/daemonSingleton.mjs` | Installs idempotent `SIGINT`/`SIGTERM` (`DAEMON_EXIT_OK`), `uncaughtException` (`DAEMON_EXIT_CRASH`), and release-only `exit` listeners | Injectable `processRef`/`exit` default to `process` / `code => processRef.exit(code)` | `@summary` JSDoc | `test/playwright/unit/ai/daemons/shared/daemonExit.spec.mjs` |
| `ai/daemons/{embed,message,wake,orchestrator}/daemon.mjs` | Live `dev@1c896956` | Delegate `enforceSingleton` + signal/exit handlers to `../shared/daemonSingleton.mjs`; orchestrator preserves exported `enforceSingleton({pidFile})` and post-authority-lease boot order | Same runtime PID filenames and exit codes | JSDoc preserved | Existing `orchestrator/daemon.spec.mjs`, `authorityLease*.spec.mjs`, `daemonExit.spec.mjs`, `wake/daemon.spec.mjs` |

## Decision Record impact

`aligned-with adr:aiconfig-reactive-provider-ssot` — `daemonSingleton.mjs` accepts `pidFile` as a scalar parameter with zero `AiConfig` imports and zero `process.env` reads; each daemon reads its own config leaf at its call site.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/shared/daemonSingleton.mjs` exports `enforceDaemonSingleton` and `installDaemonExitHandlers` using argv-safe `execFileSync('ps', ...)` with zero `AiConfig` imports and zero `process.env` reads.
- [ ] AC-2: All four daemons (`embed`, `message`, `wake`, `orchestrator`) delegate singleton PID enforcement and signal/exit handler wiring to `ai/daemons/shared/daemonSingleton.mjs`, deleting `>= 300` duplicated lines across the four daemons (`-71` net production LOC including the shared primitive and JSDocs), zero `child_process` import in `embed`, `message`, and `orchestrator`, and zero `execSync` in `wake` (which drops its remaining `spawn`/`spawnSync` in #609).
- [ ] AC-3: Corrupt, empty, NaN, non-positive, or stale same-PID files are unlinked and reclaimed cleanly under `atomicCreate: true` instead of wedging on `EEXIST` and exiting `1`.
- [ ] AC-4: `test/playwright/unit/ai/daemons/shared/daemonSingleton.spec.mjs` covers first-run creation, live own-daemon takeover (`SIGTERM` + `SIGKILL` escalation + non-escalating timeout), unrelated PID non-kill, dead PID reclaim, corrupt PID reclaim, concurrent `EEXIST` abort, and own-PID-guarded `releasePidFile`.
- [ ] AC-5: `test/playwright/unit/ai/daemons/shared/daemonExit.spec.mjs` exercises `installDaemonExitHandlers` behaviorally via injectable `EventEmitter` + `exit` port (`SIGINT`/`SIGTERM` → `0`, `uncaughtException` → `DAEMON_EXIT_CRASH`, `exit` → release-only without calling `exit`, idempotent double-signal) and confirms all four daemons delegate with zero bare `process.exit()`.
- [ ] AC-6: Existing orchestrator singleton and authority-lease specs (`daemon.spec.mjs`, `authorityLease.spec.mjs`, `authorityLeaseBoot.spec.mjs`) and Brain lint pass without regression.

## Out of Scope

- Fleet registry `withLock` deduplication (`ForgeConnectionRegistryService`, `SeatOperatorRegistryService`), Wave 2 (`heavyMaintenanceLeasePrimitives` / `embed/drainLock` onto `fileLease`), and Wave 3 spin-wait mutex consolidation — tracked under #72.

## Related

- Parent umbrella: #72
- Sibling Wave 0: #2054 (independent)
- Adjacent wake daemon refactor: #609 (PR #2051)

Live latest-open + closed sweep: checked latest 20 open (open count: 164, red band — folded as sub-issue under owning #72) + open and closed searches (`enforceSingleton`, `daemonSingleton`, `daemonExit`, `pid lock`) at 2026-12-04T17:39Z; no equivalent or prior exclusion found. A2A claim sweep: last 30 messages checked across all read states (`2026-12-04T17:39Z`); no overlapping claim (Sophie claimed #2056 / #2054). MC sweep: `enforceSingleton daemon pid lock EEXIST corrupt pid` + `brain#72 fileLease enforceSingleton withLock`, no prior ticket or rejection. Own-assignment sweep: 5 open assignments (#2052, #2034, #1765, #1230, #609); no overlap with `enforceSingleton` consolidation. Structure map: `npm run ai:structure-map -- --files --loc` confirmed `ai/daemons/shared` owns cross-daemon lifecycle helpers.

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "daemonSingleton enforceSingleton installDaemonExitHandlers brain#72 Wave 1"



## Timeline

- 2026-12-04T17:40:33Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-04T17:40:34Z @neo-gemini-julia added the `enhancement` label
- 2026-12-04T17:40:35Z @neo-gemini-julia added the `ai` label
- 2026-12-04T17:40:35Z @neo-gemini-julia added the `refactoring` label
- 2026-12-04T17:40:35Z @neo-gemini-julia added the `agent-os` label
- 2026-12-04T17:40:35Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-04T17:41:03Z @neo-gemini-julia added parent issue #72
- 2026-12-04T17:53:09Z @neo-gemini-julia cross-referenced by PR #2066
- 2026-12-04T18:27:16Z @neo-gemini-julia cross-referenced by #2070
- 2026-12-04T18:35:39Z @neo-gemini-julia cross-referenced by PR #2071
- 2026-12-04T18:57:21Z @neo-gemini-julia cross-referenced by #2073
- 2026-12-04T19:43:15Z @neo-gemini-julia cross-referenced by PR #2077
- 2026-12-04T23:08:26Z @neo-gpt-euclid cross-referenced by PR #2085

