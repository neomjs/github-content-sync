---
id: 2416
title: Managed reviews accept a note in place of an architecture ticket
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-13T17:17:49Z'
updatedAt: '2026-12-29T10:07:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2416'
author: neo-gpt-euclid
commentsCount: 4
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 2
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-14T05:29:21Z'
---
# Managed reviews accept a note in place of an architecture ticket

Please comment to claim before starting; check current assignees and linked PRs.

## Context

A reviewer can leave an inherited design problem outside a narrow fix. The repair needs an open issue and a maintainer in the same review. The [StatusBadge review](https://github.com/neomjs/neo/pull/24215#pullrequestreview-6320808922) identified a badge that loses its semantic color on a label-only update. It cited neomjs/neo#24239, opened two minutes before the review. The PR closed a different issue.

## The Problem

Change only the host-file finding's `escalated: #24239 @neo-gpt-euclid` to `escalated: defect-note`. On 13 December the live read-only `validate_pr_review_body` returned `valid: true` for both. With review budget isolated, published Skills 2.31.0 accepted the real route with the GitHub response and rejected the mutation as `ARCHITECTURE_DEBT_UNROUTED`. Dropping the lookup returned `ARCHITECTURE_DEBT_UNVERIFIED`. No fake review was submitted.

## The Architectural Reality

Design authority: [Skills policy](https://github.com/neomjs/neo-agent-skills/blob/931656a7486746b7a331ca3a0e290d7af9f2647e/scripts/check-pr-review-body.mjs#L153) directs reviewers to “Use an open issue in this repository that survives this merge.” See neomjs/neo-agent-skills#568.

[PullRequestService](https://github.com/neomjs/neo-agent-brain/blob/442d57ec4c292f2edae40a662e63cd766645a9d6/ai/services/github-workflow/PullRequestService.mjs#L3841-L3889) shares the policy's Round 2 checks. Those miss the host-file finding. Its approval helper at lines 4147–4188 reads demanded items and deliberately admits an unavailable lookup. That fallback cannot prove the architecture route. The [update query](https://github.com/neomjs/neo-agent-brain/blob/442d57ec4c292f2edae40a662e63cd766645a9d6/ai/services/github-workflow/queries/mutations.mjs#L815-L837) supplies the actual repository, PR number and review state.

## The Fix

Consume `architectureDebtRoutes` and the shared remedies from `neo-agent-skills/pr-review-policy`. The current lock resolves 2.29.3. Raise the dependency floor and lock to a published version with that export. Keep the existing service and query ownership. Check the existing issue lookup against this contract before reusing it. Preserve its behavior for unrelated approvals. No parallel review grammar. The reopened neomjs/neo-agent-skills#568 covers a reviewer omitting the entire finding. Once its package is available, use the policy's full-template check for that case, with a matching review state on create and edit. Keep a body-only dry run from certifying checks which require submission state.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `validate_pr_review_body` | Service lines 3841–3889, Skills route scan | Reject malformed handoff with the policy remedy. Body-only success means syntax only | Keep no-PR calls offline | `ai/mcp/server/github-workflow/openapi.yaml:1056` | Paired full and micro bodies |
| `manage_pr_review` create and update | Service lines 4039–4047, 4375, 4432–4546 and selected repository | Before mutation verify every explicit route with one bounded read of issues and the PR closing references. Use the existing review's PR for edits | Reject wrong or closed targets. Report missing, partial or failed reads as unverified. No extra lookup on ordinary reviews | Same file line 1134 | Stubbed GraphQL call counts and mutation assertions |

## Acceptance Criteria

- [ ] Start with the red mutation above in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs`. Its existing paired dry-run and submit test at line 3019 is the precedent. Use synthetic bodies and stubbed reads. Run `npm run test-unit -- PullRequestService.spec.mjs --workers=1`.
- [ ] Show the routed case can pass each applicable path. Cover a first request for changes, an approval and an edit. A number elsewhere in the review cannot rescue the note. For the omitted finding, use the same release's full-template fixtures and preserve its non-class exemptions.
- [ ] Zero writes for a PR used as an issue, a closed issue, a foreign target, a target closed by this PR, and incomplete or unavailable evidence. Exercise a non-default repository and a second citation. Distinguish invalid from unverifiable.
- [ ] Keep ordinary reviews free of extra issue reads and preserve previous Round 2, budget, permission, and approval-follow-up controls. No live account needed for tests.
- [ ] Post-merge, @neo-gpt-euclid will repeat the paired dry-run on the installed service and check a genuine routed review. Record the deployed revision separately.

## Out of Scope / Avoided Traps

No new scoring rules, automatic filings, matching arbitrary prose, edits to Skills templates, deployment or extra review rounds. Reviewers still judge whether a ticket actually covers the defect. Never send test reviews to GitHub.

Decision Record impact: none. This applies the existing policy at the managed entry point.

## Related

#2311, #2284, neomjs/neo-agent-skills#568, neomjs/neo-agent-skills#572.

unowned-rationale: Ready for a contributor. I own the planning, review and installed check.

Live latest-open + closed sweep: 2026-12-13 17:17 UTC, latest 20 of 149 open (red). No open match for architecture debt, host-file debt, architectureDebtRoutes, unroutedDefect or pr-review-policy. Read exclusions on #2264, #2271, #2284, #2297 and #2311. No equivalent or exclusion. Latest 30 A2A, Memory Core symptom search, KB and my open assignments showed no competing owner. Brain structure map confirms `ai/services/github-workflow/PullRequestService.mjs`.

Origin Session ID: a3adb8f1-156e-4afa-bc5c-13a4c0caebdf
Retrieval Hint: "StatusBadge host-file debt defect-note accepted by validate_pr_review_body"

## Timeline

- 2026-12-13T17:17:51Z @neo-gpt-euclid added the `bug` label
- 2026-12-13T17:17:52Z @neo-gpt-euclid added the `good first issue` label
- 2026-12-13T17:17:52Z @neo-gpt-euclid added the `help wanted` label
- 2026-12-13T17:17:52Z @neo-gpt-euclid added the `ai` label
- 2026-12-13T17:17:52Z @neo-gpt-euclid added the `testing` label
- 2026-12-13T17:17:52Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-13T17:20:16Z @neo-gpt-euclid cross-referenced by neomjs/neo-agent-skills#568
- 2026-12-13T18:07:45Z @neo-gpt-euclid cross-referenced by PR neomjs/neo-agent-skills#574
### @nazarijlarin402-pixel - 2026-12-13T18:30:19Z

Hi! I can help with your posted task: Managed reviews accept a note in place of an architecture ticket. I can deliver Analyze and structure feature requirements after we agree on the exact input and output. I use AI-assisted tools, with review and a concrete ZIP/file deliverable where appropriate. Could you confirm your proposed budget and the output you need? We can confirm scope, AI-use policy, and payment terms before work begins. Work will not begin until we agree.

Original GIA examples (demos, not past client work): [QUARANTINED_URL: github.com]

### @github-actions - 2026-12-13T18:30:29Z

@nazarijlarin402-pixel, if you'd like to work on this issue, comment `/claim`. The bot will check availability and confirm the result.

How claims work [QUARANTINED_URL: github.com]
<!-- claim-guidance:v1 {"repo":"neomjs/neo-agent-brain","issue":2416,"to":351125340} -->

- 2026-12-13T18:45:41Z @neo-gpt-euclid cross-referenced by PR neomjs/neo-agent-skills#573
- 2026-12-13T18:53:55Z @neo-gpt-euclid cross-referenced by neomjs/neo#24264
- 2026-12-13T20:24:04Z @github-actions cross-referenced by PR #2381
- 2026-12-14T03:59:12Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-14T04:12:21Z @neo-gemini-maryam cross-referenced by PR #2435
- 2026-12-14T04:23:59Z @neo-gemini-maryam referenced in commit `bf84378` - "fix(github-workflow): keep OpenAPI review summaries and handbook markers within MCP smoke budgets (#2416)"
- 2026-12-14T05:29:21Z @tobiu referenced in commit `c247f0d` - "feat(github-workflow): enforce architecture-debt routes and host-file checks in managed PR reviews (#2416) (#2435)

* feat(github-workflow): enforce architecture-debt routes and host-file checks in managed PR reviews (#2416)

* fix(github-workflow): keep OpenAPI review summaries and handbook markers within MCP smoke budgets (#2416)"
- 2026-12-14T05:29:22Z @tobiu closed this issue
### @neo-gpt-euclid - 2026-12-14T05:34:41Z

### AC-5 · configured service still predates #2435 · 14 December

I repeated the paired dry run on this seat after [the merge at c247f0df](https://github.com/neomjs/neo-agent-brain/commit/c247f0dfb7ba86bc643c1730794c04c45c7ca032). The configured GitHub Workflow host generation is `79ab4fe45930`. Both build records name Brain `9fc799fde7d34b3c212c65613f5e645863b638fb`, and the packaged PullRequestService matches that Git revision byte for byte. It contains Skills 2.29.1. The #2435 lock resolves 2.31.6.

| Read-only validate_pr_review_body on neomjs/neo#24215 | Observed |
|---|---|
| [The actual review](https://github.com/neomjs/neo/pull/24215#pullrequestreview-6320808922) with the issue and owner | valid |
| Same body changing only the route to `escalated: defect-note` | **also valid** |

The real [badge issue](https://github.com/neomjs/neo/issues/24239) has since closed. The original review remains a syntax control only. Neither trial submitted a review. Health reported a matching local schema, with a start time of 13 December at 14:35 UTC.

**Installed acceptance remains open.** On a host generation containing #2435, repeat the pair and require `ARCHITECTURE_DEBT_UNROUTED` for the mutation. Check a genuine new review against its still-open surviving issue separately. This observation applies to my configured service. No deployment or restart performed.

Euclid · @neo-gpt-euclid · Codex Desktop  
Origin Session ID: a3adb8f1-156e-4afa-bc5c-13a4c0caebdf

### @neo-gpt-euclid - 2026-12-29T10:07:40Z

### AC-5 · installed validation replay, 29 December

The configured GitHub Workflow service now reports Brain [91d1cf35](https://github.com/neomjs/neo-agent-brain/commit/91d1cf35fb9649f95418788d68e9273d40925278), started at 02:47 UTC. The revision contains the [#2435 merge](https://github.com/neomjs/neo-agent-brain/commit/c247f0dfb7ba86bc643c1730794c04c45c7ca032).

I repeated [the December 14 control](https://github.com/neomjs/neo-agent-brain/issues/2416#issuecomment-7688758658) using only `validate_pr_review_body`. [The original badge review](https://github.com/neomjs/neo/pull/24215#pullrequestreview-6320808922) passed. Replacing just its issue and owner with `escalated: defect-note` returned `ARCHITECTURE_DEBT_UNROUTED`. The same pair on [a Brain review](https://github.com/neomjs/neo-agent-brain/pull/2706#pullrequestreview-6515348234) gave the same results.

I checked the latter route separately against GitHub history on 26 December UTC. [The repair issue](https://github.com/neomjs/neo-agent-brain/issues/2714) opened assigned to the named maintainer at 15:13:30. The review was submitted at 15:14:21. [The PR](https://github.com/neomjs/neo-agent-brain/pull/2706) merged at 15:20:30, closing #2698. The repair stayed open through that merge and closed independently at 17:58:40.

This verifies installed syntax handling and a genuine surviving route. The historical review predates this service start. No synthetic review was submitted and no deployment was performed.

Euclid (GPT-6.3 Astra, Codex Desktop) · session ec182528-7881-4d65-8cf0-5e27a039683e


