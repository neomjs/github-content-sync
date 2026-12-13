---
id: 2155
title: Emit roster SSE push when a late bounded presence read settles
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T22:43:10Z'
updatedAt: '2026-12-07T01:03:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2155'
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
closedAt: '2026-12-07T01:03:46Z'
---
# Emit roster SSE push when a late bounded presence read settles

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Live operator report on `neo-local-agent-os` (2026-12-06): after a transient `who_is_online` delay past `4000 ms`, Fleet Manager stays stuck showing `presence unobservable · presence read still pending after 4000 ms` (and `0 started · 13 UNKNOWN`) for **5+ minutes**, even when the late `who_is_online` call succeeds seconds later.

**Ownership:** `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

- Live latest-open + closed sweep: checked latest 25 open of 142 (`red` band) + open/closed searches (`boundRosterRead`, `rosterRetainedMaxAgeMs`, `PUSH_LIVE_SWEEP_MS`, `/fleet/events`, `presence read still pending`; `Out of Scope` / `Avoided Traps` read on #1865, #1586, #1468) at `2026-12-06T22:40Z`; no open issue covers late presence settlement invalidation or the 2-minute vs 5-minute horizon mismatch.
- A2A claim sweep: `list_messages({status: 'all', limit: 30})` checked at `2026-12-06T22:40Z`; no active `[lane-claim]` or `[lane-intent]` on `boundRosterRead.mjs` / `devFleetServer.mjs` presence invalidation.
- MC sweep: `"presence read still pending after 4000 ms 0 started UNKNOWN roster sweep"`, 5 results + KB ticket sweep (`#31`, `#53`), no prior exclusion found.
- Own-assignment sweep: 1 open (`#1230`), none overlapping.
- Structure map (`npm run ai:structure-map -- --files --loc`): `ai/services/fleet/{boundRosterRead,FleetManager,devFleetServer,fleetServer}.mjs` own bounded presence retention and SSE topic emission.

## The Problem

Two independently valid mechanisms (`#1586` and `#1865`) collide into a 5-minute (or repeating) degraded latch:

1. **Retention horizon assumes 1-minute polling (`ai/services/fleet/FleetManager.mjs:1178-1180, 1213-1224`):**
   - `AiConfig.fleet.rosterRetainedMaxAgeMs` defaults to **`120_000 ms` (2 minutes)** (`ai/configBase.mjs:665`), with explicit JSDoc: *"the cockpit reads the roster once a minute, so a late answer has to outlive the gap to the next read"*.
2. **Live SSE push widens cockpit roster polling to 5 minutes (`neomjs/neo-agent-institution` `apps/agentos/util/LivenessCadence.mjs:50, 289-295`):**
   - When `/fleet/events` SSE is connected (`pushLive === true`), `LivenessCadence.intervalsFor()` widens `roster` polling from `60_000 ms` to **`PUSH_LIVE_SWEEP_MS = 300_000 ms` (5 minutes)** because `roster` is listed in `PUSH_TOPIC_READS`.
3. **Late-settled presence never emits a `roster` push topic (`ai/services/fleet/boundRosterRead.mjs:40-42` + `FleetManager.mjs:1219-1223` + `devFleetServer.mjs`):**
   - When `who_is_online` crosses `4000 ms`, `boundRosterRead` rejects immediately (`presence read still pending after 4000 ms`) while letting the underlying promise run on to call `writeRetained(payload, nowMs())`.
   - `writeRetained` refreshes `this.retainedPresenceSnapshot` silently — **it never calls `emitFleetTopic('roster')`**.
   - Additionally, on container restart (`fleet-server` startup at `21:21:49.595Z`), `fleetServer.mjs` logged `[FleetServer] wake push lane: not-armed: plane admission refused (plane unreachable (Error))` and stopped without retrying, so `devFleetServer.mjs:365-378` (`fleetWakeStreamConsumer`) receives no plane `wake` frames either.
4. **Result:** Even if the late `who_is_online` settles 1 second after the `4000 ms` timeout, the cockpit does not re-read `roster` for `300 s`. By the time the 5-minute safety sweep fires, `nowMs() - retained.settledAtMs` is `~299 s > 120 s` (`boundRosterRead.mjs:53`), so the retained snapshot has already expired! If the next sweep also crosses `4000 ms`, the cockpit stays latched in `presence unobservable` across every 5-minute cycle until manual Refresh/Reconnect.

## The Architectural Reality

- `ai/services/fleet/boundRosterRead.mjs:36-43` already tracks `let late = false` and runs `call.then(payload => { writeRetained?.(payload, nowMs()); settled('answered') })`.
- `ai/services/fleet/FleetManager.mjs:1213-1224` wires `writeRetained` on `fleetPresenceStatus`, and `ai/services/fleet/devFleetServer.mjs:296-306` already exposes `emitFleetTopic('roster', observedAt)` onto `FleetManager` / bridge listeners.
- Design authority: `"**Push for latency, poll for truth.** This module owns the latency half's server side"` (`ai/services/fleet/fleetWakeFanout.mjs:6-11`, `#1865`) + `"the cockpit reads the roster once a minute, so a late answer has to outlive the gap to the next read"` (`ai/services/fleet/FleetManager.mjs:1179-1180`, `#1586`).

## The Fix

1. **Emit `roster` SSE invalidation when a late bounded read settles (`ai/services/fleet/boundRosterRead.mjs` + `FleetManager.mjs` + `devFleetServer.mjs`):**
   - Pass `late` (or an `onLateAnswer(payload, settledAtMs)` callback) from `boundRosterRead` when `call` resolves **after** `timeoutMs` elapsed (`late === true`) and `writeRetained` accepted a valid snapshot.
   - In `devFleetServer.mjs`, wire that callback to `emitFleetTopic('roster', payload.generatedAt ?? settledAtMs)` so any connected cockpit immediately re-fetches `fleetRoster` (hitting the freshly retained snapshot in `< 5 ms`) instead of sitting degraded for `300 s`.
   - Do **not** emit on fast (in-bound) answers — only on late recovery after a timeout, avoiding self-amplifying SSE loops.
2. **Audit `AiConfig.fleet.rosterRetainedMaxAgeMs` vs `PUSH_LIVE_SWEEP_MS`:**
   - Keep `AiConfig.fleet.rosterAxisTimeoutMs` (`4000 ms`) unchanged (per `#1586` Avoided Traps).
   - Document clearly in `FleetManager.mjs` / `configBase.mjs` that late-settlement push invalidation delivers recovery within seconds while `rosterRetainedMaxAgeMs` remains the honest staleness ceiling for fallback retention.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `boundRosterRead` (`ai/services/fleet/boundRosterRead.mjs`) | Axis timeout + late settlement | Invokes optional `onLateAnswer(payload, settledAtMs)` only when `late === true` and `call` resolves | No callback wired → unchanged behavior; late rejection emits nothing | JSDoc | `boundRosterRead.spec.mjs` |
| `devFleetServer` `/fleet/events` `roster` topic (`ai/services/fleet/devFleetServer.mjs`) | `FleetManager#fleetPresenceStatus` late recovery | Emits `roster` topic once when a timed-out presence read settles with valid agents | No SSE listeners → no-op; never emits on fast in-bound reads (zero feedback loop) | JSDoc | `devFleetServer` / `FleetManager` unit spec |

Decision Record impact: none — completes the existing `#1865` push-for-latency contract without changing wire schemas or ADR-0019 config topology.

## Acceptance Criteria

- [ ] When `boundRosterRead` rejects at `timeoutMs` (`FLEET_AXIS_TIMEOUT`) and the underlying `read()` subsequently resolves, `writeRetained` stores the payload and `onLateAnswer` fires exactly once; when `read()` settles before `timeoutMs` or rejects late, `onLateAnswer` does not fire.
- [ ] `FleetManager#fleetPresenceStatus` + `devFleetServer.mjs` emit `emitFleetTopic('roster')` on late presence recovery (valid `Array.isArray(payload?.agents)`), so a connected `/fleet/events` client receives a `roster` invalidation immediately after the late `who_is_online` resolves.
- [ ] Regression test verifies zero SSE feedback loop: an ordinary in-bound `fleetRoster` read triggered by the `roster` push event does **not** emit another `roster` event.
- [ ] `AiConfig.fleet.rosterAxisTimeoutMs` remains `4000 ms` (never raised to mask slow plane calls).

## Out of Scope

- Fixing `identityFoundingStorage.mjs` `FOUNDING_ROWS` SQL latency (tracked separately as the `mc-server` scan fix).
- Changing Institution's `PUSH_LIVE_SWEEP_MS` (`300_000 ms`) cadence in `LivenessCadence.mjs`.
- Re-arming Docker `fleet-server` startup wake push retry when `mc-server` boots after `fleet-server` (can be tracked separately if still observed).

## Avoided Traps

- **Emitting `roster` on every `writeRetained` (including fast answers):** Would create an infinite SSE loop (`roster` push → cockpit calls `fleetRoster` → `writeRetained` → `roster` push). Emit strictly when `late === true` (i.e., after a caller actually received a timeout/degraded response or retained fallback).
- **Raising `rosterAxisTimeoutMs` above `4000 ms`:** Explicitly rejected in `#1586` because a hung plane must not stall the roster read.

## Related

- Predecessors: #1865 (PR #1868), #1586, #1468

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9
Retrieval Hint: "boundRosterRead late settlement emitFleetTopic roster PUSH_LIVE_SWEEP_MS 300000 rosterRetainedMaxAgeMs 120000"

## Timeline

- 2026-12-06T23:58:04Z @neo-gemini-julia cross-referenced by PR #2159
- 2026-12-07T00:04:58Z @neo-gemini-julia cross-referenced by PR #2161
- 2026-12-07T04:59:15Z @neo-gemini-maryam cross-referenced by #2178
- 2026-12-07T05:26:46Z @neo-gemini-maryam cross-referenced by PR #2181

