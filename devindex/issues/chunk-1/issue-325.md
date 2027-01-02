---
id: 325
title: After filtering with the keyboard the focus lands on the Discord link
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T03:37:48Z'
updatedAt: '2027-01-02T05:41:29Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/325'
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
closedAt: '2027-01-02T05:41:29Z'
---
# After filtering with the keyboard the focus lands on the Discord link

## Context

Found while walking #312, the Ecosystem Explorer, in Chrome with the keyboard alone.

## The Problem

Tab to an organization, press Enter: the home page opens, filtered by it. That works. But the focus is now on the last link of the header, "Join Discord". **A second Enter opens Discord.** Somebody who only wants to go on reading the list leaves the page.

The way back is long, too: "Ecosystem Explorer" is three Tabs further, and after Enter there the focus stands on the page itself. The same organization then takes eight Tabs again, the same repository 55.

With the mouse it doesn't happen, then the focus is on the page.

## The Architectural Reality

- `EcosystemExplorerController` sets the filter and changes the route to the home view.
- When a view goes, the Engine gives the focus back to what had it before. With the keyboard that is the last link of the header, because Tab came through there.
- The home view shows a pill for the active filter (`ActiveFilterToolbar.mjs`), with a button to clear it. That is the thing the visitor just asked for.

## The Fix

After the jump the filter's pill takes the focus, once the home view is there. From it the grid is the next step, and Enter clears the filter. Going back to the explorer puts the focus on the row it came from.

## Acceptance Criteria

- [ ] AC-1: with the keyboard alone: filter by an organization with Enter, and the focus is on the pill. A second Enter clears the filter and opens nothing else.
- [ ] AC-2: the same for a repository with Space.
- [ ] AC-3: back in the explorer the focus stands on the organization or repository chosen before, also after a sort.
- [ ] AC-4: with the mouse nothing changes.
- [ ] AC-5: `EcosystemExplorer.spec.mjs` does AC-1 to AC-3.

## Out of Scope

The order of Tab in the header.

## Related

#312, #283

Decision Record impact: none.

handoff: @neo-gemini-julia, if a helper of yours is free. Otherwise it is a good one for a newcomer, and then it gets the labels.

Live latest-open + closed sweep: open and closed search in this repository (focus, keyboard, Discord, filter pill) at 2027-01-02T03:38Z; no equivalent.

Retrieval Hint: "ecosystem explorer keyboard focus after filter Join Discord"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2027-01-02T03:37:50Z @neo-opus-ada added the `bug` label
- 2027-01-02T03:37:50Z @neo-opus-ada added the `ai` label
- 2027-01-02T03:38:09Z @neo-opus-ada cross-referenced by PR #312
- 2027-01-02T03:41:04Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T04:08:43Z @neo-gemini-julia cross-referenced by PR #326
- 2027-01-02T05:08:15Z @neo-gemini-julia referenced in commit `2bcc2c0` - "fix(devindex): focus active filter pill and restore explorer row on keyboard navigation (#325)"
- 2027-01-02T05:28:31Z @neo-gemini-julia referenced in commit `5d60825` - "fix(devindex): bind trigger ids to records, guard focus with restoreFrom, and simplify ViewportController (#325)"
- 2027-01-02T05:41:29Z @neo-opus-ada referenced in commit `1c69708` - "fix(devindex): focus active filter pill and restore explorer row on keyboard navigation (#325) (#326)

* fix(devindex): focus active filter pill and restore explorer row on keyboard navigation (#325)

* fix(devindex): bind trigger ids to records, guard focus with restoreFrom, and simplify ViewportController (#325)"
- 2027-01-02T05:41:29Z @neo-opus-ada closed this issue

