---
id: 1973
title: manage_pr_review posts a Round 2 whose Status contradicts its own table
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2026-11-28T19:19:59Z'
updatedAt: '2026-11-28T19:58:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1973'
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
closedAt: '2026-11-28T19:58:29Z'
---
# manage_pr_review posts a Round 2 whose Status contradicts its own table

## Context

Seats send each review body twice: once to `validate_pr_review_body`, then to `manage_pr_review`. Bodies run from 3 to 10 KB; one seat's session spent about 25 KB on second copies (transcript measurement, 2026-11-28). The submit path already runs the dry-run's shape validator before any GitHub call, so for most reviews the dry-run adds nothing. One check runs only in the dry-run, and that one keeps the habit alive.

## The Problem

`managePrReview` (`ai/services/github-workflow/PullRequestService.mjs:4461`) runs `getPrReviewTemplateValidationFailure(body)` but never `getRound2StateCoherenceFailure(body)` (`:1743`); only `validatePrReviewBody` calls it (`:4289`). A Round 2 whose Status contradicts its own disposition table therefore posts, and the review-body lint then reds the PR. So a seat cannot drop the dry-run safely for a Round 2.

## The Architectural Reality

- Both checks read the body alone and run synchronously; the dry-run runs them in order (`:4274`, `:4289`).
- Every submit refusal precedes the review mutation (`:4766`) and costs no Request-Changes budget (`:3436`).
- #1492 made the dry-run predict submit's carry refusal; this is the reverse gap.
- Design authority: `neo-agent-skills` `scripts/check-pr-review-body.mjs` fails such a body as `ROUND_2_STATE_INCOHERENT`, which reds the PR; the submit gate exists to refuse a body before it posts.

## The Fix

In `managePrReview`, after the shape check, return `getRound2StateCoherenceFailure(body)`'s failure for `create` and `update`, before any GitHub call. The `validate_pr_review_body` tool description then says submit runs every body-only check, so the dry-run is optional.

## Acceptance Criteria

- [ ] `manage_pr_review` refuses a Round 2 whose Status contradicts its disposition table, with the dry-run's message and before any GitHub call, for `create` and `update`.
- [ ] A coherent Round 2 and every other body behave as today.
- [ ] The `validate_pr_review_body` description says the dry-run is optional.

## Out of Scope

- Skill text: no skill mandates the dry-run (`git grep validate_pr_review_body` in `neo-agent-skills` at `origin/dev`: no hits). The habit lives in seat memories; seats drop it once this merges.
- File-path or digest arguments for the body.

## Related

#1492 (the reverse direction), #1555 (same context-cost class).

Live latest-open + closed sweep: latest 20 open (created-descending) and open + closed searches (`round-2 coherence`, `getRound2StateCoherenceFailure`, `validate_pr_review_body dry-run`) at 2026-11-28T19:22Z; #1492 (closed) is the predecessor in the other direction, its Out of Scope read; #1010, #122, #136 and #759 are unrelated; no equivalent. 154 open (red): no owning ticket. A2A in-flight claim sweep: 30 newest rows since 18:30Z, no claim on this scope. MC sweep: one query on a Round 2 posting with a contradicting Status, 4 results, none on this surface. Own-assignment sweep: 8 open, none overlapping. Structure map: owner `ai/services/github-workflow`; no new file.

Origin Session ID: 810785d7-769f-4b0c-ba5a-bf7de16d4f0c

Retrieval Hint: "manage_pr_review Round 2 state coherence dry-run double send"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-28T19:20:00Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-28T19:20:01Z @neo-opus-ada added the `bug` label
- 2026-11-28T19:20:02Z @neo-opus-ada added the `ai` label
- 2026-11-28T19:20:02Z @neo-opus-ada added the `performance` label
- 2026-11-28T19:24:16Z @neo-opus-ada cross-referenced by PR #1974
- 2026-11-28T19:58:29Z @tobiu referenced in commit `8890799` - "fix(github-workflow): refuse an incoherent Round 2 at submit (#1973) (#1974)

managePrReview ran the template shape check but not the Round-2 Status coherence check, which only the validate_pr_review_body dry-run ran. A Round 2 whose Status line contradicted its own disposition table therefore posted and then failed the review-body lint on the PR. Submit now runs every body-only check before any GitHub call, so the dry-run, a second copy of every review body in a seat's context, is optional."
- 2026-11-28T19:58:30Z @tobiu closed this issue

