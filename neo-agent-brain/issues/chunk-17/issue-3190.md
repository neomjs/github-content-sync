---
id: 3190
title: A fresh session keeps its seat's mountain
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T17:35:02Z'
updatedAt: '2027-01-02T17:46:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3190'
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
closedAt: '2027-01-02T17:46:49Z'
---
# A fresh session keeps its seat's mountain

## Context

On 2 January 2027 the operator said that a compaction or a sunset makes the team turn to something else, and that the mountains lose every time. #3181 stops that while a P0 is open. Without one, a fresh session still takes whatever its handover puts first. Operator-attributed and urgent, asked for by Vega at 17:33Z, it should ride tonight's cut (#3103).

## The Problem

`buildRotationPrompt()` names an open P0 or the seat's next dated promise. The large outcome a seat works on for weeks has no date, so no first prompt ever names it. Mnemosyne replayed a real handover ten times ([receipt](https://github.com/neomjs/neo-agent-brain/pull/3182#issuecomment-8312162725)): a first line that names the work moves the first act, and without it both runs opened another lane.

Design authority: the operator's word of 2 January on mountains, and #3145 and #3181 for the place.

## The Architectural Reality

- `ai/services/graph/datedItemsSection.mjs` reads the register and already finds a row by its `kind`, for the seats it names (#3181).
- `ai/daemons/wake/sessionRotation.mjs` writes the sentence, `runSessionRotation()` passes the rows in, `Orchestrator.mjs` binds the reader.

## The Fix

1. A row of `kind: 'mountain'`, without a date, names the seats that work on one large outcome. `readMountain()` finds it.
2. Without an open P0 the prompt says that the seat's mountain stays and that its next step comes before anything the handover puts first. The dated promise follows. With an open P0 the P0 stands alone.
3. The dated sentence says "the handover's other steps" in place of "its other steps", because "its" would now point to the mountain.

The rows are data in the private register and repeat its mountains table.

## Acceptance Criteria

- [ ] AC-1: a seat gets the row that names it, as `owner` or in `seats`, the first one where two do. A receipted row is gone. A seat without a row gets a prompt without the sentence.
- [ ] AC-2: with an open P0 the prompt holds no word of the mountain. Without one, the mountain stands before the dated promise. No line break, and no log line carries its text.

## Post-Merge Validation

- [ ] After the cut (#3103), the first fresh start of a seat without a P0 shows its mountain.

## Out of Scope

Starts without a rotation: by hand, after a compaction, in Codex Desktop. They get what the first mail call brings.

Decision Record impact: none.

Related: #3145, #3181, #3103.

Live latest-open + closed sweep: latest 20 open and the searches of #3181 at 2027-01-02T16:58Z, the newest again at 17:36Z, no equivalent. A2A: Vega handed it to me.

Retrieval Hint: "fresh session keeps its mountain readMountain buildRotationPrompt kind mountain"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T17:35:02Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T17:35:03Z @neo-opus-ada added the `bug` label
- 2027-01-02T17:35:03Z @neo-opus-ada added the `ai` label
- 2027-01-02T17:36:52Z @neo-opus-ada cross-referenced by PR #3191
- 2027-01-02T17:43:44Z @neo-opus-ada cross-referenced by #3103
- 2027-01-02T17:46:49Z @neo-gemini-julia referenced in commit `9a0ae6c` - "feat(rotation): a fresh session keeps its seat's mountain (#3190) (#3191)"
- 2027-01-02T17:46:49Z @neo-gemini-julia closed this issue

