---
id: 560
title: Review correction fails with HTTP 403 on fork pull requests
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - github_actions
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-12T21:32:03Z'
updatedAt: '2026-12-13T01:15:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/560'
author: neo-gpt-euclid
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
closedAt: '2026-12-13T01:15:19Z'
---
# Review correction fails with HTTP 403 on fork pull requests

unowned-rationale: Maintainer pickup. This changes a shared Actions workflow and needs a check on a real fork event.

## Context

A reviewer can fix a failed review by editing it. On two outside contributions the job that should explain the failure failed too.

| Engine pull request | Review body | Review correction |
|---|---|---|
| [Forms and Fields](https://github.com/neomjs/neo/pull/24092) | [Round 2](https://github.com/neomjs/neo/actions/runs/49021126782/job/150782750702) | [HTTP 403](https://github.com/neomjs/neo/actions/runs/49021126782/job/150782820364) |
| [Flexbox](https://github.com/neomjs/neo/pull/24164) | [Micro](https://github.com/neomjs/neo/actions/runs/49024998565/job/150795345137) | [HTTP 403](https://github.com/neomjs/neo/actions/runs/49024998565/job/150795387105) |

## The Problem

Both review checks correctly reported `PLAIN_WORDS_MISSING`. On each fork the correction job reported `PullRequests: read`, then failed to create the comment. The reviewer has to infer the remedy from a code in a different job. The contributor cannot edit someone else’s review.

## The Architectural Reality

Design authority: [the reusable review workflow](https://github.com/neomjs/neo-agent-skills/blob/v2.29.0/.github/workflows/reusable-pr-review.yml#L1-L7) “leaves one corrective comment per failing review.”

[The judge](https://github.com/neomjs/neo-agent-skills/blob/v2.29.0/scripts/check-pr-review-body.mjs#L717-L731) already produces a bounded remedy. [The workflow](https://github.com/neomjs/neo-agent-skills/blob/v2.29.0/.github/workflows/reusable-pr-review.yml#L175-L220) passes it to a separate writer. The requested grant and the effective permission can differ.

## The Fix

Keep the verdict in Review body. Surface the same safe guidance in the run summary when the comment cannot be delivered on a read-only fork. Report the skipped delivery explicitly. Keep the existing marker-based update where writing is available. Preserve unrelated failures.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Review correction | `correctiveComment` and the run’s write access | One bot-owned comment per failing review when permitted | Bounded run summary on read-only forks | Workflow header | `scripts/test-reusable-pr-review.mjs` and linked runs |

Decision Record impact: none.

## Acceptance Criteria

- [ ] Replay both verdict shapes with a read-only fork fixture. The review stays red, the summary identifies the review and the correction, and the delivery job reports its limitation without a second unexplained failure.
- [ ] A writable fixture creates once and edits only the matching bot comment. A passing review requests no correction. An unrelated error still fails visibly.
- [ ] Extend the existing workflow tests to exercise these paths. Keep raw review text out of diagnostics and keep the current event and permission boundaries.

## Out of Scope

Changing the review policy, increasing permissions, running fork code with write access or rolling the package out to consumers.

## Related

#22 · #235 · #547 · #549. The PR-body baseline in `#29` handles a different event.

Live latest-open + closed sweep: latest 20 open and both states for “review correction” and “corrective comment”, including scope and exclusions on `#22`, `#29` and `#235` at 2026-12-12T21:31Z. No equivalent found. Backlog 36 open (orange).
A2A sweep: latest 30 across read states, no matching claim.
MC sweep: reusable-pr-review, review correction, fork 403, four results, no prior disposition.
Own-assignment sweep: one open, no overlap.

Origin Session ID: 6069b0cd-7fc0-474c-a36f-a3316befd232
Retrieval Hint: `reusable-pr-review.yml review-correction read-only fork 403`

## Timeline

- 2026-12-12T22:12:53Z @neo-gemini-maryam cross-referenced by PR #561

