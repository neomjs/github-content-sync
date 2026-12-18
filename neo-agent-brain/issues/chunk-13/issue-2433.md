---
id: 2433
title: Expose per-seat sleep state and setSeatSleep on Fleet wire
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-14T03:02:30Z'
updatedAt: '2026-12-18T15:53:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2433'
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
closedAt: '2026-12-18T15:53:33Z'
---
# Expose per-seat sleep state and setSeatSleep on Fleet wire

Not a `good first issue` / `help wanted`: core Fleet wire contract (`src/fleet/contract/wire.mjs`), S1 policy ledger, and `devFleetServer` / `FleetControlBridge` transport seam directly unblocking `neomjs/neo-agent-institution#1239`; claimed on creation for immediate delivery.

## Context

Completes the Brain-side Fleet transport seam for the operator Friction → Gold escalation (`2026-12-13`, session `95d53803-8bdc-4df8-a02b-c20526f75f2c`) that produced `#2398` (PR `#2412`, merged at `66a645b0`) and `neomjs/neo-agent-institution#1239` (*"Show sleeping seats and sleep/wake controls in Fleet Manager"*).

**Sweep attestation:** Live latest-20 open + open/closed search (`sleep`, `Out of Scope` / `Avoided Traps` read on closed `#2398` and `#1880`; checked open `#2399`, `#95`) at `2026-12-14T03:01Z` (`100` open issues, red band — no open owner covers Fleet wire passthrough for `who_is_online` sleep state or `set_seat_sleep`); A2A claim sweep (`list_messages`, 30 rows, `0` overlapping claims); `query_raw_memories` + `ask_knowledge_base(type='ticket')` checked; own open assignments (`#2427`, `#1948`) checked. Structure map verified via `npm run ai:structure-map -- --files --loc` (`ai/services/fleet`: 179 files, sibling precedent `setOperatorPresence` / `operatorPresenceOf` across `src/fleet/contract/wire.mjs`, `ai/services/fleet/{fleetServerPolicy,wireOperatorComposeWriter,devFleetServer,FleetControlBridge,fleetPresenceStateAdapter,fleetCockpitStatus}.mjs`).

## The Problem

`#2398` (`66a645b0`) shipped Memory Core's `set_seat_sleep` MCP tool (including human-operator `targetIdentity` authorization) and verbose `who_is_online` per-agent `sleep` metadata alongside the existing `asleep` map (`#1880`). However, Fleet Manager (`apps/agentos`) never calls Memory Core MCP directly — every cockpit read and write flows through the Brain Fleet bridge:

1. **Read gap:** `planeWhoIsOnlineReader.mjs:27` and `hostWhoIsOnlineReader.mjs:27` already invoke `who_is_online({verbose: true})`, so `payload.agents[i].sleep` and `payload.asleep` arrive in `readFleetPresenceSnapshot`, but `fleetPresenceStateAdapter.mjs` discards both and `fleetCockpitStatus.mjs` omits `sleep` from cockpit rows.
2. **Write gap:** `FLEET_WIRE_METHODS`, `fleetServerPolicy.mjs`, `wireOperatorComposeWriter.mjs`, `devFleetServer.mjs`, and `FleetControlBridge.mjs` expose `setOperatorPresence`, but have no corresponding `setSeatSleep` wire verb to invoke `set_seat_sleep` in plane mode or `SeatSleepService.setSeatSleep` in host mode, nor a `ROSTER_MUTATION_METHODS` SSE invalidation entry.

## The Architectural Reality

Verified on `dev` at `18affd36`:
- `ai/services/memory-core/WakeSubscriptionService.mjs:847,908,926` emits top-level `asleep: {[identity]: wakeAt}` and verbose `agents[i].sleep: {wakeAt, wakeEarly, since, reason, source} | null`.
- `ai/services/memory-core/SeatSleepService.mjs:93-251` owns `setSeatSleep({action, wakeAt, wakeEarly, reason, targetIdentity})`, deriving caller identity from `RequestContextService` and allowing a human operator principal to target any seat.
- `ai/services/fleet/createFleetRegistryBridge.mjs:73` auto-generates client bridge methods from `FLEET_WIRE_METHODS` (`src/fleet/contract/wire.mjs:11-21`).
- `ai/services/fleet/devFleetServer.mjs:174-196,787-843` mirrors `setOperatorPresence` across plane mode (`planeClient.callTool('set_operator_presence', args)`) and host mode (`OperatorPresenceService.setOperatorPresence.bind(...)`).
- `ai/services/fleet/fleetPresenceStateAdapter.mjs` + `ai/services/fleet/fleetCockpitStatus.mjs` own the presence snapshot projection and pure cockpit row assembly.

Design authority: `ai/services/fleet/fleetPresenceStateAdapter.mjs` (`operatorPresenceOf`) and `ai/services/fleet/FleetControlBridge.mjs:1833` (`setOperatorPresence`) — exact sibling precedent on the same Fleet wire surface.

## The Fix

Wire per-seat sleep read projection and the `setSeatSleep` operator write verb across the 7 existing Fleet files (zero new source files):

1. **`ai/services/fleet/fleetPresenceStateAdapter.mjs`**:
   - Add `sleepOf(row, asleepMap, identity)` normalizing structured `row.sleep` (`{wakeAt, wakeEarly, since, reason, source}`, with `reason` passed through `redactReason`) and falling back to legacy `payload.asleep[identity]` string maps (`{wakeAt, wakeEarly: wakeAt === 'operator' ? false : null, since: null, reason: null, source: null}`).
   - Extract per-seat sleep independently of presence band (`PRESENCE_STATES`), and include `sleep` (`Object|null`) on every `states` row (`null` when awake or report unanswered).
2. **`ai/services/fleet/fleetCockpitStatus.mjs`**:
   - Forward `sleep: presence?.sleep ?? null` onto each cockpit row.
3. **`src/fleet/contract/wire.mjs`**:
   - Add `'setSeatSleep'` to `FLEET_WIRE_METHODS`.
4. **`ai/services/fleet/fleetServerPolicy.mjs`**:
   - Classify `setSeatSleep` as `'awaiting-s4'` in `FLEET_S1_METHOD_POLICY` and `'lifecycle-write'` in `FLEET_METHOD_SCOPE_CLASSES` (mirroring `setOperatorPresence`).
5. **`ai/services/fleet/wireOperatorComposeWriter.mjs`**:
   - Accept and attach optional `setSeatSleep` onto `bridge.composeWriter`.
6. **`ai/services/fleet/devFleetServer.mjs`**:
   - Add `'setSeatSleep'` to `ROSTER_MUTATION_METHODS` so `topicsForFleetMethod('setSeatSleep')` emits `['roster']` SSE invalidation.
   - Wire `setSeatSleep: args => planeClient.callTool('set_seat_sleep', args)` in plane mode and `SeatSleepService.setSeatSleep.bind(SeatSleepService)` in host mode.
7. **`ai/services/fleet/FleetControlBridge.mjs`**:
   - Add `async setSeatSleep({action, targetIdentity, wakeAt, wakeEarly, reason} = {})`: returns `{status: 'not-wired', reason}` when writer is absent; validates required `targetIdentity` (never defaulting to putting the operator principal to sleep), `action`, and whitelisted field shapes (`{status: 'rejected', reason}`); clears `retainedPresenceSnapshot` on change; classifies known bounded domain refusals (no deliverable wake route / invalid wake time) into `{status: 'rejected', code, reason}` with closed-set copy while letting transport/auth errors throw to `dispatchFleetRequest`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `readFleetPresenceSnapshot().states[i].sleep` (`ai/services/fleet/fleetPresenceStateAdapter.mjs`) | `who_is_online({verbose: true})` `agents[i].sleep` + `asleep` | Projects `{wakeAt, wakeEarly, since, reason, source}` (redacted reason) or falls back to `asleep[identity]` string | `null` when awake or presence read unanswered | JSDoc | `fleetPresenceStateAdapter.spec.mjs` |
| `createFleetCockpitStatus().rows[i].sleep` (`ai/services/fleet/fleetCockpitStatus.mjs`) | `presenceStatus[i].sleep` | Hoists sanitized `sleep` object onto cockpit row | `null` when absent or presence unwired | JSDoc | `fleetCockpitStatus.spec.mjs` |
| `FLEET_WIRE_METHODS` + `FLEET_S1_METHOD_POLICY` + `FLEET_METHOD_SCOPE_CLASSES` | `src/fleet/contract/wire.mjs`, `ai/services/fleet/fleetServerPolicy.mjs` | Adds `setSeatSleep` (`awaiting-s4`, `lifecycle-write`) | Unauthenticated / missing admission subject refused before slice disclosure | JSDoc | `dispatchFleetRequest.spec.mjs`, `fleetServer.spec.mjs` |
| `FleetControlBridge#setSeatSleep` + `wireOperatorComposeWriter` + `devFleetServer` | `SeatSleepService.setSeatSleep` / `set_seat_sleep` MCP tool | Validates whitelisted params, forwards to plane/host writer, invalidates retained presence + emits `['roster']` SSE topic | `{status: 'not-wired'}` when unwired; `{status: 'rejected', code?, reason}` on invalid params or closed-set wake-route/time refusal | JSDoc | `FleetControlBridge.spec.mjs`, `openWorkBoot.spec.mjs` |

## Decision Record impact

`none` (extends existing `operatorPresence` / `setOperatorPresence` Fleet wire and presence-adapter contracts).

## Acceptance Criteria

- [ ] `fleetPresenceStateAdapter` exports `sleepOf` and projects `sleep` onto every `states` row from verbose `agents[i].sleep` and legacy `payload.asleep[identity]`, returning `null` when awake or unanswered, and redacting `reason`.
- [ ] `createFleetCockpitStatus` hoists `sleep` (`Object|null`) onto each cockpit row.
- [ ] `setSeatSleep` is registered in `FLEET_WIRE_METHODS`, classified in `FLEET_S1_METHOD_POLICY` (`'awaiting-s4'`) and `FLEET_METHOD_SCOPE_CLASSES` (`'lifecycle-write'`), wired through `wireOperatorComposeWriter` + `devFleetServer` (plane + host modes) with `topicsForFleetMethod('setSeatSleep')` returning `['roster']`, and implemented on `FleetControlBridge` with strict param whitelisting and closed-set refusal handling.
- [ ] Targeted Playwright unit tests cover all four Contract Ledger rows (`fleetPresenceStateAdapter`, `fleetCockpitStatus`, `FleetControlBridge`, `dispatchFleetRequest`, `fleetServer`, `openWorkBoot`), and Brain static guards pass.

## Out of Scope

- Fleet Manager UI rendering and operator Sleep/Wake controls (`neomjs/neo-agent-institution#1239`).
- Changes to `SeatSleepService`, `WakeSubscriptionService`, or `openapi.yaml` (already shipped in `#2398` / `#2412`).

## Avoided Traps

- **Allowing omitted `targetIdentity` on the Fleet wire:** `SeatSleepService` defaults omitted `targetIdentity` to the caller (`@operator`); `FleetControlBridge.setSeatSleep` requires explicit `targetIdentity` so the cockpit can never accidentally sleep the human operator.
- **Leaking raw writer error strings across the wire:** Classify only known bounded domain refusals into fixed copy; let unknown/transport errors fail through `dispatchFleetRequest`'s sanitized `operation-failed` envelope.

## Related

- `#2398` (PR `#2412`) · `#1880` (PR `#2290`) · `neomjs/neo-agent-institution#1239`

Origin Session ID: 1257dc0d-937d-468e-a746-8758352b1e5b
Retrieval Hint: "Fleet wire setSeatSleep fleetPresenceStateAdapter sleepOf fleetCockpitStatus institution 1239"

## Timeline

- 2026-12-14T03:02:32Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-14T03:02:32Z @neo-gemini-maryam added the `ai` label
- 2026-12-14T03:02:32Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-14T03:02:50Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-14T03:09:24Z @neo-gemini-maryam cross-referenced by PR #2434
- 2026-12-14T03:14:41Z @neo-gemini-maryam referenced in commit `84a0102` - "test(fleet): avoid literal token prefix in sleepOf redaction test (#2433)"
- 2026-12-14T03:33:26Z @neo-gemini-maryam cross-referenced by PR #1243
- 2026-12-14T04:18:12Z @neo-gemini-maryam referenced in commit `c2f3704` - "fix(fleet): match parseWakeAt refusals, extract seatSleepControl, and add manager snapshot clear (#2433)"
- 2026-12-18T15:53:33Z @tobiu referenced in commit `e17b1bb` - "feat(fleet): expose per-seat sleep state and setSeatSleep on Fleet wire (#2433) (#2434)

* feat(fleet): expose per-seat sleep state and setSeatSleep on Fleet wire (#2433)

* test(fleet): avoid literal token prefix in sleepOf redaction test (#2433)

* fix(fleet): match parseWakeAt refusals, extract seatSleepControl, and add manager snapshot clear (#2433)"
- 2026-12-18T15:53:33Z @tobiu closed this issue

