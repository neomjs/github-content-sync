---
id: 2120
title: Parallelize wake-routes reads and emit roster topic on boot exit
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T01:47:02Z'
updatedAt: '2026-12-06T02:22:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2120'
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
closedAt: '2026-12-06T02:22:10Z'
---
# Parallelize wake-routes reads and emit roster topic on boot exit

Companion Brain-side latency fix uncovered during `neomjs/neo-agent-institution#919` (*"The activity feed reaches live minutes after the roster"*). No `good first issue` or `help wanted` labels: active owned companion fix paired with Institution `#919`.

## Context

Live production plane telemetry (`get_memory_core_tool_metrics`, `2026-12-06T01:37Z`, `34,395` total calls) and direct source inspection of `devFleetServer.mjs` and `fleetWakeRoutesSource.mjs` surfaced three Brain-side bottlenecks in the cold-start `fleetActivity` and boot-exit paths that remain after `#1842` (`aa68a623`) and `#1865` (`3ff2869f`):

| Activity source (`fleetActivityComposer` / `devFleetServer`) | Plane tool | Calls | Failures | Avg | Max |
|---|---|---:|---:|---:|---:|
| `pr-lane` base (`readPrLane`) | `get_pr_lane_activity` | 211 | 0 | **24.02 ms** | **892 ms** |
| `rotation` (`readWakeRoutes` → `readSubscriptionAxis`) | `manage_wake_subscription` | 8,407 | 0 | **21.21 ms** | **3,096 ms** |
| `a2a` + 1/min `FLEET_LANE_OBSERVER` | `list_messages` | 2,813 | 26 | **233.73 ms** | **32,452 ms** |
| `rotation` (`readWakeRoutes` → `readPresenceAxis`) | `who_is_online` | 2,224 | 7 | **1,032.63 ms** | **28,602 ms** |

## The Problem

1. **Serial five-axis waterfall in `fleetWakeRoutesSource.readWakeRoutes()`:** `ai/services/fleet/fleetWakeRoutesSource.mjs:113-128` awaits `readSubscriptionAxis`, `readArmingAxis`, `readDeliveryAxis`, `readFailuresAxis`, `readPresenceAxis`, and `listAgents` **serially**, stacking `manage_wake_subscription` (`21.21 ms` avg / `3,096 ms` max) directly ahead of `who_is_online` (`1,032.63 ms` avg / `28,602 ms` max).
2. **`fleetActivity` pays `who_is_online` (48× slower on average, up to `28.6 s`) on every read even though its rotation slot never reads presence:** `ai/services/fleet/devFleetServer.mjs:659` wires `fleetActivity`'s rotation slot directly to `wakeRoutes.readWakeRoutes()`. `ai/services/fleet/fleetRotationActivityAdapter.mjs:33-69` only consumes `seats[*].agentId`, `seats[*].rotation` (produced exclusively by `readSubscriptionAxis` + `listAgents`), and the roster-unreadable `capability` envelope — discarding `arming`, `delivery`, `lastFailure`, and `presence`. Under cold load, a single slow `who_is_online` pushes the entire `fleetActivity()` read past the cockpit's `10,000 ms` timeout (`"Activity read timed out — fleet read exceeded 10000ms"`) even when `a2a`, `pr-lane`, and `manage_wake_subscription` all answered in `< 300 ms`.
3. **No SSE `'roster'` push when runtime verification and continuity recovery finish:** `ai/services/fleet/devFleetServer.mjs:1053-1084` finishes `runtime.verify()` + `recoverRuntimeCustody()` (or `failRuntimeVerification()`), clearing `startGate` from `'booting'` to open/refused, without emitting `emitFleetTopic('roster')`. A push-live cockpit therefore waits up to `15 s` for the next roster poll pass to discover boot completion and expedite its remaining liveness reads.

## The Architectural Reality

- Design authority: defect — `#1692` (`fef1702a`) intentionally routed `fleetRotationActivityAdapter` through `fleetWakeRoutesSource` so one projection owns `seats[*].rotation` (Avoided Trap: *"A second read for the record"*). Keeping a rotation-only reader on `createFleetWakeRoutesSource` preserves that single projection owner while dropping the four unused axes from `fleetActivity()`.
- `ai/services/fleet/fleetWakeRoutesSource.mjs`: `createFleetWakeRoutesSource` already isolates every axis into independent fail-honest async helpers (`readSubscriptionAxis`, `readArmingAxis`, `readDeliveryAxis`, `readFailuresAxis`, `readPresenceAxis`) with zero cross-axis ordering dependencies; `listAgents` has no dependency on any axis either.
- `ai/services/fleet/devFleetServer.mjs`: `emitFleetTopic('roster')` already exists and is emitted on `harnessAcquisition` updates (`:962`), `bridgeSupervisor` transitions (`:978`), and roster mutations (`topicsForFleetMethod`). `runtime.verify()` + `recoverRuntimeCustody()` (`:1053-1084`) is the remaining `startGate` state transition missing a `'roster'` topic emit.

## The Fix

1. **`ai/services/fleet/fleetWakeRoutesSource.mjs`:**
   - In `readWakeRoutes()`, execute all six independent reads (`readSubscriptionAxis`, `readArmingAxis`, `readDeliveryAxis`, `readFailuresAxis`, `readPresenceAxis`, and `listAgents`) concurrently via `Promise.all`, preserving identical per-axis failure containment, ordering of `seats`, and `capability` envelope semantics.
   - Add `readRotationRoutes()` to the returned object of `createFleetWakeRoutesSource`: executes only `readSubscriptionAxis(listActiveSubscriptionObservations)` and `listAgents()` concurrently via `Promise.all`, projecting `{capability, viewer, count, seats: [{agentId, agentIdentity, rotation}]}` through the exact same `subscription.rotationFor(identity)` and unreadable-roster degradation path — invoking neither `readPresence`, `resolveSeatArming`, `resolveDeliveryLiveness`, nor `resolveTerminalDeliveryFailures`.
2. **`ai/services/fleet/devFleetServer.mjs`:**
   - Wire `wireFleetActivityReadSource`'s `readWakeRoutes` seam (`:659`) to `wakeRoutes.readRotationRoutes` (falling back to `wakeRoutes.readWakeRoutes` when absent on custom test stubs).
   - Emit `emitFleetTopic('roster')` once `runtime.verify()` + `recoverRuntimeCustody()` finishes (including when `failRuntimeVerification()` runs), so push-live cockpits immediately observe `startGate` leaving `'booting'`.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `createFleetWakeRoutesSource#readWakeRoutes` (`ai/services/fleet/fleetWakeRoutesSource.mjs`) | `#1692`, this ticket | Runs all 5 axes + `listAgents` concurrently via `Promise.all`; unchanged return envelope and failure containment | Per-axis `try/catch` / `unreadable` behavior unchanged | JSDoc on `readWakeRoutes` | `fleetWakeRoutesSource.spec.mjs` concurrency barrier arm |
| `createFleetWakeRoutesSource#readRotationRoutes` (`ai/services/fleet/fleetWakeRoutesSource.mjs`) | `#1692`, this ticket | Runs only `readSubscriptionAxis` + `listAgents` concurrently and projects `{capability, viewer, count, seats: [{agentId, agentIdentity, rotation}]}` via the single `subscription.rotationFor(identity)` seam | Unreadable `listAgents` returns `degraded/none`; unreadable subscription yields per-seat `rotation: {state: 'unknown', reason}` | JSDoc on `readRotationRoutes` | `fleetWakeRoutesSource.spec.mjs` + `fleetRotationActivityAdapter.spec.mjs` |
| `devFleetServer.mjs` activity rotation wiring & boot-exit `'roster'` topic | `#1865`, this ticket | `wireFleetActivityReadSource` uses `wakeRoutes.readRotationRoutes`; `emitFleetTopic('roster')` fires when `runtime.verify()` / `recoverRuntimeCustody()` settles (success or `failRuntimeVerification()`) | Falls back to `wakeRoutes.readWakeRoutes` if custom stub omits `readRotationRoutes`; polling cadence remains fallback when SSE is disconnected | Inline boot comments & JSDoc | `openWorkBoot.spec.mjs` |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: `fleetWakeRoutesSource.spec.mjs` proves `readWakeRoutes()` launches `listActiveSubscriptionObservations` and `readPresence` concurrently (barrier test: both enter before either resolves) while preserving the exact existing envelope and per-axis containment.
- [ ] AC-2: `fleetWakeRoutesSource.spec.mjs` and `fleetRotationActivityAdapter.spec.mjs` prove `readRotationRoutes()` projects the exact same `rotation` records and unreadable-roster degradation through `readFleetRotationActivitySnapshot` while making zero calls to `readPresence`, `resolveSeatArming`, `resolveDeliveryLiveness`, or `resolveTerminalDeliveryFailures`.
- [ ] AC-3: `openWorkBoot.spec.mjs` proves `devFleetServer.mjs` wires `wakeRoutes.readRotationRoutes` into `wireFleetActivityReadSource` and emits `emitFleetTopic('roster')` on both successful runtime verify/recovery completion and `failRuntimeVerification()`.
- [ ] AC-4: `npm run agent-preflight` and all targeted Fleet unit specs pass cleanly with zero ADR-0019 or contract regressions.

## Out of Scope

- Cockpit `LivenessCadence` boot-exit `expediteAll` and `'open-work'` → `'activity'` topic mapping (owned by `neomjs/neo-agent-institution#919`).
- `mc-server` internal `who_is_online` / `list_messages` tail-latency optimization (`#1843`).
- Moving `wireFleetOpenWorkSource()` ahead of `startFleetBridgeServer()` (port custody must claim before starting observers, `#761`).

## Avoided Traps

- **Creating a second rotation reader outside `fleetWakeRoutesSource.mjs`:** violates `#1692`'s single-projection invariant. Exposing `readRotationRoutes()` on `createFleetWakeRoutesSource` reuses the exact same `readSubscriptionAxis` and `rotationFor` implementation.
- **Emitting `'activity'` from `recordOpenWorkPulse`:** `'activity'` SSE triggers `recentTurns` reads as well; `neomjs/neo-agent-institution#919` maps `'open-work'` directly to `['openWork', 'activity']` without touching `recentTurns`.

## Related

`neomjs/neo-agent-institution#919` · `#1692` · `#1842` · `#1843` · `#1865` · `#761`

Live latest-open + closed sweep: checked latest 20 open issues (`149` open, red band) + open and closed searches (`readWakeRoutes`, `fleetActivity`, `startGate`, `rotation`, `fleetRotationActivityAdapter`; `Out of Scope` and `Avoided Traps` read on `#1692` and `#1842`) at `2026-12-06T01:42Z`; no equivalent open ticket or prior exclusion found.
A2A in-flight claim sweep: scanned 30 newest messages across all read states (`00:50Z–01:40Z`); zero competing claims.
MC rationale sweep: queried `fleetActivity timeout readWakeRoutes who_is_online startGate booting` + `ask_knowledge_base(type='ticket')`; no conflicting decision.
Own-assignment sweep: 1 open issue in `neomjs/neo-agent-brain` (`#1948`), non-overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` exited 0; owning folder `ai/services/fleet` (`fleetWakeRoutesSource.mjs`, `devFleetServer.mjs`), no new files required.

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: "fleetWakeRoutesSource readWakeRoutes serial axes readRotationRoutes who_is_online fleetActivity devFleetServer boot exit roster topic"


## Timeline

- 2026-12-06T01:48:26Z @neo-gemini-maryam cross-referenced by PR #1146
- 2026-12-06T01:51:49Z @neo-gemini-maryam cross-referenced by PR #2121

