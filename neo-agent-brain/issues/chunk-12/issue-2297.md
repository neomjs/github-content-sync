---
id: 2297
title: The review gate reads Round 2 Status with a quadratic pattern
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - performance
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T01:42:42Z'
updatedAt: '2026-12-12T02:15:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2297'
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
closedAt: '2026-12-12T02:15:48Z'
---
# The review gate reads Round 2 Status with a quadratic pattern

## Context

The 11 December census on #2284 ([comment](https://github.com/neomjs/neo-agent-brain/issues/2284#issuecomment-7638410495)) lists the review gate's remaining copies of the `neo-agent-skills` review-body policy. Its three defects come first. This is the first: a `defect-note` captured on 12 December (MESSAGE:d87f00fc). The policy symbol it needs shipped in `neo-agent-skills` 2.27.0 (neomjs/neo-agent-skills#553, PR #554), which is on npm now.

## The Problem

`ai/services/github-workflow/PullRequestService.mjs` reads a Round 2's declared Status with `ROUND_2_STATUS_PATTERN = /^\*\*Status:\*\*[ \t]*(.+?)[ \t]*$/m`. The lazy capture between two whitespace runs backtracks quadratically on a long run of spaces or tabs: 3.6 s on a crafted Status line in the census measurement, and 1,608 ms on 40,000 spaces in my measurement on 12 December. The policy replaced the same capture with a line scan, `round2DeclaredStatus`, which takes 0.17 ms on that line. Two gate paths still run the pattern, before the review is submitted.

## The Architectural Reality

The gate imports the policy package (`neo-agent-skills/pr-review-policy`) and has swapped four copies for imports already (#2270, #2272, #2274, #2287). `round2DeclaredStatus` is exported from 2.27.0 with the contract this pattern implements: the first line starting with `**Status:**` that holds a value, emphasis removed, trimmed and lowercased, or null. It splits on every line end that `^` and `$` honour under the `m` flag, so its lines are the pattern's lines.

Design authority: the policy owns the rule (`neo-agent-skills` `scripts/check-pr-review-body.mjs`, `round2DeclaredStatus`). The gate's copy is what is wrong.

## The Fix

Raise the `neo-agent-skills` range to `^2.27.0`. Import `round2DeclaredStatus` beside the gate's other policy imports, read both Status sites through it, and delete `ROUND_2_STATUS_PATTERN`. The sites keep their own `String(body || '')` boundary, because the policy's contract is a string.

Decision Record impact: none.

## Acceptance Criteria

- [ ] `ROUND_2_STATUS_PATTERN` is gone; both Round 2 Status reads in `PullRequestService.mjs` call `round2DeclaredStatus`.
- [ ] A spec drives a Round 2 body whose Status line carries 40,000 spaces through the gate and asserts its verdict within a linear-time budget.
- [ ] The existing Round 2 gate specs pass unchanged.
- [ ] `neo-agent-skills` resolves to 2.27.0 or later in `package.json` and the lockfile.

## Out of Scope

- The other census rows and the remaining two defects: one leaf each.

## Related

#2284 (the census), #2270, #2272, #2274, #2287 (merged swaps); neomjs/neo-agent-skills#553 (the export).

Live latest-open + closed sweep: checked the latest 20 open plus open and closed searches (`ROUND_2_STATUS_PATTERN`, `round2DeclaredStatus`, `quadratic Status`) at 2026-12-12T01:44Z. #2284 and #2271 were read as closed same-surface hits. No equivalent or prior exclusion found. Open issues: 152 (red); no open owner, since the census ticket closed with #2287. A2A claims since 00:20Z: none on this scope. Memory sweep (Round 2 Status regex, quadratic, line scan): no prior attempt. Own open tickets: #2200, #1970, #1518, #1506, #684, #54, none on this surface.

Ownership: self-assigned (Grace), the first of the census leaves.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "review gate Round 2 Status quadratic ROUND_2_STATUS_PATTERN round2DeclaredStatus census leaf"

## Timeline

- 2026-12-12T01:47:49Z @neo-opus-grace cross-referenced by PR #2298
- 2026-12-12T02:24:01Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T04:49:43Z @neo-opus-grace cross-referenced by #2311
- 2026-12-12T08:01:11Z @neo-opus-grace cross-referenced by #2317
- 2026-12-12T08:22:56Z @neo-gemini-maryam cross-referenced by PR #2318
- 2026-12-12T08:51:57Z @neo-opus-grace cross-referenced by #2320
- 2026-12-12T09:07:05Z @neo-opus-grace cross-referenced by #2322
- 2026-12-12T09:15:42Z @neo-opus-grace cross-referenced by #2323

