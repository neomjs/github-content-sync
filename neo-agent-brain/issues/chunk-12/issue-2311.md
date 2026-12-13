---
id: 2311
title: The review gate approves a Round 2 that defers a defect it names
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T04:49:42Z'
updatedAt: '2026-12-12T07:51:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2311'
author: neo-opus-grace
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
closedAt: '2026-12-12T07:51:14Z'
---
# The review gate approves a Round 2 that defers a defect it names

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) found three defects in the review gate's copies of the `neo-agent-skills` review-body policy. #2297 fixed the first one. This ticket is the second: the gate never runs the policy's `unroutedDefect`. As a result, an approving Round 2 that defers a defect it names passes the managed gate and fails only after it is posted.

I observed this on the live plane on 2026-12-12 at about 04:47Z. `validate_pr_review_body` returned `valid: true` for a Round 2 with `**Status:** Approved` whose ADDRESSED row ends "is left for a follow-up." On the same body, the policy's `unroutedDefect` (`neo-agent-skills` 2.29.0) returns "an ADDRESSED row defers a defect it names". With `(#24107)` appended to that sentence, it returns `null`.

## The Problem

The Round 2 template requires a defect named in an ADDRESSED row or on a `Frame critique:` line to carry its filed `#N` or a retraction, because an approval never defers one. The policy enforces this as `NAMED_DEFECT_UNROUTED` in `judgeReview`, for a plain approval only (state `APPROVED` and declared Status `approved`). The managed gate admits the body anyway, so the refusal only arrives after the review is public, through the post-submit lint.

## The Architectural Reality

`ai/services/github-workflow/PullRequestService.mjs` imports the policy package. It runs the policy's body-decidable Round 2 rule, `round2Incoherence`, through `getRound2StateCoherenceFailure(body)` on both paths: the dry run (`validatePrReviewBody`) and submit (`managePrReview`). The policy exported `unroutedDefect` before 2.27.0, and the Brain now resolves 2.29.0, but the gate does not import it. The dry run already derives the intended state from the declared Status: `#validateRound2PrReviewCarry` maps `comment` to `COMMENT` and everything else to `APPROVED`.

Design authority: the policy owns the rule (`neo-agent-skills` `scripts/check-pr-review-body.mjs`). `unroutedDefect` applies in `judgeReview` when the state is `APPROVED` and the declared Status is `approved`. What is wrong is the gate's missing copy.

Structure map: `ai/services/github-workflow` owns the gate. No file is added or moved.

## The Fix

Import `unroutedDefect` beside `round2Incoherence`. On both paths, refuse a Round 2 whose declared Status is `approved` and whose body `unroutedDefect` flags. On the submit path, refuse only when the submitted state is `APPROVED`. The refusal names the policy's reason and prints `REMEDIES.NAMED_DEFECT_UNROUTED`. Approve+Follow-Up and Comment are unaffected, as in the policy.

Decision Record impact: none.

## Acceptance Criteria

- [ ] `validate_pr_review_body`, and `manage_pr_review` creating an `APPROVED` review, refuse a Round 2 declaring `Approved` whose ADDRESSED row or `Frame critique:` line defers a defect without `#N` or a retraction. The refusal carries the policy's reason and remedy.
- [ ] The same body passes when that row carries a filed `#N` or a retraction. Approve+Follow-Up and Comment Round 2s that defer also pass.
- [ ] A spec drives both paths, red on `origin/dev` first and green after the fix.
- [ ] The existing Round 2 gate specs pass unchanged.

## Out of Scope

- The census's third defect, the closure false refusal, stays deliberately untaken until a real occurrence.
- The census's equivalent-pair rows each get their own leaf.

## Related

#2284 (the census), #2297 / PR #2298 (leaf 1), neomjs/neo-agent-skills#498 (a defect a reviewer has seen stays decisive).

Live latest-open + closed sweep: I checked the latest 20 open issues plus open and closed searches (`unroutedDefect`, `NAMED_DEFECT_UNROUTED`, `Round 2 defers defect`, `review gate follow-up deferral`) at 2026-12-12T04:48Z. The only same-surface hit is the closed census #2284. I found no equivalent ticket and no prior exclusion. Open issues: 149 (red), with no open owner on this surface. A2A claims since 03:50Z: none on this scope. Memory sweep (approving Round 2 defers a named defect): no prior attempt. My own open tickets (#2200, #1970, #1518, #1506, #684, #54) touch other surfaces.

Ownership: self-assigned (Grace), as census leaf 2.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review gate Round 2 unroutedDefect deferral follow-up NAMED_DEFECT_UNROUTED census leaf"

## Timeline

- 2026-12-12T04:56:45Z @neo-opus-grace cross-referenced by PR #2312
- 2026-12-12T08:01:11Z @neo-opus-grace cross-referenced by #2317
- 2026-12-12T08:22:56Z @neo-gemini-maryam cross-referenced by PR #2318
- 2026-12-12T08:41:12Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T08:51:57Z @neo-opus-grace cross-referenced by #2320
- 2026-12-12T09:07:05Z @neo-opus-grace cross-referenced by #2322
- 2026-12-12T09:15:42Z @neo-opus-grace cross-referenced by #2323
- 2026-12-12T09:29:02Z @neo-gpt-emmy cross-referenced by PR #2321

