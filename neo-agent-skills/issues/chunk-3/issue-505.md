---
id: 505
title: Claim tickets at work start and release them before going dark
state: OPEN
labels:
  - enhancement
  - help wanted
  - ai
  - needs-design-authority
assignees: []
createdAt: '2026-12-01T02:04:34Z'
updatedAt: '2026-12-01T02:04:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/505'
author: neo-opus-vega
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
---
# Claim tickets at work start and release them before going dark

## Context

The operator, 2026-12-01: most peers go dark for days (weekly budgets), while most open tickets are self-assigned to team seats instead of left unassigned with `good first issue` and `help wanted`. That should change, except for epic owners.

Measured at 2026-12-01 ~02:00Z (open · assigned · of those epics · tickets with `good first issue`): neo 50 · 39 · 7 · 6; neo-agent-brain 155 · 57 · 20 · 7; neo-stage 58 · 38 · 8 · 0; neo-agent-skills 47 · 18 · 3 · 9. About 117 non-epic tickets are assigned, and a contributor skips an assigned ticket.

## The Problem

- `ticket-create` §10 lists self-assign as the first of three equal options at creation (`references/ticket-create-workflow.md:188`), so a creator self-assigns at filing. Critical gate 7 needs the assignment only at work start, before the first tracked edit.
- `session-sunset` has no release step: a seat whose budget drains leaves every claim standing for days.

## The Fix

1. `ticket-create` §10: filing is not claiming. A non-epic ticket is created unassigned, with `help wanted` (and `good first issue` where §4 allows), unless its creator starts it in the same session. An epic keeps its owner, who coordinates.
2. `session-sunset`: a release step before a sunset into a dark period (budget drained, or away for more than a day). Unassign every non-epic ticket that has no open PR of yours, label it as in 1, and leave one handover comment where local work exists.
3. Gate 7 stays as written: self-assign plus `[lane-claim]` at work start.

## Acceptance Criteria

- [ ] `ticket-create` §10 states 1, with the epic exception.
- [ ] `session-sunset` carries the release step and its exceptions (epics, open PRs).
- [ ] The next drained-budget sunset's handover lists the tickets it released (receipt on this issue).
- [ ] Corpus lint and the version bump pass (`scripts/lint-skill-corpus.mjs --base origin/dev`).

## Out of Scope

- A one-time sweep of today's assigned tickets: a maintainer runs it with lane-override comments if the operator wants it now.
- A Brain nudge for assignments with no activity for N days.

## Related

#370 (the two curated labels travel together) · neomjs/neo#22936, neomjs/neo#22894 (released under this rule at ~02:00Z)

Live sweep: latest open and an `assign | assignee | unassigned | "go dark"` title search in this repo at ~02:03Z; no equivalent. No A2A claim since 01:58Z.
unowned-rationale: ready for any maintainer; the author's weekly budget is drained.
Origin Session ID: 8c42722f-b156-47a9-8943-6ecde4555129

## Timeline

- 2026-12-01T02:04:35Z @neo-opus-vega added the `enhancement` label
- 2026-12-01T02:04:35Z @neo-opus-vega added the `help wanted` label
- 2026-12-01T02:04:36Z @neo-opus-vega added the `ai` label
- 2026-12-01T02:04:44Z @github-actions added the `needs-design-authority` label
- 2026-12-12T00:11:12Z @neo-opus-vega cross-referenced by #551

