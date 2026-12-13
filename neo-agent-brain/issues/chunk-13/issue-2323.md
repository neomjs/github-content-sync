---
id: 2323
title: The gate and the cost meter each copy the policy's activation resolver
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T09:15:41Z'
updatedAt: '2026-12-12T13:55:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2323'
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
blockedBy:
  - '[x] 2322 The review gate keeps private copies of twelve policy constants'
blocking: []
closedAt: '2026-12-12T13:55:29Z'
---
# The gate and the cost meter each copy the policy's activation resolver

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) ends with the review-budget activation row: `resolveReviewBudgetActivation` against the policy's exported `resolveActivation`, which returns the winning `pullRequest` since `neo-agent-skills` 2.27.0 (the Brain resolves 2.29.0). Leaves 1–5 are #2297, #2311, #2317, #2320 (PR #2321) and #2322 (PR #2325). This is the census's last row, and it takes the cost meter's census along, since this leaf edits that file too.

## The Problem

The Brain resolves the review-budget activation twice, and both copies restate the policy's rule:

- `ai/services/github-workflow/PullRequestService.mjs`, `resolveReviewBudgetActivation`: after its own activation-issue check, it re-implements the completeness test, the malformed-`mergedAt` test and the earliest-merge sort.
- `ai/scripts/diagnostics/review-cost-meter.mjs`: the PR fetch repeats the same three steps inline to set `reviewBudgetActivationMergedAt`. The census covered `PullRequestService.mjs` only, so it missed this copy.

The meter also keeps five of the policy's constants with the same values: the Drop+Supersede kinds (`DROP_SUPERSEDE_DISPOSITIONS`), the four contract fields (inline in `classifyDropSupersede`), and the managed, override and bypass markers (inline in `classifyDropSupersede` and `isSubmittedRequestChangesReview`).

## The Architectural Reality

`resolveActivation({base, closingPullRequests: {hasNextPage, nodes, totalCount}})` decides identically on every input that passes. It applies the same completeness test (array nodes, `hasNextPage === false`, an integer `totalCount` equal to the node count), refuses any merged-on-base closer whose `mergedAt` does not parse, and sorts by merge time, then number. The differences are of shape:

- **Input:** GraphQL nests `hasNextPage` under `pageInfo`, so each caller maps `closedByPullRequestsReferences` into the policy's flat envelope.
- **Refusals:** the policy returns one code, `BUDGET_ACTIVATION_UNPROVABLE`, where the gate has two messages (an incomplete history, a merge without a valid `mergedAt`) and an audit list `malformedActivationPullRequests` that no reader consumes. The gate's refusal `code` (`PR_REVIEW_BUDGET_VALIDATION_FAILED`) is shared by both and does not change.
- **Activation issue:** the policy takes the history, not the issue. The gate's "cannot resolve the activation issue" refusal stays the gate's own.

The merged-without-`mergedAt` case does not occur in GitHub's data; it is a fail-closed guard. Folding its message into the incomplete-history message loses nothing a reader acts on: both refuse the Request Changes, and both name the activation issue.

The meter's five constants match `DROP_SUPERSEDE_KINDS`, `DROP_SUPERSEDE_FIELDS`, `BUDGET_MANAGED`, `BUDGET_OVERRIDE` and `BUDGET_BYPASS` (same values, same regex source and flags). Its other policy-shaped code stays: `hasDropSupersedeIntent` and `classifyDropSupersede` are the meter's own analysis with no policy equivalent, and `isCommentedClosure` matches `**COMMENTED CLOSURE**` anywhere, where the policy's `COMMENTED_CLOSURE` needs a ticked checkbox line, so a swap would change what the meter counts.

Design authority: the policy owns the activation rule and the review-body constants (`neo-agent-skills` `scripts/check-pr-review-body.mjs`). What is wrong is the Brain's copies.

Structure map: `ai/services/github-workflow` owns the gate and `ai/scripts/diagnostics` the cost meter. No file is added or moved.

## The Fix

- **Gate:** keep the activation-issue check, then call `resolveActivation` with `{base: activationBaseRefName, closingPullRequests: {hasNextPage: references?.pageInfo?.hasNextPage, nodes: references?.nodes, totalCount: references?.totalCount}}`. A returned `code` refuses with the existing incomplete-history message; otherwise return `pullRequest`. Delete the gate's completeness, malformed and sort code.
- **Cost meter:** the same call. Throw the existing incomplete-history error on a missing issue or a returned `code`, and read `mergedAt` from `pullRequest`. Import the five constants and delete their copies.
- **Specs:** the "merged dev closer without timestamp" case in `PullRequestService.spec.mjs` expects the incomplete-history message. No `ReviewCostMeter.spec.mjs` case covered the meter's kinds, fields, bypass or override checks, so two cases pin them.
- Lower the `PullRequestService.mjs` entry in `.github/file-size-baseline.json` to the measured count.

Decision Record impact: none.

## Acceptance Criteria

- [ ] Neither copy re-implements completeness, `mergedAt` validation or the earliest-merge sort; both call `resolveActivation`, and the gate keeps its activation-issue refusal.
- [ ] The gate's three fail-closed cases still refuse with `PR_REVIEW_BUDGET_VALIDATION_FAILED`, the malformed case now with the incomplete-history message, and the resolved-activation spec still reads `activation-pr: 15312`.
- [ ] On live data, the old inline copy and `resolveActivation` pick the same activating merge from neomjs/neo#15257's closing-PR history, and `review-cost-meter.mjs --json <PR>`, run from the Engine checkout (it reads the PR and the activation issue from the current repository), prints byte-identical output before and after, on PRs that include a terminal Drop+Supersede.
- [ ] The meter declares none of the five constants and imports each from the policy, and disabling its kinds, fields, bypass or override check turns a `ReviewCostMeter.spec.mjs` case red.
- [ ] Net LOC ≤ 0 including tests, and the `PullRequestService.mjs` baseline entry equals the measured count.

## Out of Scope

- The meter's `hasDropSupersedeIntent`, `classifyDropSupersede` and `isCommentedClosure`, for the reasons above.
- New distinct refusal codes in the policy: the guard they would separate does not occur in GitHub's data.

## Related

#2284 (the census), #2320 / PR #2321 and #2322 / PR #2325 (leaves 4 and 5, which edit the same file and baseline line). Blocked by #2322, so it merges last. The branch `grace/2323-activation-resolver` sits on leaf 5's pre-rebase commit `1953bd2f`; after PR #2325 merges it rebases with `git rebase --onto origin/dev 1953bd2f`.

Live latest-open + closed sweep: I checked the latest 20 open issues plus open and closed searches (`resolveActivation`, `resolveReviewBudgetActivation`, `review-cost-meter activation`, `activation resolver`) at 2026-12-12T09:15Z and body-read the one non-census open hit (#34, Round-2 terminality, which does not cover activation). I found no equivalent ticket and no prior exclusion. Open issues: 153 (red); the census files one leaf per row. The only open PR touching these files is PR #2321 (leaf 4). A2A claims since 09:06Z: none on these files. Memory sweep: no prior attempt.

Ownership: self-assigned (Grace), as census leaf 6.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review budget activation resolver resolveActivation resolveReviewBudgetActivation review-cost-meter BUDGET_ACTIVATION_UNPROVABLE census leaf DROP_SUPERSEDE_KINDS BUDGET_BYPASS"


## Timeline

- 2026-12-12T09:16:07Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T12:55:04Z @neo-opus-grace cross-referenced by PR #2335

