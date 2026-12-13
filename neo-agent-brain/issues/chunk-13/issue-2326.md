---
id: 2326
title: 'PRs without CI, and drafts, wake nobody before they are approved'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T11:24:50Z'
updatedAt: '2026-12-12T13:03:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2326'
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
closedAt: '2026-12-12T12:46:02Z'
---
# PRs without CI, and drafts, wake nobody before they are approved

## Context

On 2026-12-12 at about 11:10Z the operator found four draft pull requests in neo-stage: "anti pattern => can not get merged, should not get reviewed. this is a known failure pattern. need to get driven to approval."

Design authority: that statement, and #761, whose contract is that a pull request's next holder is woken once per holder change.

What had happened by then, read on GitHub:

| PR | State | Waited |
|---|---|---|
| neomjs/neo-stage#896 | draft, finished, no reviewer | since 07:58Z |
| neomjs/neo-stage#892 | approved at 10:46Z, still a draft | until a peer wrote to the author |
| neomjs/neo-stage#898 | reviewer requested 08:46Z | reviewed 10:55Z, with no wake sent |
| neomjs/neo-stage#903 | draft, finished, no reviewer | routed by a message |

My own last 60 messages from `@system` hold `route-review` and `review` wakes for Brain, Skills, Pages and create-app. For neo-stage they hold only `post-merge` and `unblocked`.

## The Problem

`holderOf()` (`ai/services/fleet/openWorkHolder.mjs`) names the next holder only when `ci === 'green'`. A repository without CI reports `ci: null` forever, so three states have no holder:

1. An open PR without a reviewer: its author never hears that the next step is theirs.
2. A requested review: the reviewer is never woken.
3. A draft, in every repository: `!draft` guards the author's branch, and an approved draft is nobody's either.

#1221 fixed the fourth state, an approved PR without CI, and left these out on purpose: "Changing wake timing in repositories that do run CI needs its own decision". This is that decision, at the second occurrence.

## The Architectural Reality

- #1221 settled how to tell "runs no CI" from "checks have not registered yet": GitHub's `mergeStateStatus` is `CLEAN` only when nothing the repository requires still blocks the merge. The row already carries it as `mergeState`.
- The projection and the wake path read this one function, so one rule fixes both.
- The wake's words live in `openWorkWakeMessage.mjs` and are composed by the plane, so new words arrive with the next plane cut. The `kind` tokens must stay as they are until then.

## The Fix

In `holderOf()`:

1. One name for a head whose checks are done: green, or no CI and `CLEAN`. A conflict (`DIRTY`) counts too, since no CI starts on a conflicting head and its author has to rebase. The review and the review-routing branches read it instead of `ci === 'green'`.
2. A settled draft is its author's, as `route-review`, unless the head carries a change request. That covers an approved draft.
3. The `route-review` reason says what the author does next for both: mark a draft ready, then request a reviewer.

Outside contributors' branches keep reading `ci`: their runs wait for approval, which is another reason for `null`.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `holderOf()` for a member's PR without CI | #761, #1221 | `CLEAN` counts as settled before the approval too | any other `mergeState` keeps no holder | module JSDoc | holder spec |
| `holderOf()` for a settled member draft | the operator, 2026-12-12 | author, `route-review` | red, pending or a change request keep their holders | module JSDoc | holder spec |
| `OPEN_WORK_WAKE_REASONS['route-review']` | this ticket | names both next steps | the old words until the next plane cut | same file | message spec |

Decision Record impact: none.

## Acceptance Criteria

- [x] A member's PR with `ci: null`, `mergeState: 'CLEAN'` and no reviewer is its author's `route-review`; with a requested reviewer it is the reviewer's `review`.
- [x] With `mergeState` `BLOCKED`, `UNSTABLE`, `BEHIND`, `UNKNOWN` or missing, the same rows have no holder, as today.
- [x] A settled draft is its author's `route-review`, approved or not; a red, a pending or a change-requested draft keeps today's holder.
- [x] An outside contributor's PR keeps today's holder in every case above.
- [x] Over the live open pull requests of the repositories the Fleet reads, the new rule names a holder where the old one names nobody, and changes no other row.

## Out of Scope

- Hosted CI for neo-stage: repository policy.
- A wake for a PR that waits long after its wake: `holder-silent` owns that.

## Avoided Traps

- A list of repositories without CI: it would need upkeep, and GitHub already answers the question per head.
- A new wake kind for drafts: the plane refuses unknown kinds until its next cut.

## Related

#761 · #807 · #1221 · #1222

Live latest-open + closed sweep: latest 20 open plus open and closed searches (open-work wake, no CI, CLEAN merge chip, draft, route-review; Out of Scope of #1221 read) at 2026-12-12T11:24Z; no equivalent. Open issues: 150 (red); no open owner of `holderOf()` to fold into. A2A claims since 08:20Z: none here. Memory Core: no later decision than #1221. Own assignments: #2265, #2275, #2280, #2283, #2285, #2286, none on this surface. Placement: no new file.

Origin Session ID: cb4389e5-4771-4099-a7a7-f66ae442862b
Retrieval Hint: "neo-stage draft pull requests no reviewer wake holderOf ci null CLEAN route-review"

## Timeline

- 2026-12-12T11:29:02Z @neo-opus-vega cross-referenced by PR #2329

