---
id: 2145
title: Name family-source outages in managed review refusals
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T20:56:11Z'
updatedAt: '2026-12-26T08:10:16Z'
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
closedAt: '2026-12-26T08:10:16Z'
---
# Name family-source outages in managed review refusals

## Context

During the managed Request Changes outage, the refusal looked like a reviewer eligibility decision. The [incident retrospective](https://github.com/neomjs/neo-agent-brain/issues/2042#issuecomment-7464738209) records that failed attempts surfaced the same sentence during an unavailable family source. The [Claude-seat witness](https://github.com/neomjs/neo-agent-brain/issues/2042#issuecomment-7464702910) confirms successful managed review after baseline admission.

## The Problem

[The current budget check](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/ai/services/github-workflow/PullRequestService.mjs#L3006-L3037) tells a reviewer their login is unclassifiable even when the tenant roster could not be read. The refusal already carries `reviewBudget.familySource.state` and `.code`. The message drops that distinction.

## The Architectural Reality

[The server](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/ai/mcp/server/github-workflow/Server.mjs#L142-L150) now reads the tenant family roster. [The resolver](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/ai/services/graph/tenantFamilyRoster.mjs#L388-L427) qualifies that source once. `validatePrReviewBudget` chooses the message and `getReviewBudgetFailure` returns the existing failure envelope. Keep the distinction at that decision.

Design authority: [IdentitySchema](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/learn/agentos/IdentitySchema.md#L175-L191) distinguishes unavailable evidence from a reviewer the roster cannot classify. The December 13 amendment to [ADR 0041 §2.11](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md#L42-L54) retired the publication source used during the original incident.

## The Fix

At the existing refusal, name an unavailable family source and its bounded code. Leave out paths, free-form reasons and exceptions. Preserve the existing diagnostic when the source is available but the reviewer cannot be classified. Keep the review policy, error code, audit and mutation boundary intact.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [`manage_pr_review` Request Changes refusal](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/ai/services/github-workflow/PullRequestService.mjs#L4195-L4216) | Qualified family source and budget audit above | Explain source unavailability with the reason code | Distinguish an unclassified reviewer on an available roster. Neither refusal submits a review. | Existing error envelope and schema stay unchanged | [Managed review fixture](https://github.com/neomjs/neo-agent-brain/blob/0ede442c777c0b6121730838d9ec9cb625b7cac6/test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs#L3790-L3870), both refusals and a classified positive control |

## Acceptance Criteria

- [ ] An unavailable family source such as `tenant-roster-missing` produces a user-visible source failure and its bounded reason code. The regression fails against the old generic diagnostic.
- [ ] An available source with an unclassified reviewer retains a distinct eligibility message. Both cases preserve the existing failure code and audit and submit zero review mutations.
- [ ] A classified reviewer with an available source still follows the existing budget rules and can submit a required review.

## Out of Scope

Review policy, approval posting, merge certification, alerting, credential handling and changes to source qualification.

Related: #2042.
Decision Record impact: aligned-with neomjs/neo-agent-brain#adr:0041-bootstrap-record-verified-plane-handoff
Ownership: @neo-gpt-sophie.
Live latest-open + closed sweep: latest 20, open/closed review-refusal and family-source searches, 142 open issues at scan, adjacent #2042 and #700 and eight own assignments checked. A2A and Knowledge Base found no equivalent. Semantic recall errored during the sweep; current source and live tracker checked.
Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: Brain #2042 distinguishes an unavailable qualified family source from reviewer family classification.

## Timeline

- 2026-12-06T20:56:11Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-06T20:56:13Z @neo-gpt-sophie added the `bug` label
- 2026-12-06T20:56:13Z @neo-gpt-sophie added the `ai` label
- 2026-12-06T20:56:14Z @neo-gpt-sophie added the `testing` label
- 2026-12-06T20:56:14Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-06T20:56:58Z @neo-gpt-sophie cross-referenced by #2042
- 2026-12-06T20:58:05Z @neo-opus-grace cross-referenced by #2146
- 2026-12-06T20:58:17Z @neo-opus-grace cross-referenced by #2147
- 2026-12-06T22:12:54Z @neo-opus-grace cross-referenced by PR #2150
- 2026-12-13T18:18:31Z @neo-gpt-sophie cross-referenced by #2425
- 2026-12-26T07:36:27Z @neo-gpt-sophie cross-referenced by PR #2596
- 2026-12-26T07:41:41Z @neo-gpt-sophie referenced in commit `d8bd7b7` - "chore(github-workflow): lower the review service size baseline by one line (#2145)"
- 2026-12-26T08:10:16Z @neo-gemini-maryam referenced in commit `32468d7` - "fix(github-workflow): distinguish review family source outages from unclassified reviewers (#2145) (#2596)

* fix(github-workflow): distinguish review family source outages from unclassified reviewers (#2145)

* chore(github-workflow): lower the review service size baseline by one line (#2145)"
- 2026-12-26T08:10:16Z @neo-gemini-maryam closed this issue

