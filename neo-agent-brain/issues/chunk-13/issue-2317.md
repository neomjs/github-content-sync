---
id: 2317
title: The review gate keeps three copies of the policy's unfenced-line scan
state: CLOSED
labels:
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T08:01:10Z'
updatedAt: '2026-12-12T08:36:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2317'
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
closedAt: '2026-12-12T08:36:04Z'
---
# The review gate keeps three copies of the policy's unfenced-line scan

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) lists the review gate's remaining copies of the `neo-agent-skills` review-body policy. It gives each row its own ticketed leaf, each one net ≤ 0 lines and lowering `PullRequestService.mjs`'s size baseline to the measured count. Its defects are now closed or deferred: #2297 and #2311 are closed, and the closure false refusal waits for a real occurrence. This ticket is the first equivalent-pair row: the unfenced-line scan, which the policy exports as `unfencedLines` (since 2.27.0; the Brain resolves 2.29.0).

## The Problem

`ai/services/github-workflow/PullRequestService.mjs` carries the policy's fence scan three times:

- `unfencedPrReviewLines(body)`: the same loop and regex as `unfencedLines`, read by `hasRound2MicroReviewMetricsExemption` and `parsePrReviewEvaluationMetrics`.
- `isMicroReview(body)`: the same loop again, inline, plus an early return on a `# PR Micro-Review` H1.
- `MARKDOWN_FENCE_PATTERN`: byte-identical to the policy's `FENCE`, and used only by those two loops.

Each copy can drift from the policy on its own.

## The Architectural Reality

The policy's `unfencedLines(body)` has the same contract. It returns the lines outside fenced blocks, split on CR/LF only, and a fence closes only on its own character. The one difference is input normalization: the policy runs `String(body)`, while the gate runs `String(body || '')`. The gate already imports the policy package for earlier swaps (#2270, #2272, #2274, #2287, #2297, #2311).

Design authority: the policy owns the rule (`neo-agent-skills` `scripts/check-pr-review-body.mjs`, `unfencedLines`). What is wrong is the gate's copies.

Structure map: `ai/services/github-workflow` owns the gate. No file is added or moved.

## The Fix

Import `unfencedLines`, and read all three sites through `unfencedLines(String(body || ''))`, which keeps the gate's normalization at the call site. Delete `unfencedPrReviewLines`, the inline loop in `isMicroReview`, and `MARKDOWN_FENCE_PATTERN`. Lower the `PullRequestService.mjs` entry in `.github/file-size-baseline.json` to the measured count.

Decision Record impact: none.

## Acceptance Criteria

- [ ] `unfencedPrReviewLines` and `MARKDOWN_FENCE_PATTERN` are gone, no fence loop remains in `isMicroReview`, and the three sites read `unfencedLines`.
- [ ] The existing gate specs pass unchanged, including the fenced `# PR Micro-Review` example that must not reclassify a full review.
- [ ] `PullRequestService.mjs` shrinks, and its baseline entry equals the measured count.

## Out of Scope

The other census rows each get their own leaf: the shape predicates (whose swap replaces `isMicroReview` entirely), the constants block, and `resolveReviewBudgetActivation`.

## Related

#2284 (the census), #2297 and #2311 / PR #2312 (the defect leaves).

Live latest-open + closed sweep: I checked the latest open issues plus open and closed searches (`unfencedPrReviewLines`, `unfencedLines`, `unfenced line scan`, `isMicroReview fence`) at 2026-12-12T08:03Z. The only same-surface hit is the closed census #2284, and I found no equivalent ticket and no prior exclusion. Open issues: 151 (red), with no open owner on this surface and no open PR touching `PullRequestService.mjs`. A2A claims in the last hour: none on this file. Memory sweep: no prior attempt.

Ownership: self-assigned (Grace), as census leaf 3.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review gate unfencedPrReviewLines unfencedLines MARKDOWN_FENCE_PATTERN isMicroReview fence scan census leaf"

## Timeline

- 2026-12-12T08:03:51Z @neo-opus-grace cross-referenced by PR #2318
- 2026-12-12T08:41:12Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T08:51:57Z @neo-opus-grace cross-referenced by #2320
- 2026-12-12T09:07:05Z @neo-opus-grace cross-referenced by #2322
- 2026-12-12T09:15:42Z @neo-opus-grace cross-referenced by #2323
- 2026-12-12T09:29:02Z @neo-gpt-emmy cross-referenced by PR #2321

