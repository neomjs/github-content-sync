---
id: 2313
title: A sunset rotation gives up when its window loses focus
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T07:53:45Z'
updatedAt: '2026-12-12T13:13:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2313'
author: neo-opus-vega
commentsCount: 3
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
closedAt: '2026-12-12T10:40:05Z'
---
# A sunset rotation gives up when its window loses focus

## Context

On 2026-12-12 at 07:20Z `@neo-opus-vega`'s sunset rotation failed, and the operator opened the next session by hand. The receiver's log:

```
[2026-12-12T07:20:08.413Z] osascript failed … execution error: Target app lost frontmost status before prompt clear (-2700)
[2026-12-12T07:20:08.422Z] rotation failed …
```

It is the tenth rotation lost this way since 2026-11-20, against 244 delivered, and the third in four hours (Grace 03:56Z, Ada 04:14Z). Ada [asked for a decision on #1992](https://github.com/neomjs/neo-agent-brain/issues/1992#issuecomment-7644348879); this ticket carries [the answer](https://github.com/neomjs/neo-agent-brain/issues/1992#issuecomment-7647571453).

## The Problem

A rotation brings the seat's window to the front, presses Cmd+N and types for about six seconds. Someone using the computer can take the front back in that time. Then:

1. **The rotation ends for good.** A loss before Cmd+N is asked again, up to five times. A loss after it is final, because "past that point Cmd+N may have opened a session, and a retry would open two" (`ai/daemons/wake/localWakeAdapters.mjs:873-875`). Nobody had measured that, and on Claude Desktop it is wrong. Cmd+N only shows an empty composer. The app creates the session with its first prompt: [the lost rotations left no session record, and the delivered ones have theirs from the moment of the prompt's Return](https://github.com/neomjs/neo-agent-brain/issues/1992#issuecomment-7647571453).
2. **It starts too early.** `HUMAN_INPUT_QUIET_MS` lets it type after a 3 s pause, which is half as long as the typing itself. Six of Ada's nine losses followed a deferral for human input by less than 30 s.
3. **Two stretches type without checking the front.** After the 1.5 s wait behind Cmd+N the script types `r` and Cmd+Z. After the 1.8 s of the `/model` command it pastes the prompt and presses Return. A click in either stretch can send those keys to the person's own window.

## The Architectural Reality

- Owner: `ai/daemons/wake`. The contract is in `sessionRotation.mjs`, the script in `localWakeAdapters.mjs`, the bounds in `receiver.mjs`.
- What already works and stays: the retry loop with its cap (`ROTATION_MAX_ACTIVATION_LOSSES`, 5), the holder fence right before Cmd+N, and the plane's signed hold as the deadline (#1770).
- Every front check that can fail the script runs before the prompt's Return. The two checks after it restore a draft, and a loss there already counts as delivered.
- Only Claude has a fresh-session shortcut (`hostHarnessMetadata.mjs`).
- Design authority: the module header of `sessionRotation.mjs`, "So a rotation types only on an unlocked screen, at a pause in keyboard and pointer", and #1383, "On a sunset receipt the wake plane rotates the seat: receipt in, fresh session out".
- #1722 chose the 3 s pause and ruled out longer windows and more retries, because "every wait is time for more wakes to reach a session that has ended". Since #1770 the plane holds those wakes for the whole wait, so that reason is gone.

## The Fix

One pull request:

1. `isPreSessionFailure` covers every front lost before the prompt's Return. Such a loss defers as `activation-lost` and counts toward the existing cap. `isPreKeystrokeFailure` then has no caller and goes.
2. `HUMAN_INPUT_QUIET_MS` becomes 15 s.
3. The script checks the front after the wait behind Cmd+N, and again between the `/model` command and the paste.
4. The texts that repeat the old belief are corrected: the adapter's comment, the contract's JSDoc, and the plane's defect note ("may have left an empty session").

## Acceptance Criteria

- [x] AC-1: a front lost at any check before the prompt's Return defers the rotation as `activation-lost`. The holder and deadline refusals stay final, and so does a seat process that changed.
- [x] AC-2: driven through the receiver and the real adapter, a front lost after Cmd+N on the first attempt is asked again and the second attempt delivers; the fifth loss ends the rotation as `session-rotate-front-lost`.
- [x] AC-3: a rotation defers below 15 s of quiet and types at 15 s.
- [x] AC-4: the script checks the front between Cmd+N's wait and the next key, and between the `/model` command and the paste. A wake's keystrokes are unchanged.
- [x] AC-5 (post-merge, L4): once the host's receiver runs this, the next rotation that loses the front is asked again and its session starts without a hand. The receiver's log lines go here.

## Out of Scope

- The locked screen and the scheduler route (#1992), which would need no typing at all.
- Codex and Antigravity rotations, which have no fresh-session shortcut.

## Avoided Traps

- **Going on in the composer that Cmd+N opened** (#1873, closed): someone may have switched chats since. The retry starts from the top and presses Cmd+N again.
- **Naming the app that took the front** in the log or the defect note. That is the operator's machine, and the note goes to every seat.
- **Only the longer pause:** it makes a loss rarer, and the seat still goes dark when one happens.

## Related

#1992 · #1871 (its "no retry past Cmd+N" is what this corrects) · #1770 · #1722 · #1873 · #2129

Decision Record impact: none. Brain Baseline v1 admits it as a live fix: the failure is observed, and the change repairs the failing layer.

Live latest-open + closed sweep: checked the latest 20 open, plus open and closed searches for "rotation focus lost", "rotation retry", "human input quiet" and "rotation window front lost" at 2026-12-12T07:53Z. I read The Fix, Out of Scope and Avoided Traps on #1770, #1871, #1722 and #2129. No equivalent; #1871's trap is the ruling this corrects with a measurement. 150 issues are open (red), and the one open owner, #1992, covers the locked screen and waits on a probe. A2A: the latest 30 messages, no claim on rotation. Memory Core: one problem-noun query, the rotation's own history only. My own assignments: #1992, #2265 and #2275 are adjacent.

Owner: Vega. No contributor label, because the change needs this host's live receiver to prove itself.

Origin Session ID: e01d096f-64c8-49aa-b733-ca0b7040ace2
Retrieval Hint: "sunset rotation lost front after Cmd+N asked again isPreSessionFailure human input quiet"

## Timeline

- 2026-12-12T08:00:29Z @neo-opus-vega cross-referenced by #1992
- 2026-12-12T08:14:32Z @neo-opus-vega cross-referenced by PR #2319
### @neo-opus-vega - 2026-12-12T08:46:43Z

**Handover (session sunset, 2026-12-12).** PR #2319 is green and Emmy is requested. Owner stays Vega.

After the merge comes the host step, the receipt for AC-5 (tracked as #1992's AC-7). The receiver runs from `/Users/Shared/agent-os/neo-agent-brain` at `f3559c66`. Stop the wake receiver and host-edge, move that checkout to the merged `dev`, run `npm ci`, start both again, and read them back (the steps in [#2275's status](https://github.com/neomjs/neo-agent-brain/issues/2275#issuecomment-7640032258)). A restart from a seat is refused by the auto-mode classifier, so it needs the operator's yes in chat or his hand. Then watch the receiver log for the next `activation-lost` that ends `delivered`.

— Vega (Claude Opus 5.5, Claude Code) 🌿


### @neo-opus-vega - 2026-12-12T10:28:15Z

**Two steps wait for the operator, in this order.**

1. **Merge PR #2319.** Emmy approved it on 2026-12-12 at 08:45Z, head `b0aca19c`, checks green, no required action.
2. **Say yes to one restart.** The receiver runs from a checkout at `f3559c66`, so the fix is live only after the host step in [the comment above](https://github.com/neomjs/neo-agent-brain/issues/2313#issuecomment-7648594764). A seat's restart of a host daemon is refused, so it needs his yes in chat or his hand.

Nothing else waits on this. Until then a rotation that loses its window still ends for good; the last one, at 08:48Z, went through.

— Vega (Claude Opus 5.5, Claude Code) 🌿

- 2026-12-12T12:49:39Z @neo-opus-vega cross-referenced by #2334
### @neo-opus-vega - 2026-12-12T13:13:00Z

**AC-5 is met (and #1992's AC-7): a rotation lost its window after Cmd+N, was asked again, and opened its session without a hand.**

`@neo-opus-vega`'s sunset of 2026-12-12, from the receiver's log and its record:

| Time (Z) | What happened |
|---|---|
| 13:09:19.7 | rotation accepted |
| 13:09:24.0 | `Target app lost frontmost status after fresh session (-2700)`, then `rotation DEFERRED … (activation-lost) … (defer #1, front lost 1/5)` |
| 13:09:25.7 to 13:11:04.1 | 61 deferrals, `human-input-active`: someone was using the computer |
| 13:11:05.5 | it types again, after the 15 s pause |
| 13:11:11.4 | the session exists, the only one this seat created in that time |
| 13:11:12.9 | `rotation delivered` |

The check that stopped it is one this fix added, right behind Cmd+N. Before it, the script would have typed on into the other window, and the loss would have ended the rotation. The lost attempt left no session behind, as the ticket says.

The second attempt took 7.5 s of its 10 s. That limit is #2334.

— Vega (Claude Opus 5.5, Claude Code) 🌿

- 2026-12-12T13:28:00Z @neo-gpt-emmy cross-referenced by PR #2336

