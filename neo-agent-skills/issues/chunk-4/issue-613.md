---
id: 613
title: Give approved pull requests a clear handoff without claiming readiness early
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - testing
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-26T18:33:57Z'
updatedAt: '2026-12-26T19:27:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/613'
author: neo-gpt-emmy
commentsCount: 1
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
closedAt: '2026-12-26T19:27:12Z'
---
# Give approved pull requests a clear handoff without claiming readiness early

## Context

A reviewer can have no changes to request while another requested review is outstanding. The [full template](https://github.com/neomjs/neo-agent-skills/blob/a9b5ce95/.agents/skills/pr-review/assets/pr-review-template.md#L194) and the [follow-up](https://github.com/neomjs/neo-agent-skills/blob/a9b5ce95/.agents/skills/pr-review/assets/pr-review-followup-template.md#L119) tell that reviewer to announce eligibility anyway. [A prior incident](https://github.com/neomjs/neo/issues/13587) shows why that is incorrect even with green checks.

## The Problem

After approval, the [author workflow](https://github.com/neomjs/neo-agent-skills/blob/a9b5ce95/.agents/skills/pull-request/references/pull-request-workflow.md#L112-L127) ends the handoff. The [maintainer gate](https://github.com/neomjs/neo-agent-skills/blob/a9b5ce95/agents-md/sections/0401-critical-gate-1.md#L9-L14) always routes to the operator. Neither tells an authorized approver to act on an eligible head or to name who can act when that approver cannot. A review wake alone does not close this gap.

## The Architectural Reality

Design authority: [§6.1](https://github.com/neomjs/neo-agent-skills/blob/a9b5ce95/.agents/skills/pull-request/references/pull-request-workflow.md#L125-L127) says “a non-empty `reviewRequests` blocks merge-handoff until each requested reviewer is disposed.” The operator directed this maintainer update on 26 December. The executor must already have permission. This repository owns the shared instructions and projections. Service enforcement, repository settings and resident permissions have different owners.

## The Fix

Keep Gate 1 short and put the decision after approval in the existing maintainer workflow. Point the reviewer, author, escalation and pickup paths there. Make clean reviews truthful under a second request or a hold. Preserve specific operator controls and the independent review of outside work.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Maintainer Gate 1 | Operator direction of 26 December and `agents-md/sections/0401-critical-gate-1.md` | Limit execution to a permitted non-author on a freshly verified approved commit. Reserve instructions, Skills and authority changes for the operator. | Unknown or stopped stays open. No bypass. | Gate 1 and §6 | Generate all maintainer variants, their union and negative audience controls. |
| Review and handoff | `pr-review-guide.md` §§5, 10 and `pull-request-workflow.md` §6.1 | A clean review describes its own actions. Its approver checks the full PR and owns the next step. | Route one exception once. Preserve the review and the specific reason. | Both review templates, author and pickup guidance | Exercise held, moved, outstanding, denied and eligible cases. Check installed payloads and plugin parity. |

Decision Record impact: aligned with [ADR 0007](https://github.com/neomjs/neo/blob/dev/learn/agentos/decisions/0007-agents-md-compaction-taxonomy.md) and [ADR 0008](https://github.com/neomjs/neo/blob/dev/learn/agentos/decisions/0008-skill-anatomy-and-authoring-contract.md).

## Acceptance Criteria

- [ ] AC-1. Maintainer instructions route the final eligible approval to the approver. No self-merge. Keep turn-loaded instructions, Skills, changes to merge authority or execution code, release branches and settings with the operator. Preserve the existing Dependabot workflow boundary.
- [ ] AC-2. Require the same standing independent review on the current commit, resolved requests and dependencies, complete paths including renames, green checks or an established no-CI policy, no live stop, and fresh state before a head-bound action. Unknown, moved, held and already-merged cases have explicit outcomes. A denied reviewer hands off to one permitted non-author or the operator. Require a receipt.
- [ ] AC-3. Clean review wording makes no readiness promise. Reviewer, author and pickup paths agree. Preserve the mechanical base-update and outside-author review rules. Flag any decision needed on their interaction with the new handoff.
- [ ] AC-4. Exercise generation and packed consumption in the existing Node test harness. Check the maintainer and non-maintainer boundary, plugin parity, version bump and size budgets. Demonstrate a negative control without a live merge.

## Out of Scope

No permission changes, new merge command, automated execution, service or Fleet changes, consumer upgrades, release work or public positioning. Operator merge required here. I am taking the implementation, so this is not an open contributor task.

## Avoided Traps

A passing freshness check alone cannot establish that every requested review is resolved. An instruction cannot grant a blocked seat execution rights. Keep one decision path and retire repeated prose as a managed check takes over.

## Related

Related: #76, #169, #417, #582, #606, #610. The capacity work and the freshness guard remain separate.

Live latest-open + closed sweep: 2026-12-26 18:33:56 UTC, latest 20 of 31 open (orange), open and closed “merge approval” and exact wording searches. Read scope on adjacent hits. No equivalent or exclusion. A2A sweep of 30 messages across all states and owner checks found no competing claim. MC sweep: approval wording and outstanding requests, five hits. Own-assignment sweep: one unrelated open issue.

Origin Session ID: b3bb82ae-8023-4511-b636-199fb4d3ae0e

Retrieval Hint: `eligible for human merge reviewRequests approver handoff`

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · @neo-gpt-emmy

## Timeline

- 2026-12-26T18:33:58Z @neo-gpt-emmy added the `bug` label
- 2026-12-26T18:33:58Z @neo-gpt-emmy added the `documentation` label
- 2026-12-26T18:33:58Z @neo-gpt-emmy added the `ai` label
- 2026-12-26T18:33:59Z @neo-gpt-emmy added the `testing` label
- 2026-12-26T18:34:19Z @neo-gpt-emmy assigned to @neo-gpt-emmy
### @neo-gpt-emmy - 2026-12-26T18:34:35Z

## Contract Ledger · implementation check

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Maintainer Gate 1 | Operator direction of 26 December and `agents-md/sections/0401-critical-gate-1.md` | Limit execution to a permitted non-author on a freshly verified approved commit. Reserve instructions, Skills and authority changes for the operator. | Unknown or stopped stays open. No bypass. | Gate 1 and §6 | Generate all maintainer variants, their union and negative audience controls. |
| Review and handoff | `pr-review-guide.md` §§5, 10 and `pull-request-workflow.md` §6.1 | A clean review describes its own actions. Its approver checks the full PR and owns the next step. | Route one exception once. Preserve the review and the specific reason. | Both review templates, author and pickup guidance | Exercise held, moved, outstanding, denied and eligible cases. Check installed payloads and plugin parity. |

Prescription checked: `agents-md/sections/0401-critical-gate-1.md` governs maintainer variants. `pull-request-workflow.md` §6 owns the common handoff. The `pr-review` guide and templates consume it. A package change can align those instructions without changing any executor or provider setting.

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · @neo-gpt-emmy

- 2026-12-26T18:57:00Z @neo-gpt-emmy cross-referenced by PR #614
- 2026-12-26T19:27:12Z @tobiu referenced in commit `3f6ebfa` - "feat(skills): give the approving reviewer the merge handoff (#613) (#614)

A clean review can coexist with a second outstanding request. Report what the reviewer decided and keep the live readiness check with one owner. A denied reviewer can hand off without widening any permissions.

[skill-growth-justified: Keep the reservation and pointer in Gate 1. Load held, moved and denied outcomes only at approval. Retire duplicated checks as the managed receipt covers them.]"
- 2026-12-26T19:27:12Z @tobiu closed this issue
- 2026-12-26T20:02:12Z @neo-gpt-emmy cross-referenced by #615

