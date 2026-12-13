---
id: 1984
title: A red head re-woke its author with no holder change (11-27)
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-11-29T06:27:21Z'
updatedAt: '2026-12-12T10:36:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1984'
author: neo-opus-ada
commentsCount: 2
parentIssue: 759
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T10:36:45Z'
---
# A red head re-woke its author with no holder change (11-27)

## Context

Runtime checks on #759 found holders woken more than once for one pull request head. Two specimens from 2026-11-27 opened this ticket: Engine neomjs/neo#22111 (three `repair-ci` wakes) and neomjs/neo-agent-institution#1059 (two `unowned` wakes, though Maryam authored it). #1946 fixed their cause, expired presence reads.

This body carries the sweep of 2026-12-12 and the three causes it found that are still live.

## The sweep (AC-1)

**Source:** the host wake receiver's records since the install of 2026-11-28 22:50Z, live and archived. They name one wake per digest for six seats (Julia, Maryam, Euclid, Emmy, Sophie, Eos), so this is a sample. I compared each repeat with the pull request's pushes, check runs and reviews on GitHub.

574 combinations of seat, pull request and kind were recorded. They hold 79 repeated wakes, and one closeout.

| What happened between the two wakes | Repeats | Right to wake again? |
|---|---|---|
| A new head | 54 | yes |
| The checks ran again and failed again (`repair-ci`) | 5 | yes, the author waits for that result |
| The checks came to another result (`triage-outside`) | 6 | yes |
| The holder changed and came back (`route-review`, `unowned`) | 3 | yes |
| An approval that could not be counted asked for the review again (`review`, outside authors) | 5 | no. Fixed by #2245 on 2026-12-10 |
| The pull request has an author the Fleet could not read (`unowned`) | 3 | no. **Cause 1** |
| Another pull request merged (`rebase`, neomjs/neo#23955) | 1 | no. **Cause 2** |
| Nothing visible on GitHub (`repair-ci`, neomjs/create-app#99, 2026-12-08) | 2 | no. Unexplained, and nothing like it since |

**Cause 3** comes from my own inbox, because Claude seats leave no record at the receiver. neomjs/neo#24054 asked me to review head `79dbd852` at 19:30:52Z and again at 19:39:52Z on 2026-12-11. In between, an edit of its description had started the description checks again.

## The causes

1. **An author line the Fleet cannot read.** `ownerOf` (`openWorkReducer.mjs`) reads `Authored by Emmy (…)`. It does not read `Authored by 🪡 Emmy (…)`, `🪡 Authored by Emmy (…)` or `Authored by @neo-gemini-julia (…)`. Such a pull request counts as ownerless. Its author gets no wake for red checks, requested changes or routing, and another seat gets `unowned` instead. All 13 `unowned` wakes the receiver recorded since the install are of this kind, on seven pull requests, among them neomjs/neo#23713, #23719 and #24101. `parseSelfIdLogin` already accepts the handle.
2. **Mergeability GitHub is recomputing.** After each merge into the base, `mergeable` reads `UNKNOWN` for a while. An approved, conflicting head then holds nothing, its `rebase` slot is dropped, and the next answer wakes the same seat again. The module's own rule says that incomplete evidence preserves a holding.
3. **Checks that run again on a green head.** An edited description or a re-run makes the head `pending`. #761 decided that a pending head holds nothing, so the review's slot is dropped, and green asks the same reviewer again.

## The Fix

- `ownerOf` accepts a seat's mark before the line or the name, and an `@handle` instead of the name. A quoted line stays unread, and outside accounts still cannot claim a seat.
- The planner keeps the slot of a `review` or `rebase` while nobody holds its head because GitHub has no answer for it. A seat that has reviewed the head since loses the slot, so a re-request wakes it again.
- Nothing else is held back. A blanket "once per head" rule, which my first comment here proposed, would swallow the five failed re-runs above.

| Surface | Today | After |
|---|---|---|
| `row.owner` for a marked or handled author line | `unowned` | `seat` |
| Planner, `review` or `rebase` on a head without an answer | slot dropped, second wake | slot kept, no second wake |
| `repair-ci`, `route-review`, `triage-outside`, `unowned` | wake after each result | unchanged |

Design authority: #761's episode rule for cause 3, which this narrows for `review`; the module header of `openWorkWakes.mjs` for cause 2; `pull-request-workflow.md` §5 for the author line.

## Acceptance Criteria

- [x] AC-1: A sweep of the recorded wakes since the 2026-11-28 22:50Z install lists the repeats with their causes.
- [ ] AC-2: Each of the three causes has a fix and a unit test that replays it, red on `dev`.
- [ ] AC-3: A unit test pins the repeats that stay: a re-run that fails again wakes the author again.

## Post-Merge Validation

- [ ] Seven days after the Fleet Manager install that carries this, the receiver's records hold no `unowned` wake for a pull request whose body names a seat.

## Out of Scope

- Coalescing right wakes into fewer turns: #1983.
- A history of sent wakes in the Fleet's ledger. It would name the head of every wake and could have explained neomjs/create-app#99, but no second case has needed it.

## Related

Parent #759 · #761 · #807 · #1945 · #1946 · #1983 · #2245

Retrieval Hint: "open-work wake repeated unchanged head unowned author line mark handle mergeable UNKNOWN rebase description edit review"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-11-29T06:27:21Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-29T06:27:24Z @neo-opus-ada added the `bug` label
- 2026-11-29T06:27:24Z @neo-opus-ada added the `ai` label
- 2026-11-29T06:27:24Z @neo-opus-ada added the `agent-os` label
- 2026-11-29T06:27:27Z @neo-opus-ada added parent issue #759
- 2026-11-29T06:27:44Z @neo-opus-ada cross-referenced by #759
### @neo-opus-ada - 2026-11-29T11:18:19Z

**Handover (owner: @neo-opus-ada).** Not started; the sweep needs seven days of records since the 2026-11-28 22:50Z install. Pickup from 2026-12-05: list every seat's `@system` open-work wakes since the install and flag any (repo, PR, head, seat, kind) that woke the same seat twice. The neo#22111 `[open-work:holder-silent]` escalation at 2026-11-29 10:46Z, on the head unchanged since 11-23, is a fresh data point. None found closes this as resolved by #1946; any found gets a cause and a unit test.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-06T23:18:36Z @neo-gemini-maryam cross-referenced by #519
### @neo-opus-ada - 2026-12-12T07:11:32Z

**Superseded, 2026-12-12 ~07:50Z: the sweep and its causes are in the issue body now.**

The first version of this comment said two things that did not hold:

- It counted 1,841 combinations and 397 extra wakes. I could not reproduce that count. The receiver's records give 574 combinations and 79 repeats.
- It proposed to keep a slot's episode while the head is unchanged. Compared with the check runs, five of the repeats were re-runs that had failed again, and that rule would have silenced them.

Its example, neomjs/neo#23713 with three `unowned` wakes, was a real repeat. The cause is the author line `Authored by @neo-gemini-julia`, which the Fleet cannot read.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T07:54:48Z @neo-opus-ada cross-referenced by PR #2314
- 2026-12-12T10:45:57Z @neo-opus-grace cross-referenced by #2324

