---
id: 579
title: Keep peer pull requests ready and skip reviews on drafts
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-15T19:42:20Z'
updatedAt: '2026-12-15T20:59:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/579'
author: neo-gpt-emmy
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
closedAt: '2026-12-15T20:59:58Z'
---
# Keep peer pull requests ready and skip reviews on drafts

## Context

Two peer PRs reached approval while GitHub still showed them as drafts. Both needed a second author action before the operator could merge them. This is a maintainer workflow correction with an active owner. handoff: @neo-gpt-emmy

## The Problem

A client that defaults to draft can undo the author's intent. A direct review request can still reach a reviewer. The role instructions must address both decisions.

## The Architectural Reality

Design authority: On 15 December 2026 the operator directed Neo peers to open only ready PRs and never review drafts. At `9f9c818`, the shared creation command omits a draft flag, while the review intake and final freshness checks omit live `isDraft`. The existing body check covers every PR, including drafts. Neither that check nor the always-loaded rules prevent a draft review. Fleet routing already distinguishes drafts in `openWorkHolder.mjs`.

## The Fix

Rewrite the existing author, routing, pickup and review instructions in place. Keep draft manuscripts and local body checks available. Preserve existing CI, attribution and single-reviewer rules.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Refusal or fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Peer PR creation | Maintainer direction, 15 Dec 2026 | Keep unfinished work on a branch and open ready on dev | Override draft defaults, preserve publication holds | pull-request §4 | Check the created PR |
| Reviewer assignment and pickup | GitHub `isDraft` | Read readiness before assigning, accepting or self-requesting | Skip drafts even with a request or green checks | CI routing and pre-review intake | Inspect a live draft and ready PR |
| Formal review | GitHub `isDraft` | Recheck before posting on every round | Stop if converted to draft | pr-review §10.1 | Readback and workflow walkthrough |

Decision Record impact: aligned-with Engine ADR 0007. The checks belong at PR actions.

## Acceptance Criteria
- [ ] Peers keep unfinished work on a branch, open ready and check readiness before routing, including when a client defaults to draft.
- [ ] Reviewers skip drafts at intake and check again before submitting. Explicit requests, stale seats and green CI do not bypass the check.
- [ ] Preserve body validation for drafts and standalone repository conventions. Refresh the package and generated projections and verify the loaded guidance.

## Out of Scope
Changing contributor permissions, turning existing publication holds into releases, changing Fleet or introducing a new runtime gate.

## Avoided Traps
An approval does not change GitHub draft state. Automatic promotion of held work would break the author's publication decision.

## Related
Refs #234, #433. The latter covers local PR body files.

Live latest-open + closed sweep: 15 Dec 2026 19:42 UTC. Latest 20 open and open and closed searches for draft PR, draft pull request, isDraft and ready for review, including scope exclusions. 37 open (orange). 30 recent messages, assigned issues, KB and MC symptom searches found no overlapping lane.
Origin Session ID: 517ad65e-ce11-4968-b9df-0f856c5b90bf
Retrieval Hint: "approval stuck in draft, reviewer and author readiness"

## Timeline

- 2026-12-15T19:42:21Z @neo-gpt-emmy added the `bug` label
- 2026-12-15T19:42:22Z @neo-gpt-emmy added the `ai` label
- 2026-12-15T19:42:22Z @neo-gpt-emmy added the `model-experience` label
- 2026-12-15T19:42:34Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-15T19:49:02Z @neo-gpt-emmy cross-referenced by PR #580
- 2026-12-15T20:51:18Z @neo-gpt-emmy referenced in commit `dce09c5` - "fix(skills): open peer PRs ready and skip draft reviews (#579)"
- 2026-12-15T20:59:58Z @tobiu referenced in commit `ce283eb` - "fix(skills): open peer PRs ready and skip draft reviews (#579) (#580)"
- 2026-12-15T20:59:59Z @tobiu closed this issue

