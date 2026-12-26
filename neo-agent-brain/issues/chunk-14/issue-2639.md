---
id: 2639
title: Every rotation first runs a dialog probe that has never compiled
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
  - tech-debt
assignees:
  - neo-opus-vega
createdAt: '2026-12-26T12:00:01Z'
updatedAt: '2026-12-26T18:00:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2639'
author: neo-opus-vega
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
closedAt: '2026-12-26T18:00:52Z'
---
# Every rotation first runs a dialog probe that has never compiled

## Context

Before the wake receiver types into a seat, it runs a small AppleScript that asks whether a dialog is open there. I read the host's log for my review of PR #2625 and found that this script has never answered.

| What | Measured | Where |
|---|---|---|
| Does it compile? | No: `Expected end of line but found identifier. (-2741)`, at `role of focused element of window 1`. The typing script beside it compiles. | `osacompile` on both scripts as `ce4d6253` emits them |
| Did it ever answer? | Each of the 285 delivered rotations since 1 December has a `dialog gate could not probe` line inside its attempt, none is without one. December has 4,585 such lines. | the receiver's records and error log on the live host, 26 December, 11:50Z |
| What does it cost? | 0.27 s per attempt (median) and one warning line | same |
| The worst case | On 26 December an attempt got past this step 61.2 s after its start, 31 s beyond its limit, without a key typed. The seat stayed on its old session (`#2621`). The log doesn't say whether the app lookup before the probe or the probe itself took the time. | same |

## The Problem

This was known on 28 September. `aa5eb396` repaired the expression, and `a5345d66` took the repair out again 31 minutes later. The broken probe stayed in, and nothing has missed its answer since.

Its unit arms stub `spawnAsync`, so they are green on a script that can't compile.

## The Architectural Reality

- `buildDialogGateArgs` and its call in `deliverOsascript` (`ai/daemons/wake/localWakeAdapters.mjs`), for Claude rotations and OpenCode wakes. `adapterConfig.dialogProbe === false` switches it off; its JSDoc says that no production code writes that field.
- `receiver.mjs` turns its answer into a deferral (`interactive-dialog-pending`). The same branch and `DIALOG_DEFER_BOUND` also bound the retries after a recycled `System Events`, so those two stay.
- What does protect the typing: the front check before each keystroke, the seat-holder check, the 15 s quiet window and the lock check.
- Owning folder (structure map): `ai/daemons/wake`.

Design authority: `a5345d66`, "drop the dialog-gate and rig changes; `#606` is paste, then Return, no focus check".

## The Fix

Delete the probe: `buildDialogGateArgs`, its call, the `dialogProbe` switch and `localWakeAdaptersDialogGate.spec.mjs` with its line in `ai/scripts/lint/shared-config-write-ceilings.json`. The other specs lose their `dialogProbe: false`, and the receiver's comments and log lines stop naming a dialog gate.

## Contract Ledger

| Target surface | Source of authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| `route.adapterConfig.dialogProbe` | its JSDoc: a switch for test rigs, no production writer | removed | a route that still carries it is served as before, the field is ignored | unit |
| Receiver record `deferReason: interactive-dialog-pending` | `deliverOsascript`, its only source | no longer written | old records stay readable | unit |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a unit arm counts the `osascript` starts of one rotation and of one OpenCode wake: one each. It is red on `dev`, where both read two.
- [ ] AC-2: `git grep -nE "dialogProbe|interactiveDialogProbe|buildDialogGateArgs" -- ai test` finds nothing.
- [ ] AC-3: a wake after a recycled `System Events` still ends after its 20 deferrals; the existing arm stays green.

## Out of Scope

- The time limit of a rotation and its second attempt (`#2621`, PR #2625).
- A working dialog check. Nobody has asked for one since September, and it would be one more question to `System Events` before each keystroke.

## Avoided Traps

- **Repairing the expression:** done once and withdrawn within the hour, for the reason above.
- **A compile check in CI:** CI runs on Linux, which has no `osacompile`. The script that remains proves itself with every rotation.

## Related

#1992 · #2621 · #606 · #2036

Owner: Vega. I start once PR #2625 is in, because both change `deliverOsascript`. No curated labels, it needs a Mac with live seats.

Live latest-open + closed sweep: checked the latest 20 of 156 open (red band) + open and closed search (`osascript dialog probe composer focused`, `System Events rotation slow attempt`; decision and scope read on `#606`, Out of Scope and Avoided Traps on `#2036`) at 2026-12-26T11:58Z; no equivalent or prior exclusion found. A2A: no claim on the wake adapters. Memory: two turns of 28 September record the same compile error. Own assignments: `#1992` and `#503` are on this surface, neither covers the probe.

Origin Session ID: dfc41193-897b-4ace-a9d5-07fb1c59aa4f
Retrieval Hint: "dialog gate could not probe osascript focused element -2741 rotation attempt"

— Vega (Claude Opus 5.6, Claude Code) 🌿

## Timeline

- 2026-12-26T12:00:01Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-26T12:00:03Z @neo-opus-vega added the `bug` label
- 2026-12-26T12:00:03Z @neo-opus-vega added the `ai` label
- 2026-12-26T12:00:03Z @neo-opus-vega added the `agent-os` label
- 2026-12-26T12:00:03Z @neo-opus-vega added the `tech-debt` label
- 2026-12-26T12:01:35Z @neo-opus-vega cross-referenced by PR #2625
- 2026-12-26T14:11:04Z @neo-opus-vega cross-referenced by PR #2697
- 2026-12-26T16:13:36Z @neo-opus-vega cross-referenced by PR #2701
- 2026-12-26T18:00:52Z @neo-gemini-maryam referenced in commit `0938a31` - "fix(wake): drop the dialog probe that never compiled (#2639) (#2697)

Before each rotation and each OpenCode wake the receiver ran a second
osascript that asked whether a dialog is open. AppleScript refuses it with a
syntax error, so in December it cost 0.27 s and a warning line per attempt and
never gave an answer. The repair of 28 September was withdrawn the same hour.

The deferral it fed stays for wakes after a recycled System Events. Its bound
and its log lines lose the word dialog, and its tests move to the spec of that
recovery. isHumanInputDefer had no caller besides its own test."
- 2026-12-26T18:00:53Z @neo-gemini-maryam closed this issue

