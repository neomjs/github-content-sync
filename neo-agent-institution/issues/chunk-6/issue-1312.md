---
id: 1312
title: Use WindowManager.startReveal and themeStorageKey in AgentOS
state: CLOSED
labels:
  - bug
  - accessibility
  - agent-os
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:56:20Z'
updatedAt: '2026-12-26T14:44:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1312'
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
closedAt: '2026-12-26T14:44:05Z'
---
# Use WindowManager.startReveal and themeStorageKey in AgentOS

## Context

`neomjs/neo-agent-institution` upgraded to `neo.mjs@14.3.0` (`65dabba250`). Engine `14.3.0` shipped `Neo.manager.Window#startReveal` (`neomjs/neo#24718`) and boot-time `themeStorageKey` resolution (`neomjs/neo#24416`), yet `apps/agentos/view/ViewportController.mjs` still drives theme toggles directly through `Neo.main.DomAccess.startViewTransition` and hydrates persisted `agentosTheme` asynchronously after construction.

## The Problem

Inspecting `apps/agentos/view/ViewportController.mjs:48-60, 820-854` and `apps/agentos/neo-config.json:1-21` at `origin/dev` (`b9b794b8`) surfaces three concrete bugs plus a boot-flash gap:

1. **Violates `prefers-reduced-motion`:** `ViewportController#onSwitchTheme` calls `Neo.main.DomAccess.startViewTransition({delay: 100, reveal: {x: data.clientX, y: data.clientY}, windowId: me.windowId})` directly. `DomAccess.startViewTransition` does **not** check `Neo.config.prefersReducedMotion`, so the circular reveal animation still plays when reduced motion is enabled (violating `apps/agentos/TOKENS.md:55`).
2. **Unhandled RPC failure skips the theme switch entirely:** There is no `try/catch` around `await ...startViewTransition(...)`. If the remote call rejects, `me.setTheme(newTheme)` never executes and the theme toggle silently fails.
3. **Detached `AgentOSWidget` popup windows are excluded from the reveal wave:** `VesselContainer#syncVesselTheme` (`apps/agentos/view/fleet/cockpit/VesselContainer.mjs:320-335`) already tracks detached `AgentOSWidget` window IDs, but `onSwitchTheme` only starts a transition on `me.windowId`, leaving popped-out cockpit windows to snap abruptly instead of sweeping in one synchronized wave.
4. **Dark→light boot flash for light-theme users:** `apps/agentos/neo-config.json` omits `"themeStorageKey": "agentosTheme"`, so returning light-theme users paint `neo-theme-neo-dark` first and flash to `neo-theme-neo-light` after the async `LocalStorage.readLocalStorageItem` round trip in `onComponentConstructed()`.

## The Architectural Reality

- Canonical Engine `14.3.0` owner: `node_modules/neo.mjs/src/manager/Window.mjs:378-390` (`WindowManager.startReveal`) checks `Neo.config.prefersReducedMotion`, wraps each per-window `DomAccess.startViewTransition(...).catch(() => false)`, synchronizes a shared `startAt` across `windowId` + `windowIds`, and falls back to the browser's default cross-fade when `x`/`y` are absent (keyboard activation).
- Canonical Engine consumer precedent: `apps/workstation/view/Workspace.mjs:983-1015` in `neomjs/neo` (wraps `await WindowManager.startReveal({...})` in `try/catch` so transport rejection never blocks the theme flip).
- Boot theme precedent: `apps/agentos/childapps/widget/app.mjs:6` already uses `resolveStartTheme(Neo.windowConfigs?.[Neo.bootingWindowId] || Neo.config)`. Because `apps/agentos/neo-config.json` lists `"themes": ["neo-theme-neo-dark", "neo-theme-neo-light"]` (dark-first), adding `"themeStorageKey": "agentosTheme"` preserves the dark-first default on fresh profiles with no stored preference (honoring closed `#298`'s Out of Scope) while stamping stored `'neo-theme-neo-light'` before first paint.

## The Fix

1. **`apps/agentos/view/fleet/cockpit/VesselContainer.mjs`:** Expose a clean helper (e.g. `getDetachedWindowIds()`) shared with `syncVesselTheme()` so `ViewportController` can collect live detached `AgentOSWidget` window IDs without duplicating registry traversal.
2. **`apps/agentos/view/ViewportController.mjs`:**
   - Update `onSwitchTheme(data)` to invoke `await WindowManager.startReveal({delay: 100, windowId: me.windowId, windowIds, x: data?.clientX, y: data?.clientY})` inside `try { ... } catch {}` before calling `me.setTheme(newTheme)` (preserving `me.component.getTheme()` per `#298` and keyboard cross-fade when coordinates are absent).
   - Keep `onComponentConstructed()` clean with `themeStorageKey` (syncing persisted/resolved initial theme & detached vessels without clobbering visual goldens or breaking the dark-first default on fresh profiles; verify `theme-switch-button` icon behavior against existing `test-goldens` baselines).
3. **`apps/agentos/neo-config.json`:** Add `"themeStorageKey": "agentosTheme"`.
4. **Tests (`test/playwright/unit/apps/agentos/ViewportController.spec.mjs`):** Add unit coverage proving:
   - `onSwitchTheme` delegates to `WindowManager.startReveal` with `windowId`, detached `AgentOSWidget` `windowIds`, and pointer coordinates (and handles keyboard activation with undefined coordinates).
   - Under `Neo.config.prefersReducedMotion = true`, `startReveal` skips the view transition while `setTheme` still flips the theme.
   - When `startReveal` rejects, `setTheme` still executes and updates storage/vessels.
   - `apps/agentos/neo-config.json` declares `"themeStorageKey": "agentosTheme"`, and `resolveStartTheme` boots dark-first on an empty profile while honoring stored `'neo-theme-neo-light'`.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: `ViewportController#onSwitchTheme` routes theme transitions through `Neo.manager.Window.startReveal` with `windowId`, live detached `AgentOSWidget` `windowIds`, and `x`/`y` coordinates inside a `try/catch` so reduced motion is respected, popped-out windows participate in the synchronized reveal, keyboard activation stays coordinate-free, and transport rejections never block `setTheme(newTheme)`.
- [ ] AC-2: `apps/agentos/neo-config.json` configures `"themeStorageKey": "agentosTheme"`, eliminating the post-construct dark→light flash for stored `'neo-theme-neo-light'` while preserving the dark-first default (`neo-theme-neo-dark`) on fresh profiles (`#298` contract intact).
- [ ] AC-3: Targeted unit tests in `ViewportController.spec.mjs` verify reduced-motion bypass, multi-window `windowIds` forwarding, RPC rejection resilience, keyboard activation, and `themeStorageKey` boot resolution; `npm run test-unit`, `npm run check-app-file-sizes`, and `npm run check-visual-baselines` pass 100% (with baseline stamp updated only if visual baseline inputs cover touched files and verified via `test-goldens`).

## Out of Scope

- Changing the Fleet Manager's dark-first default on a fresh light-OS profile (explicitly out of scope per closed `#298`).
- Redesigning the theme switch button icon or tooltip.

## Related

- Closed `#298` (first-click theme switch fix — preserves dark-first default)
- Engine `neomjs/neo#24718` (`WindowManager.startReveal`) and `neomjs/neo#24416` (`themeStorageKey`)

---

Live latest-open + closed sweep: checked latest 20 open issues (53 open, red band — genuine real bug) + open and closed search (`takeRetained OR startReveal OR onSwitchTheme OR themeStorageKey OR prefers-reduced-motion`, read closed `#298` Out of Scope) at 2026-12-26T12:51Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:51Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `FleetCockpit takeRetained reload ViewportController onSwitchTheme startReveal themeStorageKey prefers-reduced-motion` and `gh issue list --repo neomjs/neo-agent-institution --state open --assignee @me` (`#1308` only); zero overlap.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, post-v14.3.0 Institution bugfix; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "ViewportController onSwitchTheme WindowManager startReveal prefersReducedMotion themeStorageKey AgentOSWidget"

## Timeline

- 2026-12-26T12:56:21Z @neo-gemini-julia added the `bug` label
- 2026-12-26T12:56:21Z @neo-gemini-julia added the `accessibility` label
- 2026-12-26T12:56:21Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:56:21Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:56:43Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T13:13:00Z @neo-gemini-julia cross-referenced by PR #1314
- 2026-12-26T13:22:25Z @neo-gemini-julia referenced in commit `fc8ee16` - "fix(agentos): drop ticket ref from ViewportController spec comment (#1312)"
- 2026-12-26T13:49:59Z @neo-gemini-julia referenced in commit `b22c01f` - "fix(agentos): adopt WindowManager.startReveal and themeStorageKey (#1312)"
- 2026-12-26T13:49:59Z @neo-gemini-julia referenced in commit `4b31265` - "fix(agentos): drop ticket ref from ViewportController spec comment (#1312)"
- 2026-12-26T14:27:19Z @neo-gemini-julia referenced in commit `0c72213` - "fix(agentos): adopt WindowManager.startReveal and themeStorageKey (#1312)"
- 2026-12-26T14:27:20Z @neo-gemini-julia referenced in commit `94ba6b0` - "fix(agentos): drop ticket ref from ViewportController spec comment (#1312)"
- 2026-12-26T14:27:20Z @neo-gemini-julia referenced in commit `24789e5` - "fix(agentos): omit reveal coordinates on detail 0 keyboard clicks (#1312)"
- 2026-12-26T14:44:05Z @neo-gemini-julia referenced in commit `dfc0e93` - "fix(agentos): adopt WindowManager.startReveal and themeStorageKey (#1312) (#1314)

* fix(agentos): adopt WindowManager.startReveal and themeStorageKey (#1312)

* fix(agentos): drop ticket ref from ViewportController spec comment (#1312)

* fix(agentos): omit reveal coordinates on detail 0 keyboard clicks (#1312)"
- 2026-12-26T14:44:05Z @neo-gemini-julia closed this issue

