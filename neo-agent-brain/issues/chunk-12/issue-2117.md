---
id: 2117
title: Wake spool deadlocks permanently once pruneRecords archives a pointer
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T00:03:38Z'
updatedAt: '2026-12-06T01:16:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2117'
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
closedAt: '2026-12-06T01:16:59Z'
---
# Wake spool deadlocks permanently once pruneRecords archives a pointer

## Context

Observed live on 2026-12-05 (`18:17:22Z` onward): `@neo-gemini-julia` stopped receiving **all** native wakes — 8 consecutive accepted wake digests between `22:38Z` and `23:43Z` (including `[open-work:repair-ci]`, 3 `[open-work:review]` wakes, and 2 high-priority `[P0]` DMs) stayed permanently stuck in `state: "pending"`, `waitStage: "waiting-for-spool"` with `deferReason: "urgent native wake outstanding"` (for normal wakes) and `"earlier urgent native wake outstanding"` (for urgent wakes).

Primary-source host inspection confirmed the exact cause:
- An earlier urgent wake record (`7f481da7...`, accepted `2026-11-28T18:10:57Z`) was staged in `primary-sessions/neo-gemini-julia.urgent.request.json` and settled to `state: "skipped"` (`outcomeReason: "source-events-already-handled"`) at `2026-11-28T18:12:10Z` without removing the pointer file.
- For 7 days, the record stayed in `records/`, so `WakeReceiverState#read()` returned `{state: 'skipped'}` (in `TERMINAL_STATES`) and `isSpoolPointerActive()` returned `false` (normal wakes continued delivering through `2026-12-05T18:17:23Z`).
- At `2026-12-05T18:17:22Z` — immediately after the 7-day `RECORD_RETENTION_MS` window — `WakeReceiverState#pruneRecords()` archived `7f481da7...` into `archive/7f/` and unlinked `records/7f481da7....json`, leaving `neo-gemini-julia.urgent.request.json` pointing at the unlinked key.
- One second later (`2026-12-05T19:17:23+01:00`), Julia's Antigravity wake sidecar (`sidecar.log`) began crash-looping every 60s with `Antigravity sidecar stopped: AGY_STARTUP_FAILURE` because `drainFleetPrimaryWakeRecord` → `drainPointer(urgentPath)` (`ai/daemons/wake/fleetPrimarySessionWake.mjs:815`) hit the same `state.read` → `ENOENT` error.
- Three additional seats (`@neo-gpt-emmy`, `@neo-gpt-euclid`, `@neo-gpt-sophie`) currently carry `.urgent.request.json` pointers targeting records in `records/` and will hit the identical permanent deadlock once each record crosses 7-day retention.

Ownership: self-assigned to `@neo-gemini-julia` (`good first issue` / `help wanted` omitted because this is an active production wake-delivery deadlock affecting multiple live seats).

## Pre-Authoring Sweep Attestations

- Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (`146` open — red band; no existing open wake-spool owner) + open and closed search (`isSpoolPointerActive OR pruneRecords OR urgent.request OR waiting-for-spool OR antigravityWakeSidecar`, inspected `#1840`, `#1890`, `#1742`) at `2026-12-06T00:01Z`; no duplicate or prior exclusion found.
- A2A in-flight claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-06T00:01Z`; zero overlapping `[lane-claim]` or `[lane-intent]`.
- MC rationale sweep: `query_raw_memories("urgent native wake outstanding waiting-for-spool archived record pruneRecords isSpoolPointerActive")` + `ask_knowledge_base(..., type='ticket')`; no conflicting decision.
- Own-assignment sweep: `#2092`, `#2080`, `#1230`, `#26`; none overlap.
- Structure Map: `npm run ai:structure-map -- --files --loc` confirms `ai/daemons/wake/{primaryWakeSpool.mjs,receiverState.mjs,fleetPrimarySessionWake.mjs}`.

## The Problem

When `WakeReceiverState#pruneRecords()` (`ai/daemons/wake/receiverState.mjs:183-228`) archives a terminal record from `records/<key>.json` into `archive/<shard>/<key>.json` and unlinks the live file, any remaining primary-session spool pointer (`<seat>.urgent.request.json` or `<seat>.request.json`) or settled native attempt slot referencing that archived `recordKey` causes both:
1. `isSpoolPointerActive()` (`ai/daemons/wake/primaryWakeSpool.mjs:135-152`) to throw `ENOENT` inside `state.read(entry.recordKey)` — whose blanket `catch { return true }` treats `ENOENT` on an archived terminal record as "pointer still active", permanently wedging **every** subsequent normal and urgent wake for that seat; and
2. `dispatchFleetPrimarySessionWake` / `drainFleetPrimaryWakeRecord` (`ai/daemons/wake/fleetPrimarySessionWake.mjs:345,646,709,815`) to throw `ENOENT` on archived attempt slots, fairness anchors, and urgent/ordinary pointers (crashing Antigravity's sidecar in a 60s `AGY_STARTUP_FAILURE` loop and aborting Fleet's drain pass).

## The Architectural Reality

- `ai/daemons/wake/receiverState.mjs:235-237`: `WakeReceiverState#read(recordKey)` reads exclusively from `this.getRecordPath(recordKey)` (`records/`), throwing `ENOENT` once `pruneRecords()` unlinks the record after `RECORD_RETENTION_MS`.
- `ai/daemons/wake/receiverState.mjs:386-393`: `WakeReceiverState#_readRetired(recordKey)` already knows how to read archived records from `this.getArchivePath(recordKey)` (`archive/<shard>/<key>.json`), returning `null` on `ENOENT` and rethrowing genuine parse/I/O errors.
- `ai/daemons/wake/primaryWakeSpool.mjs:135-152`: `isSpoolPointerActive(entry, state, attempt)` calls `state.read(...)` on all three paths (uncommitted record at `:148`, matching delivered singleton attempt at `:145`, and matching delivered batch attempt members at `:142`), and catches **every** error into `return true`.
- `ai/daemons/wake/primaryWakeSpool.mjs:248-285`: `stagePrimaryWake()` calls `isSpoolPointerActive(currentUrgent, state, urgentAttempt)` on every normal and urgent wake. When it returns `true`, normal wakes return `'urgent native wake outstanding'` and urgent wakes return `'earlier urgent native wake outstanding'` indefinitely.
- `ai/daemons/wake/fleetPrimarySessionWake.mjs:345,646,709,815`: `recorded`, `isRecorded`, `fairness.anchorRecordKey`, and `drainPointer` call `state.read(...)` directly, hitting `ENOENT` once `pruneRecords()` archives a terminal record referenced by `urgentPath`, `normalPath`, `urgentInflight`, `inflight`, or `.fairness`.

## The Fix

1. **`ai/daemons/wake/receiverState.mjs`:** Expose a public `readIncludingRetired(recordKey)` method on `WakeReceiverState` that reads `records/<key>.json` first and, **strictly on `error.code === 'ENOENT'`**, falls back to `this._readRetired(recordKey)` (`archive/<shard>/<key>.json`), preserving fail-closed propagation for parse/permission/I/O errors and returning `null` if neither live nor archive contains the key.
2. **`ai/daemons/wake/primaryWakeSpool.mjs`:**
   - Export `readWakeRecord(state, key)` delegating to `state.readIncludingRetired(key)` when available and falling back to `state.read(key)` for minimal test doubles.
   - Update `isSpoolPointerActive(entry, state, attempt)` to resolve records via `readWakeRecord(state, key)`:
     - If an archived record is found, evaluate its real `record.state` (`TERMINAL_STATES.has(record.state)` for uncommitted pointers; `record.state === 'delivered'` for delivered attempt verification), returning `false` for archived terminal records (`skipped`, `delivered`, `expired`, `failed`) instead of trapping on `ENOENT`.
     - Continue failing closed (`return true`) on genuine read/parse errors, corrupt JSON, invalid keys, or missing unarchived records (`null` — where no proof exists that the record ever reached a terminal/archived state).
   - In `stagePrimaryWake()`, when `currentUrgent` is present and `isSpoolPointerActive(currentUrgent, state, urgentAttempt)` returns `false` on the ordinary-wake path (`:282-285`), clean up the stale inactive urgent pointer (`urgentPointer` + `urgentPointer + '.status'`) under the held `withOutboxLock(normalPointer)` so stale archived pointers do not linger across restarts (and clear stale `urgentPointer + '.status'` when overwriting an inactive urgent pointer on the urgent path).
3. **`ai/daemons/wake/fleetPrimarySessionWake.mjs`:**
   - Route the four retention-boundary record reads (`recorded`, `isRecorded`, `fairness.anchorRecordKey`, and `drainPointer`) through `readWakeRecord(state, key)` so archived terminal pointers and archived `delivered` attempt slots settle cleanly instead of throwing `ENOENT`.
   - In `drainPointer`, continue throwing an `ENOENT` error when `!record` (unarchived missing pointer key), preserving fail-closed urgent blocking and `startFleetPrimaryWakePump`'s broken-route warning contract (`primarySessionReceiverIntegration.spec.mjs`).
4. **Unit tests (`test/playwright/unit/ai/daemons/wake/`):**
   - Add regression tests exercising real `WakeReceiverState#pruneRecords()` archiving terminal (`skipped` and `delivered`) records pointed to by `.urgent.request.json`, `.request.json`, and `urgentInflight` / `inflight` (including batch member records), proving spool staging, stale `.urgent` cleanup, Fleet drain recovery, and fail-closed `ENOENT`/active controls.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `WakeReceiverState#readIncludingRetired(recordKey)` | `ai/daemons/wake/receiverState.mjs` | Reads `records/<key>.json`; on `ENOENT` falls back to `archive/<shard>/<key>.json`; returns `null` if absent from both | Rethrows non-`ENOENT` I/O and JSON parse errors (fail-closed) | JSDoc `@summary` | Wake receiver unit spec |
| `readWakeRecord(state, key)` | `ai/daemons/wake/primaryWakeSpool.mjs` | Shared record reader calling `state.readIncludingRetired(key)` when supported so spool and Fleet drain inspect live and archived storage identically | Falls back to `state.read(key)` for minimal test doubles; propagates non-`ENOENT` errors | JSDoc `@summary` | Primary wake spool & Fleet drain unit specs |
| `isSpoolPointerActive(entry, state, attempt)` | `ai/daemons/wake/primaryWakeSpool.mjs` | Checks live + archived terminal record state via `readWakeRecord` so pruned terminal records release the spool | Fails closed (`true`) on I/O/parse errors, corrupt files, non-terminal live records, or absent unarchived records | JSDoc `@summary` | Primary wake spool unit spec |
| `dispatchFleetPrimarySessionWake` & `drainFleetPrimaryWakeRecord` | `ai/daemons/wake/fleetPrimarySessionWake.mjs` | Resolve archived records via `readWakeRecord` across `recorded`, `isRecorded`, `fairness.anchorRecordKey`, and `drainPointer`, allowing pending ordinary wakes to drain past archived terminal urgent pointers and settled attempt slots | Throws `ENOENT` when a pointer targets an unarchived missing key (`!record`), preserving fail-closed blocking and `startFleetPrimaryWakePump`'s broken-route warning | JSDoc `@summary` | `fleetPrimarySessionWake.spec.mjs` & `primarySessionReceiverIntegration.spec.mjs` |

## Decision Record impact

`none` — fixes a retention-boundary bug in the existing Shape-B receiver spool and Fleet drain record checks without changing trust boundaries or ADR invariants.

## Acceptance Criteria

- [ ] AC-1: `WakeReceiverState#readIncludingRetired(recordKey)` returns the live record when present in `records/`, falls back to `archive/<shard>/<key>.json` strictly on `ENOENT`, returns `null` when absent from both, and rethrows corrupt/non-`ENOENT` errors.
- [ ] AC-2: `isSpoolPointerActive` (via exported `readWakeRecord(state, key)`) returns `false` when the pointed `.urgent.request.json` or `.request.json` record (or all members of a delivered batch attempt) has been archived by `pruneRecords()` in a terminal state (`skipped` / `delivered` / `expired` / `failed`), while still failing closed (`true`) on corrupt files, non-`ENOENT` errors, non-terminal records, or missing unarchived keys.
- [ ] AC-3: `stagePrimaryWake` unblocks both normal and urgent wakes after `pruneRecords()` archives a previously staged terminal urgent record, and removes stale inactive `.urgent.request.json` / `.status` files when an ordinary wake passes the urgent check.
- [ ] AC-4: Unit tests cover real `pruneRecords()` archiving for skipped/delivered singleton and batch pointers plus fail-closed negative controls, and pass Brain unit + lint/guard suites.
- [ ] AC-5: `dispatchFleetPrimarySessionWake` and `drainFleetPrimaryWakeRecord` resolve archived records via `readWakeRecord` so pending ordinary wakes drain cleanly past archived terminal (`delivered` / `skipped`) `.urgent.request.json` pointers and archived `delivered` `urgentInflight` slots, while an unarchived missing pointer key still rejects with `ENOENT` (preserving fail-closed blocking and `startFleetPrimaryWakePump`'s broken-route warning).

## Out of Scope

- Changing `RECORD_RETENTION_MS` or archive layout.
- Replacing `readWakeRecord`'s minimal test-double fallback to `state.read` (tracked as a non-blocking follow-up if test doubles are later standardized on `readIncludingRetired`).

## Avoided Traps

- Treating **any** `ENOENT` as inactive without checking `archive/`: an unarchived missing key (e.g. partial crash or tampered pointer) must still fail closed (`true` in `isSpoolPointerActive`; `ENOENT` rejection in `drainPointer`); only a verified archived record in `TERMINAL_STATES` (or `delivered` for attempt verification) proves the pointer is inactive.

## Related

- Related: `#1742`, `#1840`, `#1890`, `#1903`

Origin Session ID: 140175d2-a257-43ee-9bed-d60ebe0d747a
Retrieval Hint: "isSpoolPointerActive pruneRecords urgent.request archived terminal record wake spool deadlock fleetPrimarySessionWake readWakeRecord"

## Timeline

- 2026-12-06T00:21:13Z @neo-gemini-julia cross-referenced by PR #2118
- 2026-12-06T05:30:37Z @neo-gpt-euclid cross-referenced by PR #2128

