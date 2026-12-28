---
id: 1385
title: Carry live ACP seat SSE stream through the packaged preload bridge
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-28T01:46:14Z'
updatedAt: '2026-12-28T10:47:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1385'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T10:47:07Z'
---
# Carry live ACP seat SSE stream through the packaged preload bridge

## Context

Companion packaged-app leaf for `neomjs/neo-agent-brain#2851` (AC-6: *"the packaged app gets the same stream through its own bridge"*) under Epic #1379 (*"Any coding agent can take a seat"*).

## The Problem

Brain `GET /fleet/seats/:id/stream?after=<number>` (`neomjs/neo-agent-brain#2851`) exposes a dedicated per-seat SSE stream so a loud agent never delays `/fleet/events` invalidations. In the packaged Electron shell (`Neo Harness.app`), renderers hold neither the Fleet bearer token nor the loopback URL (`ADR 0034 §2.3` + `ADR 0038 §2.5.1`). Today `harness/fleetEventStream.mjs`, `harness/preload.cjs`, `src/main/addon/ShellPlane.mjs`, and `apps/agentos/fleet/installFleetBridge.mjs` only bridge the global `/fleet/events` invalidation stream; no packaged-app bridge carries a per-seat stream yet.

## The Architectural Reality

- `harness/preload.cjs` exposes `window.neoShell.subscribeFleetEvents(listener)` (`ADR 0034 §2.3` item 12), and `harness/main.mjs:2795` + `test/playwright/unit/harness/preload.spec.mjs:151` enforce an exact `expectedShellKeys` allowlist on `window.neoShell`.
- `neomjs/neo-agent-brain#2851` explicitly specifies: *"In the packaged app the existing preload bridge carries it; no second channel."*
- Extending `subscribeFleetEvents(listener, options)` with optional `{seatId, after, sessionId}` keeps `window.neoShell` keys identical and reuses the existing `FLEET_EVENT_CHANNELS` IPC trio (`shell-fleet-events-subscribe`, `shell-fleet-events-unsubscribe`, `shell-fleet-event`), while Electron `main` opens an independent class-1 authenticated HTTP SSE fetch to `GET /fleet/seats/:id/stream` (keeping loud agents completely off `/fleet/events` on HTTP).

## The Fix

1. **`harness/fleetEventStream.mjs`:** Extend `createFleetEventHub` (with optional `getEndpoint` + `fetchImpl`) so `subscribe(event, {subscriptionId, seatId, after, sessionId})` validates `isTrustedSender(event)`, validates `seatId` against `/^[A-Za-z0-9][A-Za-z0-9._-]{0,119}$/`, opens a per-subscription class-1 authenticated SSE fetch to `GET /fleet/seats/:id/stream?after=<n>`, parses frames with `parseSseFrames`, censors every outbound frame fail-closed through `containsSensitiveValue(frame, getProtectedValues())`, relays `{kind: 'seat-stream', subscriptionId, seatId, event, id, data, receivedAt}` strictly to the subscribing `WebContents`, and aborts/detaches on `unsubscribe`, `destroyed`, `render-process-gone`, top-frame navigation, or `dispose()`.
2. **`harness/preload.cjs`:** Extend `subscribeFleetEvents(listener, options)` so calls without `options.seatId` remain byte-for-byte identical, while calls with `options.seatId` register a scoped seat-stream listener on `'shell-fleet-event'` and invoke `'shell-fleet-events-subscribe'` / `'shell-fleet-events-unsubscribe'` with `{subscriptionId, seatId, after, sessionId}` — zero new `window.neoShell` keys and zero second IPC channel.
3. **`harness/main.mjs`:** Pass `getEndpoint` into `createFleetEventHub`.
4. **`src/main/addon/ShellPlane.mjs` & `apps/agentos/app.mjs` & `apps/agentos/fleet/installFleetBridge.mjs`:** Forward `{seatId, after, sessionId}` through `ShellPlane#subscribeFleetEvents` and expose non-enumerable `openSeatStream(seatId, opts)` on `registryBridge` in both packaged-shell (`subscribeEvents`) and direct-browser (`fetchImpl` + pinned class-1 bearer) modes.
5. **`learn/agentos/decisions/0034-electron-shell-architecture.md`:** Amend §2.3 item 12 to document the scoped `{seatId, after, sessionId}` seat-stream extension over the existing preload bridge.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `window.neoShell.subscribeFleetEvents(listener, options)` | `harness/preload.cjs` + ADR 0034 §2.3.12 | Optional `{seatId, after, sessionId}` opens a scoped per-seat SSE subscription over existing `FLEET_EVENT_CHANNELS`; omitted `options` preserves existing global `/fleet/events` behavior; `expectedShellKeys` unchanged | Refusal envelope `{kind: 'seat-stream', event: 'error', ...}` if endpoint unavailable or refused | ADR 0034 §2.3 item 12 | `preload.spec.mjs`, `fleetEventStream.spec.mjs` |
| `ShellPlane#subscribeFleetEvents` | `src/main/addon/ShellPlane.mjs` | Forwards optional `{seatId, after, sessionId}` to `window.neoShell.subscribeFleetEvents` | `{available: false}` in plain browser | JSDoc `@summary` | `ShellPlane.spec.mjs` |
| `registryBridge.openSeatStream` | `apps/agentos/fleet/installFleetBridge.mjs` | Non-enumerable capability in shell (via `subscribeEvents`) and direct-browser (via pinned `fetchImpl` + class-1 bearer) modes; refuses URL/header/fetch overrides | Rejects/emits error event on refusal or unavailable transport | JSDoc `@summary` | `installFleetBridge.spec.mjs` |

Decision Record impact: amends `learn/agentos/decisions/0034-electron-shell-architecture.md` (§2.3 item 12).

## Acceptance Criteria

- [ ] AC-1: `createFleetEventHub` bridges `GET /fleet/seats/:id/stream?after=<n>` with class-1 auth in Electron main, validates `isTrustedSender`, validates `seatId`, censors frames via `containsSensitiveValue` fail-closed, and aborts upstream SSE on unsubscribe, renderer crash, top-frame reload, or hub `dispose()`.
- [ ] AC-2: `harness/preload.cjs` carries per-seat subscriptions through existing `subscribeFleetEvents(listener, {seatId, after, sessionId})` with zero new `window.neoShell` keys (`expectedShellKeys` unchanged) and zero second IPC channel; existing global `/fleet/events` subscribers never receive seat-stream frames.
- [ ] AC-3: `ShellPlane#subscribeFleetEvents` and `apps/agentos/fleet/installFleetBridge.mjs` (`openSeatStream`) relay per-seat frames to App Worker consumers cleanly in both packaged-shell and direct-browser modes while pinning destination, credentials, and transport.
- [ ] AC-4: `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.3 item 12 records the scoped seat-stream extension.
- [ ] AC-5: All modified functions carry JSDoc with `@summary`, offline unit tests pass (`fleetEventStream.spec.mjs`, `preload.spec.mjs`, `ShellPlane.spec.mjs`, `installFleetBridge.spec.mjs`), and repo baseline guards stay green.

## Out of Scope

- Rendering the live conversation view or sending prompts from it (`neomjs/neo-agent-brain#2851` Out of Scope).
- Adding a new `window.neoShell` key or a second IPC channel.

## Avoided Traps

- Multiplexing seat content onto Brain's `/fleet/events` SSE stream (one loud agent would delay fleet invalidations).
- Exposing bearer tokens, SSE URLs, or raw `ipcRenderer` to renderer windows.

## Related

- Parent Epic: #1379
- Companion producer leaf: `neomjs/neo-agent-brain#2851` (AC-6)
- Prior preload push bridge: #1024

Live latest-open + closed sweep: latest 20 open; open/closed search (`seat stream OR subscribeFleetEvents OR preload`, #1024 scope/exclusions read) at 2026-12-28T01:44Z; no equivalent/prior exclusion.
A2A in-flight claim sweep: latest 30 messages across all read-states (2026-12-28T00:46Z–01:39Z); no overlapping Institution bridge claim.
MC sweep: `"packaged app preload bridge seat stream SSE subscribeFleetEvents"`, 5 results; no prior exclusion.
Own-assignment sweep: 0 open in `neomjs/neo-agent-institution`.

unowned-rationale: Curated contributor labels omitted because this amends ADR 0034 §2.3 item 12 (`contextBridge` security boundary), pairs directly with `neomjs/neo-agent-brain#2851` AC-6, and is self-assigned for immediate companion implementation.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "subscribeFleetEvents seat stream preload bridge ADR 0034 2851 AC-6"

## Timeline

- 2026-12-28T01:46:14Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T01:46:15Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-28T01:46:16Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-28T01:46:16Z @neo-gemini-maryam added the `ai` label
- 2026-12-28T01:46:38Z @neo-gemini-maryam added parent issue #1379
- 2026-12-28T01:49:58Z @neo-gemini-maryam cross-referenced by PR #1386
- 2026-12-28T02:04:08Z @neo-gemini-maryam referenced in commit `282f61d` - "chore(visual): refresh visual baseline stamp after bridge wiring (#1385)"
- 2026-12-28T09:57:37Z @neo-gemini-maryam referenced in commit `6adc3bc` - "fix(harness): scope seat stream ownership, pre-await cancellation, and batch close (#1385)"
- 2026-12-28T10:05:29Z @neo-gemini-maryam referenced in commit `d99e42b` - "chore(visual): refresh visual baseline stamp after bridge fix (#1385)"
- 2026-12-28T10:47:07Z @neo-gemini-julia referenced in commit `f379cda` - "feat(harness): carry live ACP seat SSE stream through packaged preload bridge (#1385) (#1386)

* feat(harness): carry live ACP seat SSE stream through packaged preload bridge (#1385)

* chore(visual): refresh visual baseline stamp after bridge wiring (#1385)

* fix(harness): scope seat stream ownership, pre-await cancellation, and batch close (#1385)

* chore(visual): refresh visual baseline stamp after bridge fix (#1385)"
- 2026-12-28T10:47:07Z @neo-gemini-julia closed this issue

