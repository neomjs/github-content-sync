---
id: 2789
title: Consolidate KB polling daemon base and WAL drain daemon harness
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T19:32:16Z'
updatedAt: '2026-12-26T22:03:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2789'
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
closedAt: '2026-12-26T22:03:27Z'
---
# Consolidate KB polling daemon base and WAL drain daemon harness

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), ten background daemon and service modules (`ai/daemons/kb-{gc,reconciliation,alerting}/{daemon,Kb*Service}.mjs` and `ai/daemons/{embed,message}/{daemon,drainCycle}.mjs`) alongside the two existing shared daemon leaves (`ai/daemons/shared/{daemonSingleton,drainDisposition}.mjs`) total **`1,556` code LOC** (`3,422` total lines) on `origin/dev @ 96b38598` while repeating five daemon lifecycle, Chroma tenant-fetch, daily log-rotation, and scheduled WAL drain-loop clusters (`455c / 943t` gross).

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (`aiConfig.knowledgeBase` stays read inline on live leaves; `AiConfig.validateRequiredEnv` stays at daemon entrypoints; shared logger/loop helpers stay 100% config-free via lazy `getDataDir` callback).

Pre-Flight (structural fast-path): authoring `ai/daemons/shared/BaseKbPollingDaemon.mjs` extends `ai/daemons/shared/` (the canonical shared cross-daemon layer verified via `ai:structure-map`, matching the PascalCase Neo `Base` abstract superclass convention of `ai/mcp/server/shared/services/BaseHealthService.mjs` and `ai/mcp/server/BaseServer.mjs`) alongside extending existing `ai/daemons/shared/daemonSingleton.mjs` and `ai/daemons/shared/drainDisposition.mjs`; no novel directory choice.

## The Problem

Five cross-daemon duplication clusters (`455c / 943t` gross) inflate the 10 KB and WAL daemon files:
1. **Identical poll-loop daemon lifecycle (`119c / 345t`):** `isPolling`, `pollHandle`, `pollIntervalMs`, `start()`, `stop()`, `scheduleNext()`, and `getKbConfig()` across `KbGarbageCollectionService.mjs`, `KbReconciliationService.mjs`, and `KbAlertingService.mjs`.
2. **Byte-for-byte identical tenant & batched Chroma-row fetch (`68c / 153t`):** `fetchTenants()`, `getCollection()`, and `fetchTenantRows()` across `KbGarbageCollectionService.mjs` and `KbReconciliationService.mjs`.
3. **Verbatim KB daemon boot wrappers (`57c / 78t`):** `cleanShutdown`, `SIGTERM`/`SIGINT` wiring, and `assertConfigFresh(...).then(...).catch(...)` across `kb-gc/daemon.mjs`, `kb-reconciliation/daemon.mjs`, and `kb-alerting/daemon.mjs`.
4. **Identical daily-rotating log / PID / data-dir management (`121c / 220t`):** `getDaemonDataDir`, `ensureDaemonDataDir`, `getLogFile`, `getPidFile`, `rotateLogIfNewDay`, `pruneOldLogs`, `writeLog` across `embed/daemon.mjs` and `message/daemon.mjs`.
5. **Identical scheduled WAL drain-loop scheduler (`87c / 137t`):** `stopped`, `timer`, `createDrainDispositionTracker`, `try/catch` + `recordCycle`/`recordFailure`, `setTimeout(tick, pollIntervalMs)`, `stop()`, `getDisposition` across `embed/drainCycle.mjs` and `message/drainCycle.mjs`.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/daemons/shared --files --loc` and `--root ai/daemons --files --loc`): `ai/daemons/shared/` owns cross-daemon shared primitives (`daemonExit.mjs`, `daemonSingleton.mjs`, `drainDisposition.mjs`, `fileLease.mjs`, `lifecycleGuard.mjs`); none of the 12 touched files sits in `.github/file-size-baseline.json`, and `ai/daemons/orchestrator/**` is excluded cleanly to stay clear of `#2760`.
- **Three static/regex test guards verified and MUST be preserved verbatim:**
  1. `test/playwright/unit/ai/daemons/shared/daemonExit.spec.mjs`: both `embed/daemon.mjs` and `message/daemon.mjs` must keep direct imports from `'../shared/daemonSingleton.mjs'` and direct calls to `enforceDaemonSingleton` and `installDaemonExitHandlers` without `process.exit()` or `process.on('(SIGINT|SIGTERM|uncaughtException)')`.
  2. `test/playwright/unit/ai/daemons/orchestrator/Orchestrator.invariants.spec.mjs`: `isPolling`, `pollHandle`, and `pollIntervalMs` MUST remain plain non-`_` config keys (never hookless reactive `_` suffixes).
  3. `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs`: `ai/daemons/kb-alerting/daemon.mjs` MUST preserve its `@see ai/daemons/orchestrator/daemon.mjs` JSDoc line.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Create `ai/daemons/shared/BaseKbPollingDaemon.mjs` (`~90c`, `BaseKbPollingDaemon extends Base`, zero `#private`, full JSDoc) owning plain `isPolling`, `pollHandle`, `pollIntervalMs`, `start()`, `stop()`, `scheduleNext()`, `getKbConfig()` (inline `aiConfig.knowledgeBase`), `fetchTenants()`, `getCollection()` (lazy-importing `ChromaManager` so `KbAlertingService` adds zero eager Chroma dependency), `fetchTenantRows()`, and pure `runKbDaemonEntry({service, serviceName, findings, serverPath, logger})`.
2. Extend existing `ai/daemons/shared/daemonSingleton.mjs` (`+~52c`) with config-free `createDaemonDailyLogger({getDataDir, filePrefix, logPrefix, retentionDays = 30})`, keeping `getDataDir` lazily invoked per call (ADR-0019 compliant).
3. Extend existing `ai/daemons/shared/drainDisposition.mjs` (`+~32c`) with config-free `startScheduledDrainLoop({getPollIntervalMs, runTick, log, errorPrefix, now, onSuccess})`.
4. Refactor the 3 KB services, 3 KB `daemon.mjs` entrypoints (preserving entrypoint `AiConfig.validateRequiredEnv` and `kb-alerting/daemon.mjs`'s `@see ai/daemons/orchestrator/daemon.mjs`), 2 WAL `daemon.mjs` entrypoints (preserving `daemonExit.spec.mjs` guards), and 2 WAL `drainCycle.mjs` modules to delegate to these primitives with 100% export parity.
5. Verify parity via an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions) and all 11 owning Playwright specs.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `BaseKbPollingDaemon.mjs` + all 12 existing touched files shrinks from `1,556c` to **`<= 1,375c`** (`>= 181c` net code LOC deleted including additions), strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods, full JSDoc, ADR-0019 clean (`0` `AiConfig` imports in `daemonSingleton.mjs`/`drainDisposition.mjs`, inline live-leaf `aiConfig.knowledgeBase`, entrypoint `validateRequiredEnv`), zero `.github/file-size-baseline.json` edits, and all 3 static/regex test guards + exports preserved verbatim.
- [ ] AC-2: Exact behavioral parity verified by an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted mistakes convicted: unconditional `scheduleNext()` arming a timer after `stop()` during in-flight `pulse()`, off-by-one pagination exit in `fetchTenantRows()`, and eager `getDataDir()` caching in `createDaemonDailyLogger`).
- [ ] AC-3: All 11 owning Playwright unit specs (`KbGarbageCollectionService`, `KbReconciliationService`, `KbAlertingService`, `embed/drainCycle`, `message/drainCycle`, `daemonSingleton`, `daemonExit`, `drainDisposition`, `Orchestrator.invariants`, `HostEdgePosture`, `kbReconciliationEngine`), `npm run ai:check-file-sizes -- --base origin/dev`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Touching `ai/daemons/orchestrator/**` (`#2760`), WAL segment stores (`*WalStore.mjs`), or changing polling schedules / alert / GC semantics.

## Avoided Traps

- Never omit `if (!this.isPolling) return;` in `BaseKbPollingDaemon#scheduleNext` (in-flight `pulse()` + `stop()` race).
- Never eagerly import `ChromaManager` at top level of `BaseKbPollingDaemon.mjs` (keeps `KbAlertingService` free of eager Chroma loading).
- Never cache `getDataDir()` once at `createDaemonDailyLogger` construction (violates ADR-0019 live-leaf reads and breaks runtime/test overrides).
- Never remove `@see ai/daemons/orchestrator/daemon.mjs` from `kb-alerting/daemon.mjs` or hide `enforceDaemonSingleton`/`installDaemonExitHandlers` behind a wrapper in `embed/daemon.mjs` / `message/daemon.mjs`.

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 20 open issues (`155` open total, red band — folds directly into parent `#212`) + open/closed search (`KbGarbageCollectionService OR KbReconciliationService OR KbAlertingService OR BaseKbPollingDaemon`) + A2A `list_messages(all, 30)` at `2026-12-26T19:29Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("KbGarbageCollectionService KbReconciliationService KbAlertingService drainCycle daemonSingleton deduplicate")` (`5` results) + `ask_knowledge_base(type="ticket")`; no prior exclusion.
Own-assignment sweep: `7` open (`#2780, #2779, #2778, #2765, #2764, #2508, #1358`), zero overlap.
Structure map verified (`ai/daemons/shared/`, `ai/daemons/`).
Ownership: self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-16; curated labels omitted).

Retrieval Hint: "BaseKbPollingDaemon KbGarbageCollectionService KbReconciliationService KbAlertingService createDaemonDailyLogger startScheduledDrainLoop #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

## Timeline

- 2026-12-26T19:32:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T19:32:18Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T19:32:18Z @neo-gemini-julia added the `ai` label
- 2026-12-26T19:32:18Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T20:03:55Z @neo-gemini-julia cross-referenced by PR #2798
- 2026-12-26T21:21:30Z @neo-gemini-julia referenced in commit `56e537b` - "chore(daemons): consolidate KB polling daemons and WAL daemon harness into shared base (#2789)"
- 2026-12-26T21:21:30Z @neo-gemini-julia referenced in commit `f7e9ca0` - "fix(daemons): replace dynamic consoleRef bracket call in writeLog for lint-script-plane (#2789)"
- 2026-12-26T21:52:08Z @neo-gemini-julia referenced in commit `08d7902` - "fix(daemons): drop unused helper seams, narrow message drain handle, and declare BaseKbPollingDaemon configs (#2789)"
- 2026-12-26T22:03:27Z @tobiu referenced in commit `91d1cf3` - "chore(daemons): consolidate KB polling daemons and WAL daemon harness into shared base (#2789) (#2798)

* chore(daemons): consolidate KB polling daemons and WAL daemon harness into shared base (#2789)

* fix(daemons): replace dynamic consoleRef bracket call in writeLog for lint-script-plane (#2789)

* fix(daemons): drop unused helper seams, narrow message drain handle, and declare BaseKbPollingDaemon configs (#2789)"
- 2026-12-26T22:03:28Z @tobiu closed this issue

