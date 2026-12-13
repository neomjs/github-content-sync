---
id: 2320
title: The review gate keeps its own copies of the policy's shape dispatch
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T08:51:56Z'
updatedAt: '2026-12-12T10:40:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2320'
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
blocking:
  - '[x] 2322 The review gate keeps private copies of twelve policy constants'
closedAt: '2026-12-12T10:40:58Z'
---
# The review gate keeps its own copies of the policy's shape dispatch

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) lists the review gate's remaining copies of the `neo-agent-skills` review-body policy: one ticketed leaf per row, each net ≤ 0 lines and lowering `PullRequestService.mjs`'s size baseline to the measured count. Leaves 1–3 have merged (#2297, #2311, #2317). This ticket is the census's row 2, next in the [pickup order](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7648479767): the shape predicates and template paths, which the policy exports as `reviewShape`, `ROUND_2_H1`, `isMicroDelta` and `REVIEW_TEMPLATES` (since 2.27.0; the Brain resolves 2.29.0).

## The Problem

`ai/services/github-workflow/PullRequestService.mjs` decides a review body's shape with its own copies:

- `isMicroReview`, `isRound2PrReview` and `isMicroDeltaPrReview`, read by two dispatchers (`getPrReviewTemplateValidationFailure`, `selectedPrReviewTemplatePath`) and nine other sites.
- `getPrReviewTemplateSkeletonMisses`, a third dispatcher. Its Round-2 branch never runs: its only caller is the canonical validator, and the dispatch never hands that validator a Round-2 body.
- Five `PR_REVIEW_*_TEMPLATE_PATH` constants and four inline path literals, all equal to `REVIEW_TEMPLATES` values.
- `MICRO_DELTA_PR_REVIEW_SHAPE_HINTS`, read only by `isMicroDeltaPrReview`, and `MICRO_REVIEW_PR_REVIEW_SHAPE_HINTS`, read by nothing.

Two copies of one rule drift, which is how `#2271`'s defect arose.

## The Architectural Reality

Read side by side at `cca49f8b`:

- `isRound2PrReview`'s regex is byte-identical to `ROUND_2_H1` (multiline, not global, so `test` keeps no state).
- `isMicroDeltaPrReview` is `isMicroDelta`.
- The gate dispatches micro, then Round 2, then micro-delta, then follow-up or canonical, which is `reviewShape`'s order. `isMicroReview` is `reviewShape`'s first test; the gate only adds `String(body || '')`.
- The five constants equal `REVIEW_TEMPLATES` byte for byte.

The one difference is coexisting H1s. A body with both the micro and the Round-2 H1 is `micro` to `reviewShape`, yet the gate's five Round-2 checks outside dispatch (state coherence, unrouted defect, carry, and the relation check on create and on update) still treat it as Round 2. Those sites therefore read `ROUND_2_H1`, as the policy's own `judgeReview` does, and only the dispatchers read `reviewShape`.

Evidence: a seeded differential fuzz compared the old predicates, copied verbatim from `cca49f8b`, with the policy exports over 300,000 generated bodies (every shape's H1s and sections, fences of both characters, CR, LF, CRLF and U+2028 separators). It found zero mismatches in template path, dispatch, the Round-2, micro-delta and micro tests (null and empty bodies included) and the skeleton misses. Every shape was exercised (micro 26,915, Round 2 89,415, micro-delta 13,455, follow-up 120,907, canonical 49,308), and a mutant that tests Round 2 before micro does produce mismatches.

Design authority: the policy owns the shape rule (`neo-agent-skills` `scripts/check-pr-review-body.mjs`). What is wrong is the gate's copies.

Structure map: `ai/services/github-workflow` owns the gate (`npm run ai:structure-map -- --files --loc`, exit 0). No file is added or moved.

## The Fix

In `PullRequestService.mjs`, import `isMicroDelta`, `REVIEW_TEMPLATES`, `reviewShape` and `ROUND_2_H1`, then:

- **Dispatchers:** `getPrReviewTemplateValidationFailure` picks its validator by `reviewShape(body)`, the success payload reports `REVIEW_TEMPLATES[reviewShape(body)]`, and the canonical validator reads `SKELETON_ANCHORS[reviewShape(body)]`.
- **Other sites:** the five Round-2 checks read `ROUND_2_H1`, the Drop+Supersede pair reads `isMicroDelta`, and the Round-1 micro exemption asks `reviewShape(prior.body || '') !== 'micro'`.
- **Deletions:** `isMicroReview`, `isRound2PrReview`, `isMicroDeltaPrReview`, `selectedPrReviewTemplatePath`, `getPrReviewTemplateSkeletonMisses`, both hint constants, the five path constants (the literals become `REVIEW_TEMPLATES` reads), and the stale Round-2 detector comment above `ROUND_2_DISPOSITIONS`.
- Lower the `PullRequestService.mjs` entry in `.github/file-size-baseline.json` to the measured count.

Decision Record impact: none.

## Acceptance Criteria

- [ ] The gate keeps no shape predicate or template path of its own. The five functions and the seven constants are gone, and every former site reads `reviewShape`, `ROUND_2_H1`, `isMicroDelta` or `REVIEW_TEMPLATES`.
- [ ] Only the dispatchers and the Round-1 micro exemption read `reviewShape`, so a body with coexisting H1s meets the same checks as before.
- [ ] The existing gate specs pass unchanged.
- [ ] Net LOC ≤ 0 including tests, and the `PullRequestService.mjs` baseline entry equals the measured count.

## Out of Scope

- The constants block and `resolveReviewBudgetActivation`: their own leaves, in the census order.
- The census's per-shape template misses against `templateMisses`: their refusal payloads differ, so the canonical validator keeps its skeleton check and changes only how it picks the shape.
- The COMMENTED CLOSURE false refusal, deferred until a real occurrence.

## Related

#2284 (the census), #2297, #2311 and #2317 (leaves 1–3). #981's Avoided Trap, widening the Round-2 test, stays avoided: `ROUND_2_H1` is the same rule.

Live latest-open + closed sweep: I checked the latest 20 open issues plus open and closed searches (`reviewShape`, `isRound2PrReview`, `shape predicates`, `selectedPrReviewTemplatePath`, `REVIEW_TEMPLATES`, `review template dispatch`) at 2026-12-12T08:50Z, and read Out of Scope and Avoided Traps on the same-surface closed hits (#981, #1492, #2271). I found no equivalent ticket and no prior exclusion. Open issues: 151 (red); the census files one leaf per row, and no open owner covers this surface. No open PR touches `PullRequestService.mjs` or the size baseline. A2A claims since 07:45Z: none on this file. Memory sweep: no prior attempt. Own assignments: none on this surface.

Ownership: self-assigned (Grace), as census leaf 4.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review gate shape predicates reviewShape ROUND_2_H1 isMicroDelta REVIEW_TEMPLATES isRound2PrReview selectedPrReviewTemplatePath census leaf"

## Timeline

- 2026-12-12T09:01:46Z @neo-opus-grace cross-referenced by PR #2321
- 2026-12-12T09:07:05Z @neo-opus-grace cross-referenced by #2322
- 2026-12-12T09:15:42Z @neo-opus-grace cross-referenced by #2323
- 2026-12-12T09:16:07Z @neo-opus-grace cross-referenced by #2284

