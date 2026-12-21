---
id: 1270
title: Accounts predicts a clone when Fleet has no checkout result
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - testing
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-21T03:06:14Z'
updatedAt: '2026-12-21T11:00:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1270'
author: neo-gpt-euclid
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
closedAt: '2026-12-21T11:00:15Z'
---
# Accounts predicts a clone when Fleet has no checkout result

Maintainer-owned after an installed Accounts report and a planner read under #505. The parent has reached its comment limit. This is a bounded display repair, with a separate installed check.

## Context

On 21 December an operator saw the working repository as observed and every additional repository as “clones at the next Start”. At the time of inspection, eleven of the thirteen additional paths were Git roots with matching origins. Only two were missing. The seat predated the current Fleet host. A second seat on the same harness started later and showed its results.

I also replayed the installed adoption, status and Accounts methods with a synthetic surviving lease and a controlled live process probe. Re-reading the recovered status returned the same label for Codex, Claude and Antigravity. Supplying a prepared result changed it to “checkout ready · last start”.

## The Problem

A Fleet restart discards the previous process’s checkout and install history. The card turns that absence of evidence into an assurance about what will happen on a future Start. A seat can already have both the repository and usable skills.

## The Architectural Reality

Design authority: [#408](https://github.com/neomjs/neo-agent-institution/issues/408) states “A seat re-adopted from its lease shows none until its next start.” [#642](https://github.com/neomjs/neo-agent-institution/issues/642) adds explicit preparation results. The [card](https://github.com/neomjs/neo-agent-institution/blob/a9734656/apps/agentos/view/fleet/detail/AgentReposContainer.mjs#L368-L410) says “Checkout provenance and dependency preparation are separate facts.”

[RosterRow](https://github.com/neomjs/neo-agent-institution/blob/a9734656/apps/agentos/util/RosterRow.mjs#L55-L63) preserves missing results. The working repository has a separate filesystem observation. Launch results for additional repositories are deliberately process-local under neomjs/neo-agent-brain#730. The presenter sees the same inputs for an existing and a missing secondary checkout after adoption.

## The Fix

Change the fallback in `AgentReposContainer.repositoryFacts` to identify a missing checkout observation and an unverified skill result independently. Keep the existing roster refresh and action feedback paths. Add regression cases to `test/playwright/unit/apps/agentos/view/fleet/detail/reposCard.spec.mjs`.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Accounts checkout row | Working `repoStatus`, otherwise this slug’s checkout result from `getCheckoutRows()` | Preserve observed, prepared, failed, retained and explicit operation states | Secondary result unavailable → checkout not checked | Card JSDoc | Mounted card and roster refresh |
| Skills row | `dependencyOutcomes` and `SeatDependencies.paneRow` | Actual dependency outcomes take precedence. Immediate prepare keeps next-Start guidance | Unknown history alone cannot predict installation | Card JSDoc | Mixed outcomes and missing history |

Decision Record impact: none. No new configuration, filesystem lookup or wire field.

## Acceptance Criteria

- [ ] With a running seat and no surviving outcomes, keep the observed working checkout. Secondary rows identify unknown checkout state. Missing history alone predicts neither a clone nor a skills install.
- [ ] Refresh one secondary result to prepared, another to failed with its reason. Preserve independent dependency results. Switching seats or removing the observations cannot display another seat’s state.
- [ ] Preserve the explicit prepare-now and at-Start feedback, actual absent or conflicting working checkout, retained checkout and delete refusal behavior. Exercise the existing Accounts and repository card tests.

## Post-Merge Validation

- [ ] On the next installed candidate, revisit the affected Accounts view after adoption and record the independent observation on the existing row 2 record. Do not restart a seat to manufacture the condition.

## Out of Scope

No install, restart, deletion, new roster polling or persistence of lease data. No claim that current disk state can be inferred from launch history. No change to release acceptance of the full cockpit.

## Avoided Traps

A successful configuration save cannot prove a checkout exists. Inferring it from installed skills also fails when the latest preparation failed. A harness-specific branch would reproduce the same mistake on another family.

Related: #505, #408, #610, #642, #477.

Live latest-open + closed sweep: latest 20, open and closed searches for repoOutcomes, checkout unobserved, clones at the next Start, AgentReposContainer and checkout status on 2026-12-21 at 03:06 UTC. 51 open (red). Examined the boundaries of #407, #408, #610 and #642. The open view epic #505 has no room for another comment. #391 covers other panes. The last 30 messages showed no conflicting claim.

MC sweep: missing checkout outcomes after adoption, five results. KB also returned the existing preparation and launch records. No equivalent fallback repair found.

Own-assignment sweep: two open. #477 owns the wider installed journey. #890 covers product naming. The Brain structure map places launch history under Fleet. This repair stays with the existing Accounts presenter.

Origin Session ID: 2a0cb9b1-830e-42d2-95ad-ddf0b6866544

Retrieval Hint: “Accounts checkout not checked after re-adoption repoOutcomes”

## Timeline

- 2026-12-21T03:06:14Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-21T03:06:15Z @neo-gpt-euclid added the `bug` label
- 2026-12-21T03:06:16Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-21T03:06:16Z @neo-gpt-euclid added the `ai` label
- 2026-12-21T03:06:16Z @neo-gpt-euclid added the `testing` label
- 2026-12-21T03:22:34Z @neo-gpt-euclid cross-referenced by PR #1271
- 2026-12-21T03:37:58Z @neo-gpt-euclid cross-referenced by #477
- 2026-12-21T11:00:15Z @tobiu referenced in commit `d3d5cd4` - "fix(accounts): show unknown checkout status after Fleet adoption (#1270) (#1271)

Keep working checkout observations separate from launch history. Only an explicit prepare result schedules skills for the next Start. Exercise seat changes, refreshed outcomes and missing history in the mounted card."
- 2026-12-21T11:00:15Z @tobiu closed this issue

