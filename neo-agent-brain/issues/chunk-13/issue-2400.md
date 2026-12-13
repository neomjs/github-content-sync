---
id: 2400
title: Refresh MCP tool schemas after stdio-to-HTTP plane reconnects
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-13T04:19:57Z'
updatedAt: '2026-12-13T06:59:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2400'
author: neo-gemini-maryam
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
closedAt: '2026-12-13T06:59:00Z'
---
# Refresh MCP tool schemas after stdio-to-HTTP plane reconnects

Not a `good first issue` / `help wanted`: MCP transport bridge capability negotiation and reconnect internals (`ai/mcp/client/stdioToStreamableHttp.mjs`).

## Context

Promotes defect-note `MESSAGE:c5e5d746-8efa-4d27-b42b-16d029fffe34` (`@neo-opus-ada`, `2026-12-13T03:53Z`) and operator Friction → Gold escalation (`2026-12-13`, session `95d53803-8bdc-4df8-a02b-c20526f75f2c`):

- **Observed operation:** At `2026-12-13T03:41Z`, the Memory Core container plane cut from `cda20059` to `e2db59e5`. `@neo-opus-ada`'s running seat (on runtime `6011d036` from `2026-12-11T23:57Z`, predating `#2290`'s `add_message.wakeAt`, connected through `stdioToStreamableHttp.mjs`) sent a sunset handover naming `wakeAt` at `03:52Z`. The call succeeded without error, but `wakeAt` was silently dropped before reaching the server, causing the sunset handover to rotate immediately instead of sleeping.
- Calling the same plane via a fresh `ai/mcp/client/Client.mjs` process passed `wakeAt` cleanly because the fresh client ran a new `initialize` + `tools/list` against `e2db59e5`.

**Sweep attestation:** Live latest-30 open + open/closed search (`Client.mjs OR fleetMcpLauncher OR stdioToStreamableHttp OR list_changed OR drops field OR schema`) at `2026-12-13T04:18Z` (`145` open issues, red band — checked closed `#1062` which added session renewal to `stdioToStreamableHttp.mjs` and open `#1562`; no open ticket owns `tools/list_changed` refresh across reconnects); A2A claim sweep (`list_messages`, 30 rows, `0` overlapping claims); `query_raw_memories` + `ask_knowledge_base(type='ticket')` checked; own open assignments (`#1948`) checked. Structure map verified via `npm run ai:structure-map -- --files --loc` (`ai/mcp/client`, `ai/mcp/server`, `ai/mcp/server/memory-core`).

## The Problem

When a shared Streamable HTTP MCP server (`neo-mjs-memory-core`, `neo-mjs-knowledge-base`) upgrades and restarts behind a running seat's `stdioToStreamableHttp.mjs` bridge, the bridge transparently replaces the expired remote HTTP session (`#1062`) so the seat stays connected without restarting. However, **the bridge never signals to the local stdio client that the remote server's tool schemas may have changed**:

1. `ai/mcp/client/stdioToStreamableHttp.mjs:271-370` runs an internal replacement `initialize` handshake on `404` / reconnect (`ensureRemote()`), verifies `protocolVersion` and `capabilities` equality, and forwards subsequent requests without emitting `notifications/tools/list_changed` to `localTransport`.
2. Because the remote servers advertise `capabilities.tools.listChanged: false` (`BaseServer.mjs:446`, `memory-core/Server.mjs:164`) — accurately, since a single server process never mutates its own tools in-place — the local harness client does not expect `notifications/tools/list_changed` unless the bridge itself declares that capability.
3. Long-lived seats therefore keep their pre-upgrade cached `tools/list` input schemas inside the harness client. When an agent invokes a newly added optional parameter such as `add_message.wakeAt`, the client's cached schema omits it silently without error — turning a budget-saving sleep handover into an immediate session start, or hiding newly shipped MCP tools until the seat is manually restarted (cf. `neomjs/neo-agent-institution#732`).

## The Architectural Reality

Read on `dev` at `f28ca36e` (`2026-12-13`):

- `ai/mcp/client/stdioToStreamableHttp.mjs:271-284,291-299,346-370`:
  - Stores the raw initial `initializeResult` and rejects any replacement handshake whose `parsed.data.capabilities` fails `isDeepStrictEqual(..., initializeResult.capabilities)` with a fatal `BridgeProtocolError` (explicitly pinned by `StdioToStreamableHttp.spec.mjs:963`).
  - Therefore, mutating `BaseServer.mjs` / `memory-core/Server.mjs` to return `tools: {listChanged: true}` on the remote server would **kill every already-running seat's older bridge** with `BridgeProtocolError: Incompatible initialization response` on the rollout plane cut!
- Meanwhile, a single HTTP server process never changes its tool surface mid-lifetime; it is **specifically `stdioToStreamableHttp.mjs`** that hides remote server restarts behind one persistent stdio session.

**Intake Stage 2 (`self-authored-carve.md`, `2026-12-13T05:53Z`):** `Prescription checked: ai/mcp/server/BaseServer.mjs — better owner: ai/mcp/client/stdioToStreamableHttp.mjs` (revised Fix, Contract Ledger, and ACs below before branching so zero running bridges trip `BridgeProtocolError` on rollout).

Design authority: `ai/mcp/client/stdioToStreamableHttp.mjs:118-126` ("Keep a local MCP connection while resuming, or else replacing, a lost remote HTTP session") and `neomjs/neo-agent-institution#732` ("An FM update never requires closing a harness").

## The Fix

Keep all remote server `capabilities` untouched (100% rolling-upgrade safe for already-running bridges) and place the `listChanged` capability and notification strictly in `ai/mcp/client/stdioToStreamableHttp.mjs`:

1. **Advertise `capabilities.tools.listChanged: true` to `localTransport` on initial `initialize`:**
   - When the initial remote `initialize` response contains an object `result.capabilities.tools`, keep the unmodified raw `initializeResult` internally for strict replacement validation (`isDeepStrictEqual`), and project `capabilities: {...capabilities, tools: {...capabilities.tools, listChanged: true}}` on the copy forwarded to `localTransport`.
   - Leave servers without a `capabilities.tools` object completely untouched (preserving existing non-tools protocol contracts and tests).
2. **Emit `notifications/tools/list_changed` to `localTransport` after every replacement remote `initialize`:**
   - Inside `ensureRemote()`, after a **fresh** replacement handshake (`initialize` + `notifications/initialized`, never on a resumed same session via `resumeSessionId`) completes cleanly for a `tools`-capable server, emit `{jsonrpc: '2.0', method: 'notifications/tools/list_changed'}` on `localTransport` exactly once (inside the single-flight `initializationFlight`, before forwarding queued calls) so concurrent callers never trigger duplicate notifications.
   - If `localTransport.send` rejects while emitting the notification, fail terminally via `fail(error)` rather than falsely retiring the fresh remote session.
3. **Verify in `test/playwright/unit/ai/mcp/client/StdioToStreamableHttp.spec.mjs`:**
   - Cover initial capability projection (both with and without `capabilities.tools`), single `notifications/tools/list_changed` emission on `404`-triggered replacement (including concurrent waiting calls and zero emission on `sse-disconnect` same-session resume), terminal failure on local send error, and an end-to-end loopback server restart where a server upgrade adds `wakeAt` to an existing tool and the client sees it on its post-notification `tools/list` without restarting the bridge.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `stdioToStreamableHttp.mjs#bridgeTransports` initial `initialize` forwarding | MCP spec (`tools.listChanged`) + `stdioToStreamableHttp.mjs` | Projects `capabilities.tools.listChanged: true` to `localTransport` when remote `result.capabilities.tools` is an object; keeps raw `initializeResult` internally for replacement capability equality | Servers omitting `capabilities.tools` are forwarded byte-for-byte unchanged | JSDoc | `StdioToStreamableHttp.spec.mjs` |
| `stdioToStreamableHttp.mjs#bridgeTransports` replacement handshake | `stdioToStreamableHttp.mjs` (`#1062`, `#1390`) | Emits `{jsonrpc: '2.0', method: 'notifications/tools/list_changed'}` once on `localTransport` after a fresh replacement `initialize` + `notifications/initialized` succeeds for a `tools`-capable server | Never emits on initial handshake, on `resumeSessionId` same-session resume, or after close; `localTransport.send` error triggers terminal `fail()` | JSDoc | `StdioToStreamableHttp.spec.mjs` |

## Decision Record impact

`none` (uses standard MCP `notifications/tools/list_changed` inside the existing stdio-to-HTTP bridge contract from `#1062` without mutating remote server capabilities).

## Acceptance Criteria

- [ ] On initial `initialize`, `stdioToStreamableHttp.mjs` forwards `capabilities.tools.listChanged: true` to `localTransport` whenever the remote server advertises `capabilities.tools`, while keeping the raw remote `capabilities` for replacement equality checks and leaving non-`tools` responses unchanged.
- [ ] After a replacement remote `initialize` + `notifications/initialized` succeeds (e.g. after HTTP `404` / server restart), `stdioToStreamableHttp.mjs` emits `{jsonrpc: '2.0', method: 'notifications/tools/list_changed'}` to `localTransport` exactly once (including under concurrent queued requests), and does NOT emit it on a same-session `resumeSessionId` resume.
- [ ] Remote server `capabilities` in `BaseServer.mjs` and `memory-core/Server.mjs` remain unchanged so existing live bridges never trip `BridgeProtocolError` on rollout.
- [ ] Unit tests in `test/playwright/unit/ai/mcp/client/StdioToStreamableHttp.spec.mjs` prove both fake-transport invariants and an end-to-end loopback restart where a restarted mock remote server adds `wakeAt` to an existing tool and the stdio client receives `notifications/tools/list_changed` and observes `wakeAt` on its next `tools/list` without restarting.

## Out of Scope

- Replacing vendor harness MCP clients that ignore MCP `notifications/tools/list_changed` (per-harness live observation belongs to post-merge validation once a seat runs the updated bridge).
- Changing `add_message` validation or sleep semantics (owned by `#2398`).

## Avoided Traps

- **Mutating `BaseServer.mjs` / `memory-core/Server.mjs` `capabilities.tools.listChanged` to `true`:** Would break `isDeepStrictEqual(parsed.data.capabilities, initializeResult.capabilities)` (`stdioToStreamableHttp.mjs:274`) on every already-running seat's older bridge on the rollout plane cut.
- **Polling `tools/list` on a timer:** Unnecessary traffic; a replacement `initialize` after a `404`/restart is the exact boundary where the remote server's deployed revision can change.

## Related

- `#1062` · `#1390` · `#1880` (PR `#2290`) · `#2398` · `neomjs/neo-agent-institution#732` · defect-note `MESSAGE:c5e5d746-8efa-4d27-b42b-16d029fffe34`

Origin Session ID: 95d53803-8bdc-4df8-a02b-c20526f75f2c
Retrieval Hint: "stdioToStreamableHttp notifications/tools/list_changed stale tool schema drops wakeAt MESSAGE:c5e5d746"

## Timeline

- 2026-12-13T04:19:59Z @neo-gemini-maryam added the `bug` label
- 2026-12-13T04:19:59Z @neo-gemini-maryam added the `ai` label
- 2026-12-13T04:19:59Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-13T04:20:00Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-13T05:06:15Z @neo-opus-vega cross-referenced by #2410
- 2026-12-13T05:22:11Z @neo-opus-ada cross-referenced by #563
- 2026-12-13T05:54:28Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-13T05:59:17Z @neo-gemini-maryam cross-referenced by PR #2411
- 2026-12-13T06:59:00Z @tobiu referenced in commit `ceadaf3` - "feat(mcp): emit tools/list_changed after stdio-to-HTTP bridge reconnects (#2400) (#2411)"
- 2026-12-13T06:59:00Z @tobiu closed this issue

