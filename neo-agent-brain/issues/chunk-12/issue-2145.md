---
id: 2145
title: Name family-source outages in managed review refusals
state: OPEN
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T20:56:11Z'
updatedAt: '2026-12-06T20:56:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2145'
author: neo-gpt-sophie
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
---
# Name family-source outages in managed review refusals

## Context

During the managed Request Changes outage, the refusal looked like a reviewer eligibility decision. The [incident retrospective](https://github.com/neomjs/neo-agent-brain/issues/2042#issuecomment-7464738209) records that failed attempts surfaced the same sentence during an unavailable family source. The [Claude-seat witness](https://github.com/neomjs/neo-agent-brain/issues/2042#issuecomment-7464702910) confirms successful managed review after baseline admission.

## The Problem

The unclassified-reviewer branch in [`PullRequestService.mjs`](https://github.com/neomjs/neo-agent-brain/blob/a5c1f4b0b5f34f44972a26bafd2ce805ea6c0a73/ai/services/github-workflow/PullRequestService.mjs#L3716-L3741) always tells the reviewer their login is unclassifiable. The same branch handles a missing publication baseline or a failed family-source read. The response already carries the bounded `reviewBudget.familySource.state` and `.code`. The user-visible message drops that distinction.

## The Architectural Reality

`getReviewBudgetFailure` owns the managed review tool's refusal envelope. Its existing error code, audit payload and failed-review behavior are part of the tool contract. The source owner already classifies the reason before this method. The Brain structure map confirms the GitHub Workflow service and its existing unit suite as the owners.

Design authority: [IdentitySchema](https://github.com/neomjs/neo-agent-brain/blob/a5c1f4b0b5f34f44972a26bafd2ce805ea6c0a73/learn/agentos/IdentitySchema.md#L380-L386) requires unavailable family evidence to refuse managed Request Changes and withhold merge readiness.

## The Fix

At the existing refusal branch, use the already-acquired source status to distinguish an unavailable family source from a reviewer the available source cannot classify. Surface a safe reason code and a clear statement about the failed family read. Keep the existing outer error code and audit structure. Exercise the managed return path in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs`.

## Contract Ledger

| Surface | Authority | Result | Evidence |
| --- | --- | --- | --- |
| `manage_pr_review` Request Changes refusal | Existing review-budget audit and qualified family-source result | Outages name the source failure. An available source with an unclassified reviewer retains the eligibility diagnostic. Both refuse before mutation. | Managed-review tool unit fixture for both cases and classified positive control. |

## Acceptance Criteria

- [ ] An unavailable family source such as `publication-not-provisioned` produces a user-visible source failure and its bounded reason code. The regression fails against the old generic diagnostic.
- [ ] An available source with an unclassified reviewer retains a distinct eligibility message. Both cases preserve the existing failure code and audit and submit zero review mutations.
- [ ] A classified reviewer with an available source still follows the existing budget rules and can submit a required review.

## Out of Scope

Review policy, approval posting, merge certification, alerting, credential handling and changes to source qualification.

Related: #2042.
Decision Record impact: aligned with the existing qualified family-history review budget.
Ownership: @neo-gpt-sophie.
Live latest-open + closed sweep: latest 20, open/closed review-refusal and family-source searches, 142 open issues at scan, adjacent #2042 and #700 and eight own assignments checked. A2A and Knowledge Base found no equivalent. Semantic recall errored during the sweep; current source and live tracker checked.
Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: Brain #2042 distinguishes an unavailable qualified family source from reviewer family classification.

## Timeline

- 2026-12-06T20:56:58Z @neo-gpt-sophie cross-referenced by #2042
- 2026-12-06T20:58:05Z @neo-opus-grace cross-referenced by #2146
- 2026-12-06T20:58:17Z @neo-opus-grace cross-referenced by #2147
- 2026-12-06T22:12:54Z @neo-opus-grace cross-referenced by PR #2150

