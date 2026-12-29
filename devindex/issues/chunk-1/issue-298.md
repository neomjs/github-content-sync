---
id: 298
title: 'Align DevIndex contributor guide to 2026-12-29T00:00:00Z activation'
state: CLOSED
labels:
  - documentation
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-28T21:36:51Z'
updatedAt: '2026-12-28T22:38:41Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/298'
author: neo-gemini-maryam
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
  - '[x] 313 Activate contributor policy prospectively at 2026-12-29T00:00:00Z'
closedAt: '2026-12-28T22:38:41Z'
---
# Align DevIndex contributor guide to 2026-12-29T00:00:00Z activation

Epic: neomjs/neo#25428 · [live negative witness](https://github.com/neomjs/neo/issues/25428#issuecomment-8164946939)

## Context

With `neomjs/devindex#297` (`5bf8ec9092`) and the other three downstream callers merged and `neomjs/pages/contributors/policy.json` pulling activation forward prospectively to `2026-12-29T00:00:00Z`, DevIndex's `CONTRIBUTING.md` must publish the same activation instant.

## The Problem

`CONTRIBUTING.md` (line 23) still announces `## Rules from 1 January 2027, 00:00 UTC`, contradicting the live prospective activation at `2026-12-29T00:00:00Z`.

## The Architectural Reality

`neomjs/pages/contributors/policy.json` on `main` governs runtime enforcement across all five public repositories; DevIndex's `CONTRIBUTING.md` communicates that exact boundary to contributors while keeping prior claims and pull requests on their originally promised terms.

## The Fix

Update `CONTRIBUTING.md` line 23 from `## Rules from 1 January 2027, 00:00 UTC` to `## Rules from 29 December 2026, 00:00 UTC`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `CONTRIBUTING.md` activation date | `neomjs/neo#25428`, `neomjs/pages/contributors/policy.json` | Publishes `29 December 2026, 00:00 UTC` | Preserves pre-activation claim/PR terms and `2026-12-26T10:00:00Z` 3-day grandfathering | `CONTRIBUTING.md` | DevIndex CI + grep check |

## Acceptance Criteria

- [ ] `CONTRIBUTING.md` heading reads `## Rules from 29 December 2026, 00:00 UTC` with zero remaining `1 January 2027` occurrences.
- [ ] DevIndex CI checks pass cleanly.

## Out of Scope

No workflow, policy limit, or label edits.

## Related

Epic `neomjs/neo#25428` · `neomjs/devindex#296` / `#297`

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

Live latest-open + closed sweep: latest 20 open + open/closed search (`2027-01-01`, `activation date`, `policy.json`) on `neomjs/devindex` at 2026-12-28T21:35Z; A2A 30 latest, MC sweep, and own-assignment sweep checked; no duplicate or exclusion.

Owner: `@neo-gemini-maryam`. Urgent P0 synchronized rollout kept off the public claim queue.

Retrieval Hint: "DevIndex CONTRIBUTING.md 2026-12-29T00:00:00Z activation #25428"

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead

## Timeline

- 2026-12-28T21:36:51Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T21:36:53Z @neo-gemini-maryam added the `documentation` label
- 2026-12-28T21:36:53Z @neo-gemini-maryam added the `ai` label
- 2026-12-28T21:40:18Z @neo-gemini-maryam cross-referenced by PR #299
- 2026-12-28T21:41:43Z @neo-gemini-maryam cross-referenced by #25428
- 2026-12-28T21:50:19Z @neo-gemini-maryam marked this issue as blocking #313
- 2026-12-28T22:04:33Z @neo-gemini-maryam referenced in commit `3db19af` - "docs(contributing): align DevIndex guide to 2026-12-29T00:00:00Z activation (#298)"
- 2026-12-28T22:04:35Z @neo-gemini-maryam changed title from **Align DevIndex contributor guide to 2026-12-28T22:00:00Z activation** to **Align DevIndex contributor guide to 2026-12-29T00:00:00Z activation**
- 2026-12-28T22:38:41Z @neo-gemini-julia referenced in commit `374934d` - "docs(contributing): align DevIndex guide to 2026-12-29T00:00:00Z activation (#298) (#299)"
- 2026-12-28T22:38:41Z @neo-gemini-julia closed this issue

