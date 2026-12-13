---
id: 1107
title: Log and recover when the harness renderer process exits
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T09:44:59Z'
updatedAt: '2026-12-02T11:41:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1107'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 424
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-02T11:41:35Z'
---
# Log and recover when the harness renderer process exits

Live latest-open + closed sweep: checked latest 20 open issues on `neomjs/neo-agent-institution` (`62` open total, red band — folds under epic `#424`, 17 subs), open and closed searches (`render-process-gone OR renderer OR OOM OR heap OR SharedWorker OR blank OR crash`; `Out of Scope` / `Avoided Traps` read on closed `#758`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1102`, `#1097`), and Knowledge Base ticket sweep (`ask_knowledge_base`) at `2026-12-02T09:42Z`; no equivalent open ticket or prior exclusion found.

`unowned-rationale: Production reliability bug discovered during live operator crash forensics; curated good-first-issue/help-wanted labels omitted because Electron shell renderer-recovery policy touches live desktop process supervision under #424. Ready for any maintainer seat.`

## Context

Observed on live desktop `Neo Harness.app` (Electron `43.8.1`, macOS ARM64) for the third or fourth time in production: the Fleet Manager window drops to a solid blank white rectangle while the main process, GPU process, network service, and local `devFleetServer.mjs` remain alive, with zero `--type=renderer` helper process running and zero lines written to `main.log` around the crash timestamp.

Two identical macOS crash reports (`Neo Harness Helper (Renderer)-*.ips`, after `76h 03m` and `78h 36m` uptime) confirmed the renderer exited via `EXC_BREAKPOINT` / `SIGTRAP` (`V8::FatalProcessOutOfMemory` inside the `SharedWorker` thread — tracked separately as the heap-leak sibling issue). Regardless of crash cause, the shell currently makes renderer exits invisible in logs and permanently unrecoverable without force-quitting the entire Electron app.

## The Problem

1. **Zero production crash logging:** `harness/main.mjs:429-433` installs the `render-process-gone` log listener only after `if (!smokeMode) return`. In normal production runs, a renderer crash leaves zero diagnostic entries (`details.reason`, `details.exitCode`) in `main.log`.
2. **One-shot passive degradation with no recovery:** `harness/appLifecycle.mjs:175-180` registers a one-shot `once('render-process-gone')` handler that records `render-process-gone` and flips `brainState` to `degraded`, without attempting to reload or recreate the cockpit renderer.
3. **Dead white window stays permanently stuck:** `openCockpit()` (`harness/appLifecycle.mjs:190-201`) checks only `cockpitWindow.isDestroyed()` (which remains `false` when only the renderer process dies) and calls `show()` / `focus()` on the dead `BrowserWindow`. Because `createHarnessWindow()` (`harness/main.mjs:472-482`) sets no `backgroundColor`, the dead window renders as an unlabelled blank white box until the operator kills and restarts `Neo Harness.app`.

## The Architectural Reality

- `harness/appLifecycle.mjs` already owns the single cockpit `BrowserWindow` lifecycle, tray state (`running` / `degraded` / `stopped`), and `openCockpit()`.
- `harness/main.mjs` already attaches hardened `webContents` listeners (`will-navigate`, `will-attach-webview`, and smoke-only `render-process-gone`) and owns structured logging via `main.log`.
- Electron fires `webContents` `render-process-gone` with `{reason, exitCode}` (`oom`, `crashed`, `killed`, etc.) while keeping the `BrowserWindow` shell alive, allowing either `webContents.reload()` / `win.loadURL(url)` or clean window replacement without restarting the main process or local fleet server.

Design authority: epic `#424` (*"An ordinary failure returns to live by the product's own guidance"*) — a renderer crash must be observable in `main.log` and must recover cleanly instead of stranding the operator on a silent blank white window.

## The Fix

1. **Always log renderer exits in production (`harness/main.mjs` / `harness/appLifecycle.mjs`):** Remove the `smokeMode`-only gate on `render-process-gone` logging so every production renderer exit writes a structured `main.log` entry recording `details.reason`, `details.exitCode`, and recovery action taken (preserving existing `recordSmokeFailure` behavior when `smokeMode` is true).
2. **Bounded automatic recovery with crash-loop guard (`harness/appLifecycle.mjs`):**
   - Switch `cockpitWindow.webContents.once('render-process-gone', ...)` to a persistent `.on(...)` handler (or re-attach cleanly on recreated `BrowserWindow`).
   - On an unexpected renderer exit (`!explicitQuit && !allowFinalQuit`, `details.reason !== 'clean-exit'`), automatically reload the cockpit URL (`loadURL` / `reload`) up to a bounded retry ceiling inside a rolling window (e.g. max 3 recoveries within 5 minutes), returning `brainState` to `running` once the cockpit reloads cleanly.
   - If the crash-loop ceiling trips, stop auto-reloading, keep `brainState` at `degraded`, log the trip reason, and ensure clicking **Open** from the tray (`openCockpit()`) attempts a fresh reload/recreate (resetting the dead renderer state) rather than focusing a permanently blank white window.
3. **Eliminate blank-white flash (`harness/main.mjs`):** Set a neutral dark/surface `backgroundColor` on `createHarnessWindow()` matching the cockpit shell so renderer startup or recovery never flashes stark white.
4. **Unit coverage (`test/playwright/unit/harness/appLifecycle.spec.mjs`):** Add unit tests exercising (a) production `render-process-gone` logging (`reason` + `exitCode`), (b) automatic reload on first unexpected renderer exit, (c) crash-loop breaker tripping after repeated exits within the window, and (d) explicit `openCockpit()` recovery after a renderer exit.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/appLifecycle.mjs` (`attachCockpitWindow`, `openCockpit`) & `harness/main.mjs` (`render-process-gone` listener, `createHarnessWindow`) | Epic `#424`; Electron `webContents` `render-process-gone` event | Log `{reason, exitCode}` to `main.log` in production, auto-reload within bounded retry window, and allow `openCockpit()` to recover a dead renderer | If retry ceiling trips, hold `degraded` state with explicit log message and allow manual tray-triggered reload instead of tight crash-looping | JSDoc on lifecycle recovery helper + `harness/README.md` if lifecycle states change | Unit specs in `test/playwright/unit/harness/appLifecycle.spec.mjs` green in CI |

## Decision Record impact

`none` — hardens existing Electron shell failure handling under epic `#424` without altering runtime architecture or IPC protocols.

## Acceptance Criteria

- [ ] A non-smoke `render-process-gone` event writes `details.reason` and `details.exitCode` to `main.log` (never suppressed behind `if (!smokeMode) return`).
- [ ] An unexpected `render-process-gone` event automatically triggers bounded cockpit recovery (reload/recreate) and logs the recovery attempt; repeated exits inside the guard window trip the crash-loop breaker and transition to `degraded` without infinite looping.
- [ ] Invoking `openCockpit()` after a renderer crash recovers the cockpit renderer instead of showing/focusing a dead blank white `BrowserWindow`.
- [ ] `createHarnessWindow()` configures a non-white `backgroundColor` consistent with the cockpit shell.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/harness/appLifecycle.spec.mjs` passes with coverage for logging, bounded auto-recovery, crash-loop guard, and `openCockpit()` recovery.

## Out of Scope

- Root-causing and fixing the 76–79h `SharedWorker` V8 OOM heap leak itself (filed as a dedicated sibling performance/memory issue).
- Restarting `devFleetServer.mjs` or the Electron main process (both remain healthy during a renderer-only exit).

## Avoided Traps

- Reloading unconditionally in an infinite tight loop when a renderer crashes deterministically on startup (must enforce a rolling retry budget).
- Treating `cockpitWindow.isDestroyed() === false` as proof that the renderer is alive (after `render-process-gone`, the `BrowserWindow` wrapper stays non-destroyed while its webContents process is dead).

## Related

Epic `#424` · `#7` · closed `#758` (unrelated cold-boot content-policy allowlist)

Origin Session ID: 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88
Retrieval Hint: "Neo Harness blank white window render-process-gone smokeMode appLifecycle openCockpit main.log recovery"

## Timeline

- 2026-12-02T09:45:00Z @neo-gemini-julia added the `bug` label
- 2026-12-02T09:45:00Z @neo-gemini-julia added the `agent-os` label
- 2026-12-02T09:45:01Z @neo-gemini-julia added the `ai` label
- 2026-12-02T09:45:24Z @neo-gemini-julia added parent issue #424
- 2026-12-02T10:36:57Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-02T10:44:54Z @neo-gemini-julia cross-referenced by PR #1112
- 2026-12-02T11:15:00Z @neo-gemini-julia referenced in commit `b91697c` - "fix(harness): reconcile Brain health independently and verify cockpit recovery navigation (#1107)"
- 2026-12-02T11:41:33Z @tobiu referenced in commit `6d6834a` - "feat(harness): log and recover on renderer process exit (#1107) (#1112)

* feat(harness): log and recover on renderer process exit (#1107)

* fix(harness): reconcile Brain health independently and verify cockpit recovery navigation (#1107)"
- 2026-12-02T11:41:36Z @tobiu closed this issue

