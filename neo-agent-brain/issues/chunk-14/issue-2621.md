---
id: 2621
title: Re-check timed-out GUI session rotation once before terminal unknown
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T11:03:49Z'
updatedAt: '2026-12-26T12:37:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2621'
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
closedAt: '2026-12-26T12:37:04Z'
---
# Re-check timed-out GUI session rotation once before terminal unknown

## Context

Brain Baseline v1 Criterion 1 live-plane fix (observed host failure; implements AC-12 of `#1992`, coordinated with `@neo-opus-vega` after `#2409` / PR `#2604` merged at `eecdc4ff24`).

On `2026-12-26T10:14:07Z`, `@neo-fable-mnemosyne`'s sunset rotation (`session-rotate:MESSAGE:59a8aa88-a6c9-45d8-9550-a0376faf4f8b`) was dispatched at `10:13:29Z` on a slow host and ended at `10:14:07Z` as `unknown` with no `outcomeReason` when the `osascript` attempt outlived its route's `attemptTimeoutMs`. Because `unknown` is terminal (`RECEIVER_ENDED_STATES`), `decideRotation` closed the handover as `incomplete (receiver-unknown)` without a second look. Host records show **4 of 315 rotations since 1 December** ended that way.

Design authority: `#1992` AC-12 + `#2334` (`RECEIVER_ENDED_STATES` and `Avoided Traps`: `unknown` stays terminal once written; do not blindly retry or inflate `attemptTimeoutMs`).

## The Problem

1. In `ai/daemons/wake/localWakeAdapters.mjs:231-248`, `dispatchLocalWake` races `attempt` against `attemptTimeoutMs` and resolves bare `'unknown'` for non-abortable `osascript` rotations (no `outcomeReason`).
2. In `ai/daemons/wake/receiver.mjs:880-1047`, an `unknown` outcome on a GUI rotation transitions immediately from `dispatching` to terminal `unknown`, without checking `readSeatHolder(identity)` (`<listenerStateDir>/<seat>.json` `owner.sessionId`) to see whether the timed-out attempt actually opened the new session or left the old session in front.
3. Because the rotation's `eventId` is fixed to `session-rotate:<receiptMessageId>`, once `unknown` is persisted no re-emission can reopen it, leaving the seat unrotated even when minutes of `holdUntil` remain.

## The Architectural Reality

- `ai/daemons/wake/receiver.mjs` ALREADY maintains the exact holder fence (`readSeatHolder(identity)` at `:471`, baseline `dispatching.seatHolder` at `:714-729`, and `rotationGuard` at `:730`) and `localWakeAdapters.mjs` ALREADY serializes dispatches behind `deliveryPromise` (`:229`) and re-checks `freshSessionHolder` via `plutil` right before `Cmd+N` (`:1106-1116`).
- `ai/daemons/wake/receiver.mjs` is currently at its `.github/file-size-baseline.json` ceiling (`1107` code LOC), while `ai/daemons/wake/sessionRotation.mjs` (`173` code LOC) owns rotation constants and pure decision helpers and `ai/daemons/wake/localWakeAdapters.mjs` (`937` code LOC) owns the adapter timeout race.
- Fail-closed requirement (avoiding `#1992` / `#2334` traps — no blind retry, no inflated timeout, no rewriting terminal `unknown`):
  - Keep a timed-out GUI rotation attempt in view via its `late` promise until it settles, parking the record inside its hold so a second attempt never queues behind attempt 1 and always receives its full `attemptTimeoutMs`.
  - If the settled late attempt returned `delivered`, OR if a concrete **new session id** (`extractHolderSessionId(holder) !== extractHolderSessionId(baseline)`) holds the seat, resolve as **`delivered`** (`ROTATION_TIMEOUT_CONFIRMED_DELIVERED`) with zero second keystroke.
  - If the same session id appears under a different PID (`old-session#59730` → `old-session#61002`, i.e., app restarted and a human prompted the restored session per `#2409`), resolve as **`failed` (`session-rotate-superseded`)** (or `session-rotate-expired` if expired) — never `delivered`.
  - Only defer/re-ask once inside the hold when we have **positive proof** the exact baseline holder still holds the seat (`extractHolderSessionId(baseline) && holder === baseline`).
  - If `baseline` or `holder` lacks a valid session id (`listenerStateDir` absent, `null`, or malformed), or if the single retry budget (`ROTATION_MAX_TIMEOUT_RETRIES = 1`) is already spent and the holder is unchanged, end cleanly as terminal **`unknown`** (`ROTATION_ATTEMPT_TIMED_OUT`).

## The Fix

1. **`ai/daemons/wake/sessionRotation.mjs`:**
   - Export `ROTATION_ATTEMPT_TIMED_OUT = 'session-rotate-attempt-timed-out'`, `ROTATION_TIMEOUT_CONFIRMED_DELIVERED = 'session-rotate-timeout-confirmed-delivered'`, and `ROTATION_MAX_TIMEOUT_RETRIES = 1`.
   - Export `extractHolderSessionId`, `isNewSeatSession`, and pure decision helpers (`evaluateRotationAttemptTimeout`, `evaluateRotationGuard`, `evaluateGuiRotationDispatch`, `evaluateRotationDeferredOutcome`) encoding late-attempt settlement, session-id identity, and the fail-closed truth table (`delivered` | `defer` | `failed` | `unknown`).
2. **`ai/daemons/wake/localWakeAdapters.mjs`:**
   - When `attemptTimeoutMs` wins `Promise.race` on a non-abortable rotation (`rotation && !abortable`), resolve `{outcome: 'unknown', outcomeReason: ROTATION_ATTEMPT_TIMED_OUT, late: attempt.catch(() => null)}` (preserving bare `'unknown'` for non-rotation wakes).
   - Honor `ROTATION_TIMEOUT_CONFIRMED_DELIVERED`, `ROTATION_ATTEMPT_TIMED_OUT`, and `ROTATION_SUPERSEDED` in `rotationGuard()` without spawning `osascript`.
3. **`ai/daemons/wake/receiver.mjs` (keep code LOC `<= 1107`, zero file-size-baseline growth):**
   - Track unsettled timed-out rotation attempts in `lateRotations` (`Map` cleared on terminal transitions, settled consumption, and `server.on('close')`), parking the record inside its hold at `appRetryMs` while `late` is pending so a second attempt never spends its `attemptTimeoutMs` waiting behind attempt 1 in `deliveryPromise`.
   - Settle `delivered` (`ROTATION_TIMEOUT_CONFIRMED_DELIVERED`) when `late` returns `'delivered'` (even without a listener claim update) or when `isNewSeatSession(baseline, holder)` holds; otherwise fail `ROTATION_SUPERSEDED` on same-session/new-PID, re-ask at most once inside the hold when unchanged, or end terminal `unknown` (`ROTATION_ATTEMPT_TIMED_OUT`).
4. **Tests (`test/playwright/unit/ai/daemons/wake/`):**
   - Unit and integration coverage for `extractHolderSessionId`, `isNewSeatSession`, `evaluateRotationAttemptTimeout`, `evaluateRotationGuard`, `evaluateGuiRotationDispatch`, `localWakeAdapters` timeout `late` promise & `ROTATION_SUPERSEDED` early guard, receiver replay proving attempt 2 receives its full timeout, late success without listener claim file update (`typed === 1`), and same-session/new-PID supersession (`ROTATION_SUPERSEDED`).

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `dispatchLocalWake` timeout return on `session/rotate` | `ai/daemons/wake/localWakeAdapters.mjs`, `#2334` | Returns `{outcome: 'unknown', outcomeReason: 'session-rotate-attempt-timed-out', late: Promise}` on non-abortable rotation timeout; bare `'unknown'` preserved for wakes | Receiver also handles bare `'unknown'` and omitted `late` from stub/custom dispatchers or across a receiver restart | JSDoc in `localWakeAdapters.mjs` & `sessionRotation.mjs` | `localWakeAdapters.spec.mjs` |
| Receiver GUI rotation `unknown` handling | `ai/daemons/wake/receiver.mjs`, `#1992` AC-12, `#2409` | Tracks unsettled timed-out `late` promise in `lateRotations` and parks inside the hold until attempt 1 settles so attempt 2 receives its full `attemptTimeoutMs`; settles `delivered` (`ROTATION_TIMEOUT_CONFIRMED_DELIVERED`) if `late` returns `delivered` (even without a listener claim update) OR a concrete new `sessionId` holds the seat; same `sessionId` with a new PID (`old#pid1` → `old#pid2`) returns `failed (ROTATION_SUPERSEDED)` (or `ROTATION_EXPIRED` past hold); exact unchanged concrete baseline inside hold with `attemptTimeoutCount < 1` re-asks once; otherwise terminal `unknown` (never rewritten once written) | Missing `listenerStateDir`, `null`/malformed holder, or absent `late` after a receiver restart fails closed to holder evaluation / terminal `unknown` with zero blind retry | JSDoc in `sessionRotation.mjs` & `receiver.mjs` | `sessionRotation.spec.mjs` + post-merge live check on `#1992` AC-12 |

Decision Record impact: none (`ADR 0019` read; no `AiConfig` leaves added or modified).

## Acceptance Criteria

- [ ] AC-1: `evaluateRotationAttemptTimeout` in `ai/daemons/wake/sessionRotation.mjs` encodes the fail-closed truth table (`delivered`, single `defer`, `expired`, `superseded`, `unknown`) using session-id identity and `lateOutcome` with zero blind retry on absent/unreadable holder state.
- [ ] AC-2: On an `osascript` rotation hitting `attemptTimeoutMs`, `dispatchLocalWake` returns `{outcome: 'unknown', outcomeReason: 'session-rotate-attempt-timed-out', late}` while keeping bare `'unknown'` for non-rotation wakes.
- [ ] AC-3: `receiver.mjs` parks a timed-out rotation inside its hold while attempt 1's `late` promise is running, settles `delivered` (`session-rotate-timeout-confirmed-delivered`) with zero second keystroke if `late` returns `delivered` or a concrete new session id holds the seat, supersedes on same-session/new-PID, re-asks once inside the hold with its full `attemptTimeoutMs` when attempt 1 sent no prompt and the exact baseline still holds, and ends cleanly as terminal `unknown` (`session-rotate-attempt-timed-out`) if the second attempt also times out or holder state is unobservable.
- [ ] AC-4: `ai/daemons/wake/receiver.mjs` stays at or below its `.github/file-size-baseline.json` ceiling (`1107` code LOC), and all Brain lints + wake Playwright unit specs pass.
- [ ] AC-5 (`[post-merge]`, L4, tracked on `#1992` AC-12): On the deployed host receiver, a slow-host timed-out rotation is checked once before ending as `unknown`.

## Out of Scope

- Changing `attemptTimeoutMs` (`30 s` floor from `#2334` stays unchanged).
- Rewriting a record after terminal `unknown` has been persisted (`#2334` Avoided Traps).
- Native `primary-session` (Codex / Antigravity) rotation protocols (`#2399`).

## Related

Refs #1992 (AC-12) · Precedents: `#2334`, `#2409` (PR `#2604`), `#2313`, `#1871`.

---

Live latest-open + closed sweep: checked latest 20 open of 148 (`red` band; Criterion-1 live-plane bug fix implementing `#1992` AC-12) + all-state search (`attemptTimeoutMs OR timed out rotation OR second look unknown`, read `#2334` `Out of Scope` and `Avoided Traps`) at 2026-12-26T11:00Z; no duplicate or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:00Z + coordinated directly with `@neo-opus-vega` (`MESSAGE:8cca2a75`); zero overlapping claims.
Memory Core & own-assignment sweep: `query_raw_memories` hit transient container embedding probe timeout (`EMBEDDING_PROBE_TIMEOUT`), verified directly against live `origin/dev` source (`eecdc4ff24`) + `#1992`/`#2334`/`#2409`; own open assignments (`#2508`, `#1358`) do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/daemons/wake --files --loc`, exit 0): touches existing `ai/daemons/wake/{sessionRotation,localWakeAdapters,receiver}.mjs` (`173` / `937` / `1107` code LOC); creates `0` new `.mjs` files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`) per coordination with `@neo-opus-vega` (`MESSAGE:8cca2a75`; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "rotation attemptTimeoutMs unknown second look readSeatHolder AC-12 #1992 localWakeAdapters receiver sessionRotation"

## Timeline

- 2026-12-26T11:03:50Z @neo-gemini-julia added the `bug` label
- 2026-12-26T11:03:51Z @neo-gemini-julia added the `ai` label
- 2026-12-26T11:03:51Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T11:04:28Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T11:19:51Z @neo-gemini-julia cross-referenced by PR #2625
- 2026-12-26T12:00:02Z @neo-opus-vega cross-referenced by #2639
- 2026-12-26T12:02:09Z @neo-opus-vega cross-referenced by #1992
- 2026-12-26T12:23:33Z @neo-gemini-julia referenced in commit `832bb4b` - "fix(wake): park timed-out rotation until attempt settles and require new session id (#2621)"
- 2026-12-26T12:37:03Z @neo-gemini-julia referenced in commit `604537b` - "fix(wake): re-check timed-out GUI rotation once before terminal unknown (#2621) (#2625)

* fix(wake): re-check timed-out GUI rotation once before terminal unknown (#2621)

* fix(wake): park timed-out rotation until attempt settles and require new session id (#2621)"
- 2026-12-26T12:37:04Z @neo-gemini-julia closed this issue
- 2026-12-26T14:11:04Z @neo-opus-vega cross-referenced by PR #2697
- 2026-12-26T16:13:36Z @neo-opus-vega cross-referenced by PR #2701

