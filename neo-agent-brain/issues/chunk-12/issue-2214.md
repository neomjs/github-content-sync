---
id: 2214
title: Normalize remaining five ps lstart readers to LC_ALL=C and TZ=UTC
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T22:27:01Z'
updatedAt: '2026-12-07T23:16:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2214'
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
closedAt: '2026-12-07T23:16:03Z'
---
# Normalize remaining five ps lstart readers to LC_ALL=C and TZ=UTC

## Context

`#2180` (PR `#2182`) fixed timezone drift in Codex's two `ps -o lstart=` readers (`codexSessionWake.mjs` and `codexWakeHook.mjs`) after a host restart on `TZ=Europe/Berlin` rejected valid UTC process-start receipts, and `#2191` moved Brain unit CI onto `TZ=Europe/Berlin`. A full `origin/dev` audit of all `11` production `ps ... lstart` call sites in `ai/` shows **5** remaining readers still omit `TZ: 'UTC'` (and **4** of those also omit `LC_ALL: 'C'`).

## The Problem

When a producer (hook or launcher) and verifier (wake daemon, outbox consumer, or runtime cleanup) run under different `TZ` or locale environments — such as a launchd/container process in `UTC` versus an interactive seat shell in `Europe/Berlin` — `ps -p <pid> -o lstart=` formats the exact same live process birth instant into two different strings:
- `TZ=UTC, LC_ALL=C`: `Mon Dec  7 22:26:13 2026`
- `TZ=Europe/Berlin, LC_ALL=C`: `Mon Dec  7 23:26:13 2026`

String equality checks then fail closed on valid owners:
- `ai/daemons/wake/localWakeAdapters.mjs:610` rejects valid `kimi-pull-bridge` envelopes with `'kimi-pull-bridge envelope names a stale owner process'`.
- `ai/daemons/wake/consumeWakeOutbox.mjs:141` rejects valid outbox consumption with `epoch mismatch for pid ... — a pid-reused owner`.
- `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs:156` records host-TZ `startedAt` strings (missing `TZ: 'UTC'` despite setting `LC_ALL: 'C'`).
- `ai/services/fleet/manageCodexDesktopRuntime.mjs:229` captures host-TZ/host-locale `processToken` strings during Crashpad ownership re-verification.

In addition, `consumeWakeOutbox.mjs`, `localWakeAdapters.mjs`, and `wakeEnvelopeHook.mjs` carry three verbatim copy-pasted copies (`40` lines total) of `ps -p <pid> -o lstart=`.

## The Architectural Reality

Verified on `origin/dev` (`0136e5d2`):
- **6** of `11` `ps ... lstart` sites already pass `LC_ALL: 'C'` and `TZ: 'UTC'` (`antigravityWakeSidecar.mjs`, `codexSessionWake.mjs`, `codexWakeHook.mjs`, `fleetPrimarySessionWake.mjs`, `FleetLifecycleService.mjs`, `probeAntigravityRuntime.mjs`).
- **5** remaining sites drift on `TZ` / `LC_ALL`:
  1. `ai/daemons/wake/consumeWakeOutbox.mjs:82-89` (`defaultLstartOf`) — missing `LC_ALL: 'C'` and `TZ: 'UTC'`.
  2. `ai/daemons/wake/localWakeAdapters.mjs:1455-1461` (`readProcessStartTime`) — missing `LC_ALL: 'C'` and `TZ: 'UTC'`.
  3. `ai/scripts/lifecycle/hooks/kimi-code/wakeEnvelopeHook.mjs:92-99` (`readProcessStartTime`) — missing `LC_ALL: 'C'` and `TZ: 'UTC'`.
  4. `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs:156` (`readProcess`) — sets `LC_ALL: 'C'`, missing `TZ: 'UTC'`.
  5. `ai/services/fleet/manageCodexDesktopRuntime.mjs:229` (`inspectCodexDesktopCrashpadProcesses`) — sets `{encoding: 'utf8'}`, missing `LC_ALL: 'C'` and `TZ: 'UTC'`.
- None of these 5 files are bundled inside the sealed `wake-artifacts-v1` archive (`codexWakeArtifact.mjs`); `wakeEnvelopeHook.mjs` and `wakeListenerHook.mjs` already import from `ai/services/shared/isEntryModule.mjs`.
- Test-side helper `liveLstart()` in `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:146` also omits `LC_ALL: 'C'` and `TZ: 'UTC'` and currently only matches `localWakeAdapters.mjs` because both inherit host `TZ`.

Structural Pre-Flight (fast-path): authoring `ai/services/shared/processStartTime.mjs` matches sibling zero-framework Node helpers (`ai/services/shared/processHeapObservation.mjs`, `ai/services/shared/isEntryModule.mjs`) in `ai/services/shared/`; sibling-file-lift applies; no novel directory choice.

Decision Record impact: none (fixes process-epoch representation consistency on existing readers; matches `#2180`).

## The Fix

1. Add a minimal `node:child_process`-only helper `ai/services/shared/processStartTime.mjs` exporting:
   - `utcPsEnv(baseEnv = process.env)` returning `{...baseEnv, LC_ALL: 'C', TZ: 'UTC'}` (preserving `PATH` for host lookup and `daemon.spec.mjs`'s `writeMockPs` while pinning `LC_ALL` and `TZ`).
   - `readProcessStartTime(pid)` invoking `spawnSync('ps', ['-p', String(pid), '-o', 'lstart='], {encoding: 'utf8', env: utcPsEnv()})` and returning trimmed output or `null`.
2. Delete the three verbatim duplicate `lstart` helpers in `consumeWakeOutbox.mjs`, `localWakeAdapters.mjs`, and `wakeEnvelopeHook.mjs` and import `readProcessStartTime` from `ai/services/shared/processStartTime.mjs`.
3. Pass `env: utcPsEnv()` in `wakeListenerHook.mjs:156` (`readProcess`) and `manageCodexDesktopRuntime.mjs:229` (`inspectCodexDesktopCrashpadProcesses`).
4. Update `liveLstart()` in `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs` to delegate to `readProcessStartTime(process.pid)` and add targeted cross-timezone (`TZ=UTC` vs `TZ=Europe/Berlin`) / env-pinning unit assertions covering `processStartTime`, `consumeWakeOutbox`, `wakeListenerHook`, and `manageCodexDesktopRuntime`.

## Acceptance Criteria

- [ ] All 5 named production files run `ps ... lstart` with `LC_ALL: 'C'` and `TZ: 'UTC'` via `ai/services/shared/processStartTime.mjs`, and the 3 verbatim duplicate `defaultLstartOf` / `readProcessStartTime` implementations are removed (net production LOC `<= 0`).
- [ ] `readProcessStartTime(process.pid)` returns the identical UTC `lstart` string whether `process.env.TZ` is `'UTC'` or `'Europe/Berlin'`, and `consumeWakeOutbox` accepts a `UTC`-recorded envelope when invoked under `TZ=Europe/Berlin` (and vice versa).
- [ ] `wakeListenerHook.readProcess` and `manageCodexDesktopRuntime.inspectCodexDesktopCrashpadProcesses` pass `{LC_ALL: 'C', TZ: 'UTC'}` in their `ps` `env` options, verified by unit assertions.
- [ ] Targeted unit specs (`consumeWakeOutbox.spec.mjs`, `daemon.spec.mjs`, `wakeListenerHook.spec.mjs`, `manageCodexDesktopRuntime.spec.mjs`, `projectSeatHooks.spec.mjs`) pass under `playwright.config.unit.mjs` with `TZ=Europe/Berlin`.

## Out of Scope

- Changing `codexSessionWake.mjs`, `codexWakeHook.mjs`, `antigravityWakeSidecar.mjs`, `fleetPrimarySessionWake.mjs`, `FleetLifecycleService.mjs`, or `probeAntigravityRuntime.mjs` (all 6 already pin `LC_ALL: 'C'` and `TZ: 'UTC'`, and `codexWakeHook.mjs` is sealed inside `wake-artifacts-v1`).
- Collapsing internal whitespace in `lstart` strings across `codexSessionWake` / `kimi-pull-bridge` (existing tests and envelopes compare exact trimmed `ps -o lstart=` output; preserving `.trim()` avoids format migration churn).

## Avoided Traps

- Do not strip `PATH` when constructing `utcPsEnv()`: `daemon.spec.mjs` injects a mock `ps` shim via `PATH` (`writeMockPs`) that passes `lstart=` calls through to `/bin/ps` inheriting `process.env`.
- Do not import `fs-extra`-bearing daemon helpers (such as `ai/daemons/shared/daemonSingleton.mjs`) into `wakeEnvelopeHook.mjs`, which runs on hook invocations and keeps minimal imports.

## Related

- Related: #2180, #2191, #191

---

Live latest-open + closed sweep: checked latest 20 open of `147` (`red` band) + open/closed search (`lstart`, `consumeWakeOutbox`, `wakeEnvelopeHook`, `wakeListenerHook`; read `#2180` body and `Out of Scope`) + `ask_knowledge_base(type:'ticket')` at `2026-12-07T22:26Z`; no duplicate open ticket or exclusion found.
A2A in-flight sweep: latest 30 all-status messages checked at `2026-12-07T22:26Z`; no overlapping claim.
MC sweep: `"ps lstart timezone UTC LC_ALL process start time drift"`, 5 hits, no prior exclusion.
Own-assignment sweep: 3 open (`#2212`, `#2209`, `#1230`), zero overlap.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): `ai/services/shared/` (`26` files) owns cross-layer zero-framework OS/Node helpers (`processHeapObservation.mjs`, `isEntryModule.mjs`).

Ownership: self-assigned (`@neo-gemini-julia`) for immediate Brain Baseline v1 live cross-timezone fix and helper deduplication; curated contributor labels omitted because this is an active steward fix.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "processStartTime utcPsEnv readProcessStartTime lstart TZ UTC LC_ALL consumeWakeOutbox localWakeAdapters wakeEnvelopeHook wakeListenerHook manageCodexDesktopRuntime"

## Timeline

- 2026-12-07T22:29:33Z @neo-gemini-julia cross-referenced by PR #2215

