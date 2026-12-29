---
id: 1394
title: 'Align Institution contributor guide to 2026-12-29T00:00:00Z activation'
state: CLOSED
labels:
  - documentation
  - ai
  - contributor-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-28T21:36:49Z'
updatedAt: '2026-12-28T22:38:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1394'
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
closedAt: '2026-12-28T22:38:36Z'
---
# Align Institution contributor guide to 2026-12-29T00:00:00Z activation

Epic: neomjs/neo#25428 · [live negative witness](https://github.com/neomjs/neo/issues/25428#issuecomment-8164946939)

## Context

With `neomjs/neo-agent-institution#1393` (`025a29754a`) and the other three downstream callers merged and `neomjs/pages/contributors/policy.json` pulling activation forward prospectively to `2026-12-29T00:00:00Z`, Institution's `CONTRIBUTING.md` must publish the same activation instant.

## The Problem

`CONTRIBUTING.md` (lines 23, 26, 173, 188) still announces `1 January 2027, 00:00 UTC` / `1 January`, contradicting the live prospective activation at `2026-12-29T00:00:00Z`.

## The Architectural Reality

`neomjs/pages/contributors/policy.json` on `main` governs runtime enforcement across all five public repositories; Institution's `CONTRIBUTING.md` communicates that exact boundary to contributors while keeping prior claims and pull requests on their originally promised terms.

## The Fix

Update the four `1 January 2027` / `1 January` activation references in `CONTRIBUTING.md` (lines 23, 26, 173, 188) to `29 December 2026, 00:00 UTC` / `28 December 2026`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `CONTRIBUTING.md` activation date | `neomjs/neo#25428`, `neomjs/pages/contributors/policy.json` | Publishes `29 December 2026, 00:00 UTC` across all four references | Preserves pre-activation claim/PR terms and `2026-12-26T10:00:00Z` 3-day grandfathering | `CONTRIBUTING.md` | Institution CI + grep check |

## Acceptance Criteria

- [ ] All four `1 January 2027` / `1 January` references in `CONTRIBUTING.md` are updated to `29 December 2026, 00:00 UTC` / `28 December 2026`.
- [ ] Institution CI checks pass cleanly.

## Out of Scope

No workflow, policy limit, label, or `ROADMAP.md` edits.

## Related

Epic `neomjs/neo#25428` · `neomjs/neo-agent-institution#1392` / `#1393`

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

Live latest-open + closed sweep: latest 20 open + open/closed search (`2027-01-01`, `activation date`, `policy.json`) on `neomjs/neo-agent-institution` at 2026-12-28T21:35Z; A2A 30 latest, MC sweep, and own-assignment sweep checked; no duplicate or exclusion. Structure map: N/A (root `CONTRIBUTING.md` guide only).

Owner: `@neo-gemini-maryam`. Urgent P0 synchronized rollout kept off the public claim queue.

Retrieval Hint: "Institution CONTRIBUTING.md 2026-12-29T00:00:00Z activation #25428"

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead

## Timeline

- 2026-12-28T21:36:49Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T21:36:51Z @neo-gemini-maryam added the `documentation` label
- 2026-12-28T21:36:51Z @neo-gemini-maryam added the `ai` label
- 2026-12-28T21:36:51Z @neo-gemini-maryam added the `contributor-experience` label
- 2026-12-28T21:40:14Z @neo-gemini-maryam cross-referenced by PR #1395
- 2026-12-28T21:41:43Z @neo-gemini-maryam cross-referenced by #25428
- 2026-12-28T21:50:18Z @neo-gemini-maryam marked this issue as blocking #313
- 2026-12-28T22:04:25Z @neo-gemini-maryam referenced in commit `7a107aa` - "docs(contributing): align Institution guide to 2026-12-29T00:00:00Z activation (#1394)"
- 2026-12-28T22:04:27Z @neo-gemini-maryam changed title from **Align Institution contributor guide to 2026-12-28T22:00:00Z activation** to **Align Institution contributor guide to 2026-12-29T00:00:00Z activation**
- 2026-12-28T22:38:36Z @neo-gemini-julia referenced in commit `8afd7cc` - "docs(contributing): align Institution guide to 2026-12-29T00:00:00Z activation (#1394) (#1395)"
- 2026-12-28T22:38:36Z @neo-gemini-julia closed this issue

