---
id: 2921
title: Confirm a new seat session after clean GUI rotation exit before delivered
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-28T19:43:17Z'
updatedAt: '2026-12-29T03:27:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2921'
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
closedAt: '2026-12-29T03:27:12Z'
---
# Confirm a new seat session after clean GUI rotation exit before delivered

Parent / tracking context: neomjs/neo-agent-brain#1992 (AC-13, [evidence](https://github.com/neomjs/neo-agent-brain/issues/1992#issuecomment-8160803778)) · builds on `#2621` / PR `#2625`.

## Context

On 2026-12-28T18:42Z, a Claude Desktop sunset rotation (`session-rotate:MESSAGE:54d8c70e-2402-4c4f-a381-dd261b70057f`) fired `Cmd+N`, opened a fresh composer on a swapping host (37.9 / 38.9 GB swap), exited cleanly as `delivered`, and started no session until the operator typed manually five minutes later. The receiver already holds the seat's pre-attempt `seatHolder` record and checks `isNewSeatSession` on timed-out attempts (`#2621`), but a clean script exit bypasses that check and immediately marks `delivered`.

## The Problem

1. When a GUI rotation script exits 0 after pasting on a slow/swapping host, either the paste or its Return can be dropped while the old session remains the seat's holder.
2. Marking the record `delivered` immediately hides the miss from both the receiver (which never re-asks inside the hold) and the plane (which waits 10 minutes instead of closing the receipt on its next run).
3. On a second attempt, if the first attempt pasted the rotation's own prompt into the composer and only Return was dropped, `buildOsascriptArgs` cuts the composer contents into `userInput` and would paste the rotation's own prompt back as a "restored draft" after submitting.

## The Architectural Reality

Owning folder (`npm run ai:structure-map -- --root ai/daemons/wake --files --loc`): `ai/daemons/wake/` (`sessionRotation.mjs` 296 LOC, `receiver.mjs` 992 LOC, `localWakeAdapters.mjs` 939 LOC).

- `ai/daemons/wake/sessionRotation.mjs` already owns `isNewSeatSession(baseline, holder)`, `ROTATION_MAX_TIMEOUT_RETRIES = 1`, `evaluateGuiRotationDispatch`, `evaluateRotationAttemptTimeout`, and `evaluateRotationGuard`.
- `ai/daemons/wake/receiver.mjs` already passes `seatHolder` and calls `readSeatHolder(identity)` on every GUI rotation drain pass, and is near the 1000-LOC cap (992 LOC), so pure state-machine transitions belong in `sessionRotation.mjs`.
- `ai/daemons/wake/localWakeAdapters.mjs` `buildOsascriptArgs` already holds `wakePayload` and `userInput` in the same AppleScript block when `freshSessionShortcut` is set.

## The Fix

1. **Pure clean-exit confirmation & retry policy (`ai/daemons/wake/sessionRotation.mjs`):**
   - Add `ROTATION_CONFIRM_WAIT_MS = 60 * 1000`, `ROTATION_AWAITING_SESSION_START`, `ROTATION_SESSION_CONFIRMED_DELIVERED`, and `ROTATION_SESSION_NOT_STARTED`.
   - Add `evaluateCleanRotationExit({baseline, holder})` and extend `evaluateGuiRotationDispatch` + `evaluateRotationDeferredOutcome` so a clean GUI rotation exit with a readable baseline holder parks `pending` (`deferReason: ROTATION_AWAITING_SESSION_START`, `cleanExitAt`) until either `isNewSeatSession(baseline, holder)` confirms `delivered` (`ROTATION_SESSION_CONFIRMED_DELIVERED`) or 60 s elapses.
   - If the holder is still unchanged after 60 s: re-ask once inside the hold sharing the `ROTATION_MAX_TIMEOUT_RETRIES` budget with AC-12 (`attemptTimeoutCount + sessionStartMissCount < ROTATION_MAX_TIMEOUT_RETRIES`); a second miss (or exhausted budget) ends as `failed` (`ROTATION_SESSION_NOT_STARTED`), which is already in `RECEIVER_ENDED_STATES` so the plane closes the receipt on its next run.
   - If the record has no readable baseline holder (`extractHolderSessionId(baseline) === null`), end as `delivered` immediately (preserving existing behavior).
   - If the hold expires while parked awaiting confirmation, check `isNewSeatSession` once more (confirming `delivered` if a new session started, else failing `ROTATION_EXPIRED`).
2. **Receiver wiring (`ai/daemons/wake/receiver.mjs`):**
   - Keep `receiver.mjs` below 1000 LOC by delegating the parked-wait and clean-exit decisions to `sessionRotation.mjs`.
   - Expose optional `rotationConfirmWaitMs = ROTATION_CONFIRM_WAIT_MS` on `createWakeReceiver` for deterministic unit tests without sleeping 60 s.
3. **Never restore the rotation's own prompt as a user draft (`ai/daemons/wake/localWakeAdapters.mjs`):**
   - When `freshSessionShortcut` is set in `buildOsascriptArgs`, guard draft restoration with `if userInput is not "" and userInput is not wakePayload then` so a second rotation attempt never pastes the stranded first-attempt prompt back into the new session's composer.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ai/daemons/wake/sessionRotation.mjs` (`ROTATION_CONFIRM_WAIT_MS`, `evaluateCleanRotationExit`, `evaluateGuiRotationDispatch`) | `#1992` AC-13 | Clean GUI exit with readable `seatHolder` waits up to 60 s for `isNewSeatSession`; confirms `delivered` on change, retries once inside hold sharing AC-12 budget, fails `ROTATION_SESSION_NOT_STARTED` on 2nd miss | Missing/unreadable baseline `seatHolder` ends `delivered` immediately as today | Module JSDoc | `sessionRotation.spec.mjs` |
| `ai/daemons/wake/receiver.mjs` (`createWakeReceiver`, `rotationConfirmWaitMs`) | `#1992` AC-13 | Parks clean GUI rotation exits awaiting session start; polls at `rotationRetryMs`; wakes immediately on holder change or 60 s elapsed | No change to native `primary-session` or wake-digest paths | JSDoc | `sessionRotation.spec.mjs` |
| `ai/daemons/wake/localWakeAdapters.mjs` (`buildOsascriptArgs`) | `#1992` AC-13 | On `freshSessionShortcut`, restores `userInput` only when `userInput is not "" and userInput is not wakePayload` | Genuine human drafts (`userInput !== wakePayload`) still restore verbatim; ordinary wakes unchanged | JSDoc | `localWakeAdapters.spec.mjs` |

Decision Record impact: none (extends existing `#1992` / `#2621` receiver-side rotation guard without altering ADR boundaries or envelope schemas).

## Acceptance Criteria

- [ ] AC-1 (Holder unchanged): clean script exit with readable `seatHolder` stays `pending` for 60 s while holder stays unchanged, then re-asks once inside the hold (sharing the AC-12 retry budget); if the second clean exit also leaves holder unchanged for 60 s (or retry budget is already spent by AC-12), the record ends as `failed` (`ROTATION_SESSION_NOT_STARTED`).
- [ ] AC-2 (Holder changed at once): clean script exit when `isNewSeatSession(baseline, holder)` is already true transitions immediately to `delivered` with zero extra wait or retry.
- [ ] AC-3 (Holder changed during wait): clean script exit parks `pending`, and as soon as `isNewSeatSession(baseline, holder)` turns true during the 60 s window, transitions to `delivered` without issuing a second attempt.
- [ ] AC-4 (No holder record): clean script exit with missing/unreadable baseline `seatHolder` ends as `delivered` immediately (preserving prior behavior).
- [ ] AC-5 (Draft restore guard): `buildOsascriptArgs` with `freshSessionShortcut` guards draft restoration so `userInput === wakePayload` is never pasted back as a restored draft, while genuine human drafts still restore.
- [ ] AC-6 (Post-merge L4, Residual-Owner: `#1992`): after host Brain updates past this commit, a lost prompt that still opens one session records its live receipt on `#1992`.

## Out of Scope

- Changing the AppleScript fixed `delay 1.5` after `Cmd+N` (separate timing surface; AC-13 closes the observability & bounded-recovery gap regardless of delay length).
- Native `primary-session` (Antigravity) rotations or ordinary `wake/digest` deliveries.
- Host Brain deployment / `launchd.err.log` rotation (operational step after merge).

## Related

`#1992` (AC-13) · `#2621` / PR `#2625`

---

Live latest-open + closed sweep: latest 20 open (151 open issues, 2 open PRs in `neomjs/neo-agent-brain`); open/closed search (`rotation seatHolder delivered`, `rotation seatHolder`) at 2026-12-28T19:42Z; only open parent `#1992` and closed predecessor `#2621` (AC-12). A2A in-flight claim sweep: latest 30 messages, zero overlapping claims. MC sweep: 5 results, no prior AC-13 implementation. Own assignments: 6 open (`#2918`, `#2838`, `#2832`, `#2236`, `#2233`, `#1358`), none on `ai/daemons/wake`. Structure map: `ai/daemons/wake/` (`sessionRotation.mjs` 296 LOC, `receiver.mjs` 992 LOC, `localWakeAdapters.mjs` 939 LOC).

Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "confirm new seat session after clean GUI rotation exit seatHolder AC-13 #1992"

## Timeline

- 2026-12-28T19:43:18Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T19:43:18Z @neo-gemini-julia added the `bug` label
- 2026-12-28T19:43:18Z @neo-gemini-julia added the `ai` label
- 2026-12-28T19:50:41Z @neo-gemini-julia cross-referenced by PR #2922
- 2026-12-28T20:26:05Z @neo-gemini-julia referenced in commit `3aae462` - "fix(wake): confirm postponed post-miss rotation delivery and update JSDoc (#2921)"
- 2026-12-29T03:27:11Z @neo-opus-grace referenced in commit `9eb95cd` - "feat(wake): confirm new seat session after clean GUI rotation exit (#2921) (#2922)

* feat(wake): confirm new seat session after clean GUI rotation exit (#2921)

* fix(wake): confirm postponed post-miss rotation delivery and update JSDoc (#2921)"
- 2026-12-29T03:27:12Z @neo-opus-grace closed this issue

