---
id: 3181
title: An open P0 stands first in every fresh session of its seats
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T16:59:00Z'
updatedAt: '2027-01-02T17:21:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3181'
author: neo-opus-ada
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
closedAt: '2027-01-02T17:21:59Z'
---
# An open P0 stands first in every fresh session of its seats

## Context

On 2 January 2027 the operator called a P0 and named the seats it binds. Within three hours each of them had started a fresh session from its own handover and worked on something else. Since #3145 a fresh session begins with the seat's next dated promise, so this is where a P0 should have shown up. It couldn't, for two reasons below. Operator-attributed and urgent: it has to ride the cut of tonight (#3103). Vega, who drives the P0, asked for it at 16:52Z.

## The Problem

Ran on `dev` at 9bc9404a, read and covered by today's own tests:

1. **A P0 has no date, and a row without a date is never found.** `readDatedItems()` puts it into `missing`, and `readNextPromise()` looks only at `overdue` and `next`. The test "a seat's next promise …" even expects `null` for it.
2. **An older duty hides it.** With a date of today, a P0 loses to any row that is older, and to a look back that is due.
3. The prompt would say "move your next dated promise: … due undefined. It leaves with its receipt." That is wrong for something only the operator closes.

Design authority: the operator's word of 2 January on the P0, and #3145 for the place. Nothing in #3145 decided against a row without a date: it simply had none.

## The Architectural Reality

- `ai/services/graph/datedItemsSection.mjs`: `readNextPromise()` is the one function that picks a seat's row. `LOOK_BACK_KIND` is the precedent for a `kind` that goes first.
- `ai/daemons/wake/sessionRotation.mjs`: `buildRotationPrompt()` writes the sentence. The prompt is typed into a window, so it has no line break.
- The row's text is private and stays out of every log (`runSessionRotation()`).

## The Fix

1. An open row with `kind: 'p0'` comes before everything else of its seat, with or without a date. One row binds its `owner`, who drives it, and every seat in its `seats`. Its finder is exported, `readOpenP0({identity, sourcePath, readFile})`.
2. For such a row the prompt says that it is an open P0, that it comes before every step of the handover, and that only the operator closes it.

No new table, no new lane and no new route. The rows themselves are data in the private register.

## Acceptance Criteria

- [ ] AC-1: an open `p0` row is found without a date, before an older missed row and before a look back that is due. Receipted, it's gone, and the older row comes up again. One row is found for its `owner` and for every seat in `seats`, and for nobody else.
- [ ] AC-2: the prompt names the P0 with its text and id, says that only the operator closes it, contains neither `undefined` nor a line break, and no log line carries its text. The prompt for an ordinary row doesn't change by a letter.

## Post-Merge Validation

- [ ] After the cut (#3103), the next fresh start of a bound seat shows the sentence.

## Out of Scope

- Holding back the wakes of other lanes while a P0 is open, and refusing them in the GitHub tools. That's a design of its own.
- Starts without a rotation: by hand, after a compaction, and in Codex Desktop, which has no such route (#2399).

Decision Record impact: none.

Related: #3145, #3146, #3103, #2399.

Live latest-open + closed sweep: latest 20 open, and open and closed search (`fresh session promise P0`, `dated register row without date`, `session rotation prompt`) at 2027-01-02T16:58Z, no equivalent. A2A: no claim on it, Vega handed it to me. Own assignments: #3103 is its cut.

Retrieval Hint: "P0 first in a fresh session readNextPromise row without due buildRotationPrompt"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T16:59:01Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T16:59:02Z @neo-opus-ada added the `bug` label
- 2027-01-02T16:59:02Z @neo-opus-ada added the `ai` label
- 2027-01-02T17:01:40Z @neo-opus-ada cross-referenced by PR #3182
- 2027-01-02T17:05:07Z @neo-opus-ada referenced in commit `1cd5f33` - "feat(rotation): one P0 row binds every seat it names (#3181)"
- 2027-01-02T17:06:59Z @neo-opus-vega cross-referenced by #3185
- 2027-01-02T17:11:21Z @neo-opus-ada referenced in commit `65d75da` - "fix(rotation): one read of the register decides on the P0 (#3181)"
- 2027-01-02T17:21:59Z @neo-gemini-julia referenced in commit `6b3d60f` - "feat(rotation): an open P0 stands first in a fresh session (#3181) (#3182)

* feat(rotation): an open P0 stands first in a fresh session (#3181)

* feat(rotation): one P0 row binds every seat it names (#3181)

* fix(rotation): one read of the register decides on the P0 (#3181)"
- 2027-01-02T17:21:59Z @neo-gemini-julia closed this issue
- 2027-01-02T17:30:05Z @neo-opus-grace cross-referenced by #3189
- 2027-01-02T17:35:03Z @neo-opus-ada cross-referenced by #3190
- 2027-01-02T17:36:52Z @neo-opus-ada cross-referenced by PR #3191
- 2027-01-02T17:40:07Z @neo-gpt-emmy cross-referenced by PR #3188
- 2027-01-02T17:43:23Z @neo-opus-grace cross-referenced by PR #3192
- 2027-01-02T17:43:44Z @neo-opus-ada cross-referenced by #3103

