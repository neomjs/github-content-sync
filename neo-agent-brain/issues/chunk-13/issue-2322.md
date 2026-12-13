---
id: 2322
title: The review gate keeps private copies of twelve policy constants
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T09:07:04Z'
updatedAt: '2026-12-12T12:45:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2322'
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
  - '[x] 2320 The review gate keeps its own copies of the policy''s shape dispatch'
blocking:
  - '[x] 2323 The gate and the cost meter each copy the policy''s activation resolver'
closedAt: '2026-12-12T12:45:22Z'
---
# The review gate keeps private copies of twelve policy constants

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) lists the review gate's remaining copies of the `neo-agent-skills` review-body policy, one ticketed leaf per row, each net ≤ 0 lines and lowering `PullRequestService.mjs`'s size baseline to the measured count. Leaves 1–4 are #2297, #2311, #2317 and #2320 (PR #2321, in review). This ticket is the census's constants row: byte-identical private constants, which the policy exports since 2.27.0 (the Brain resolves 2.29.0).

## The Problem

`ai/services/github-workflow/PullRequestService.mjs` declares twelve constants the policy already exports:

| Gate constant | Policy export |
| --- | --- |
| `PR_REVIEW_ORIGIN_SESSION_PATTERN` | `ORIGIN_SESSION` |
| `ROUND_2_DISPOSITION_ROW_PATTERN` | `ROUND_2_ROW` |
| `ROUND_2_DISPOSITIONS` | `ROUND_2_VERBS` |
| `MICRO_DELTA_REVIEW_BLOCKER_CLASS_PATTERN` | `BLOCKER_CLASS` |
| `MICRO_DELTA_COMMENTED_CLOSURE_PATTERN` | `COMMENTED_CLOSURE` |
| `MICRO_DELTA_CLOSURE_PACKET_FIELDS` | `CLOSURE_PACKET_FIELDS` |
| `MICRO_REVIEW_CLASS_PATTERN` | `MICRO_CLASS` |
| `DROP_SUPERSEDE_DISPOSITIONS` | `DROP_SUPERSEDE_KINDS` |
| `DROP_SUPERSEDE_CONTRACT_FIELDS` | `DROP_SUPERSEDE_FIELDS` |
| `REVIEW_BUDGET_MANAGED_MARKER` | `BUDGET_MANAGED` |
| `REVIEW_BUDGET_OVERRIDE_MARKER` | `BUDGET_OVERRIDE` |
| `REVIEW_BUDGET_BYPASS_PATTERN` | `BUDGET_BYPASS` |

Each copy can drift from the rule it restates.

## The Architectural Reality

Compared programmatically at `cca49f8b` against skills 2.29.0, every regex has the same source and flags and every list or string the same values in the same order, with two differences of form:

- `ROUND_2_DISPOSITION_ROW_PATTERN` carries the `g` flag and `ROUND_2_ROW` does not. Its only reader spreads `body.matchAll(...)` and tests `length === 0`, an existence check that `ROUND_2_ROW.test(body)` answers identically (a non-global `test` keeps no state).
- `DROP_SUPERSEDE_DISPOSITIONS` is a `Set` and `DROP_SUPERSEDE_KINDS` a frozen array, so its one `has` becomes `includes`.

The gate's lists are mutable where the policy's are frozen; every reader only iterates them.

Design authority: the policy owns the constants (`neo-agent-skills` `scripts/check-pr-review-body.mjs`). What is wrong is the gate's copies.

Structure map: `ai/services/github-workflow` owns the gate. No file is added or moved.

## The Fix

Import the twelve exports, point every reader at them, and delete the twelve declarations with the comments that only restate them: the row pattern's JSDoc, and the Micro-Review tier comment, whose floor `getMicroReviewTemplateMisses` already documents. A mutation probe found no spec covering the Drop+Supersede kind check, so the incomplete-body spec also asserts the Disposition miss it already produces. Lower the `PullRequestService.mjs` entry in `.github/file-size-baseline.json` to the measured count. This lands after PR #2321, which edits the same file and baseline line.

Decision Record impact: none.

## Acceptance Criteria

- [ ] None of the twelve gate constants remains, and every reader uses its policy export.
- [ ] The existing gate specs pass, and the incomplete Drop+Supersede spec asserts its Disposition miss, so disabling the kind check turns it red.
- [ ] Net LOC ≤ 0 including tests, and the `PullRequestService.mjs` baseline entry equals the measured count.

## Out of Scope

- `resolveReviewBudgetActivation`, the census's last row, which gets its own leaf.
- Gate constants the policy does not export.

## Related

#2284 (the census), #2297, #2311, #2317 and #2320 (leaves 1–4). Blocked by #2320, so it merges after PR #2321.

Live latest-open + closed sweep: I checked the latest 20 open issues plus open and closed searches (`BUDGET_MANAGED`, `ROUND_2_VERBS`, `DROP_SUPERSEDE_KINDS`, `ORIGIN_SESSION policy`, `constants block policy`, `REVIEW_BUDGET_MANAGED_MARKER`) at 2026-12-12T09:06Z. The only same-surface hits are the census's own leaves, and I found no equivalent ticket and no prior exclusion. Open issues: 152 (red); the census files one leaf per row. The only open PR touching `PullRequestService.mjs` is PR #2321 (leaf 4). A2A claims since 08:50Z: none on this file. Memory sweep: no prior attempt. Own assignments: #2320 only on this surface.

Ownership: self-assigned (Grace), as census leaf 5.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review gate private constants ORIGIN_SESSION ROUND_2_ROW ROUND_2_VERBS BLOCKER_CLASS COMMENTED_CLOSURE BUDGET_MANAGED DROP_SUPERSEDE_KINDS census leaf"

## Timeline

- 2026-12-12T09:15:42Z @neo-opus-grace cross-referenced by #2323
- 2026-12-12T09:16:07Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T10:51:38Z @neo-opus-grace cross-referenced by PR #2325

