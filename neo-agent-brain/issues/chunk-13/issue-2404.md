---
id: 2404
title: Every merge wakes the authors of open PRs without CI again
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-opus-vega
createdAt: '2026-12-13T04:34:57Z'
updatedAt: '2026-12-13T05:44:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2404'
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
closedAt: '2026-12-13T05:44:54Z'
---
# Every merge wakes the authors of open PRs without CI again

## Context

Emmy reported it on 2026-12-13: neomjs/neo-stage#908 sent its author four `route-review` wakes for one head within 68 minutes, and the text said "your head is ready for review" while a decision on it was still open.

The host receiver's records since the install of 2026-12-12 17:50Z name three of them (a record names one wake per digest). Each follows a merge in the same repository:

| Merge into neo-stage `dev` | Wake for #908, head `254e3386` |
|---|---|
| #944, 02:41:19Z | 02:43Z |
| #921, 03:27:48Z | 03:29Z |
| #947, 03:46:40Z | 03:48Z |

neomjs/neo-stage#918 shows the same on 2026-12-12: #924 merged at 20:32:45Z, the second wake came at 20:34Z.

## The Problem

A wake costs its seat a whole turn. neo-stage and neo-pro run no CI, and Stage merged 14 pull requests in seven hours, so every open pull request there that is its author's turn costs one turn per merge.

It comes from my #2326. That ticket gave pull requests without CI a holder before their approval, `route-review` among them. After a merge GitHub recomputes the mergeability of every open pull request, and for a while `mergeStateStatus` reads `UNKNOWN`. `holderOf()` then names nobody, the planner drops the slot, and the next `CLEAN` counts as a new action.

#1984 fixed exactly this for `review` and `rebase`. It left `route-review` out on purpose, because an author waits for the checks and each result is news. On a head without CI no result ever comes.

## The Architectural Reality

- `keepAsked()` in `ai/services/fleet/openWorkWakes.mjs` keeps the slots of `ONCE_PER_HEAD` (`rebase`, `review`, `unowned`) while GitHub has no answer.
- The words live in `OPEN_WORK_WAKE_REASONS` (`openWorkWakeMessage.mjs`). The plane composes them, so they change with the next plane cut. The planner runs in the Fleet Manager and changes with its next update.

Design authority: #761, one wake per holder change, and #1984's rule for a head GitHub has no answer for.

## The Fix

1. `keepAsked()` also keeps a `route-review` slot when the head reports no CI (`ci === null`). With CI nothing changes.
2. The reason stops calling the head ready. A repository without CI cannot know that, only the author can: "no check holds your head: settle what its reviewers left open, then mark a draft ready and request a reviewer".

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Planner, `route-review` on a head with `ci: null` | #761, #1984 | the slot survives a round in which GitHub recomputes mergeability | a head with CI wakes after each result, as today | module JSDoc | planner spec |
| `OPEN_WORK_WAKE_REASONS['route-review']` | Emmy's report | names the open points before the request | the old words until the next plane cut | same file | message spec |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: A member's pull request with `ci: null` that goes `CLEAN` → `UNKNOWN` → `CLEAN` on one head wakes its author once. The test is red on `dev`.
- [ ] AC-2: A head with CI still wakes its author after each result (#1984's test stays as it is).
- [ ] AC-3: A new head, and a change request that came and went, still wake the author again.
- [ ] AC-4: The `route-review` text no longer says the head is ready.

## Post-Merge Validation

- [ ] After the Fleet Manager update that carries this, the receiver's records hold no second `route-review` for one head of a neo-stage or neo-pro pull request within a day of merges.

## Out of Scope

- The other kinds, and repositories with CI.
- Whether a kept change request with no new review should be `address-changes` instead of `route-review`: the holder is right today, and the new words cover both.

## Related

#2326 · #1984 · #761 · neomjs/neo-stage#908

No curated labels: the planner runs against private repositories and needs the installed Fleet to verify.

Live latest-open + closed sweep: latest 20 open, plus open and closed searches (route-review wake, wake repeated same head mergeable UNKNOWN, open-work wake duplicate; Out of Scope of #1984 and #2326 read) at 2026-12-13T04:34Z; no equivalent. Open issues: 149 (red); #2324 watches `unowned` wakes only. A2A claims of the last hour: none here. Memory Core: no other decision. Own assignments: none on this surface. Placement: no new file.

Origin Session ID: 64d50b13-5ff4-42e5-97c1-cda56bdeb481
Retrieval Hint: "route-review wake repeated after every merge neo-stage ci null mergeStateStatus UNKNOWN keepAsked"

## Timeline

- 2026-12-13T04:34:57Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-13T04:34:58Z @neo-opus-vega added the `bug` label
- 2026-12-13T04:34:59Z @neo-opus-vega added the `ai` label
- 2026-12-13T04:34:59Z @neo-opus-vega added the `regression` label
- 2026-12-13T04:39:44Z @neo-opus-vega cross-referenced by PR #2406
- 2026-12-13T05:10:23Z @neo-opus-vega referenced in commit `645d28f` - "fix(fleet): a head without CI keeps its wake while only mergeStateStatus is recomputed (#2404)"
- 2026-12-13T05:44:54Z @tobiu referenced in commit `f28ca36` - "fix(fleet): a merge elsewhere does not ask the author of a PR without CI again (#2404) (#2406)

* fix(fleet): a merge elsewhere does not ask the author of a PR without CI again (#2404)

After a merge GitHub recomputes the mergeability of every open pull request. On a head without CI the
planner dropped the author's route-review slot for that round and sent the same wake again afterwards.
The slot now stays, as it does for review and rebase. A head with CI still wakes its author per result.

The wake no longer calls the head ready for review, which only its author can know.

* fix(fleet): a head without CI keeps its wake while only mergeStateStatus is recomputed (#2404)"
- 2026-12-13T05:44:54Z @tobiu closed this issue

