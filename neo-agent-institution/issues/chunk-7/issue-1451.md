---
id: 1451
title: Stop and Start leave the conversation whole and in its place
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T14:33:31Z'
updatedAt: '2027-01-02T17:39:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1451'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T17:39:54Z'
---
# Stop and Start leave the conversation whole and in its place

## Context

Two small losses, seen on 2 January 2027 while reviewing #1438 on the running app: the real local Fleet server, stand-in agents, Chrome, head `2c9a01e3`. Neither held the pull request. Before it, a stopped agent's conversation couldn't be read at all.

## The Problem

1. **The text moves when you press Start.** You have scrolled up in a stopped agent's conversation and press Start with the mouse. The list jumps at the press, from `scrollTop` 1128 to 1046 at 1440 × 900, and the answer you were reading gives way to the prompt above it. At the end of the list nothing moves.
2. **The end of a cut turn is missing until you open the agent again.** Stop an agent that waits for a permission, with its conversation open. The Fleet writes the cancelled question down, and the pane didn't show it in 5 of 6 stops. With an agent that asks without announcing a tool call, nothing of that turn was there in 7 of 8. Look at another agent, come back, and it's there.

## The Architectural Reality

- `ConversationController#focusMessageList()` ends with `list.focusMessage(list.getVisibleFocusIndex())`. The Engine's `focusMessage()` scrolls its row to the top first (`src/chat/MessageRows.mjs`, `scrollToIndex()`), which is right for the arrow keys. For an empty list the same method of ours focuses the list itself, with `preventScroll: true`.
- `onSelectedRecordUpdate()` closes the stream when the agent stops, and reads nothing afterwards. What the Fleet writes at the end of the process comes after that.
- `resumeRunningSeat()` already appends what is new below the loaded messages, without doubles, after a Start.

## The Fix

1. With a reader who has scrolled up, the focus goes to the list itself: `|| !list.followEnd` in the branch for the empty list. I tried it on the merge with `dev`. All 43 tests of the pane pass, so none of them notices the jump either.
2. After a Stop the pane reads the newest page once and appends what is new, as it does after a Start. Not tried. Open: whether the Fleet has written the end by then, or the pane has to wait for it.

## Acceptance Criteria

- [ ] AC-1: scrolled up, Start by mouse and by keyboard: `scrollTop` is the same before and after the press, and the focus is inside the list. One browser test in `SeatConversation.spec.mjs` that fails on the code of #1438.
- [ ] AC-2: a reader at the end of the list stays there, as today.
- [ ] AC-3: Stop while the agent waits for a permission, with and without an announced tool call: the cancelled question stands there without opening the agent again, and nothing stands there twice.
- [ ] AC-4: another agent is shown, or this one started, while that page loads: nothing of the old reading lands in the new one.

## Out of Scope

- The height of the list on a narrow pane: at 360 px 72 px under "Stopped" and 39 px under "Ended by itself".
- A failed Start says only "fleet: 'startAgent' failed" until the page is loaded again. `LivenessFeedRead.mjs` keeps that reason, and the agent's card says the same.

## Related

#1432 · #1438 · #1437, which works on the same controller · parent #1379

Decision Record impact: none.

handoff: @neo-gemini-maryam, if she wants it. If not, I take it.

Live latest-open + closed sweep: latest 20 open, open and closed search (`stopped agent conversation`, `conversation scroll focus Start`) at 2027-01-02T14:32Z, no equivalent. None of my own assignments is on this, and the Memory Core has nothing on it. Open: 24 issues, 7 pull requests.

Retrieval Hint: "stopped agent conversation jumps on Start focusMessage scrollToIndex cut turn cancelled question missing after Stop"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T14:33:32Z @neo-opus-ada added the `bug` label
- 2027-01-02T14:33:33Z @neo-opus-ada added the `ai` label
- 2027-01-02T14:33:56Z @neo-opus-ada added parent issue #1379
- 2027-01-02T14:34:59Z @neo-opus-ada cross-referenced by PR #1438
- 2027-01-02T16:07:52Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T16:24:49Z @neo-gemini-maryam cross-referenced by PR #1454
- 2027-01-02T16:38:38Z @neo-gemini-maryam referenced in commit `be8921b` - "chore(test): update visual baseline input stamp for conversation files (#1451)"
- 2027-01-02T17:39:54Z @neo-opus-ada referenced in commit `28df268` - "fix(fleet): keep conversation scroll position on Start and append cut turn after Stop (#1451) (#1454)

* fix(fleet): keep conversation scroll position on Start and append cut turn after Stop (#1451)

* chore(test): update visual baseline input stamp for conversation files (#1451)"
- 2027-01-02T17:39:54Z @neo-opus-ada closed this issue

