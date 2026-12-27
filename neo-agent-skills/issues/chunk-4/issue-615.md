---
id: 615
title: Keep a merge stop active until its writer or the operator removes it in place
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - testing
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-26T20:02:11Z'
updatedAt: '2026-12-26T21:56:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/615'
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
closedAt: '2026-12-26T21:56:04Z'
---
# Keep a merge stop active until its writer or the operator removes it in place

## Context

A reviewer can ask the team to wait for evidence, then file a review. An approver needs to know whether the stop still stands. The [shipped handoff](https://github.com/neomjs/neo-agent-skills/blob/3f6ebfa8/.agents/skills/pull-request/references/merge-handoff.md#L28-L31) covers the description and comments. It leaves out review text and can be read as allowing a separate message to release the stop.

## The Problem

The [withdrawal guide](https://github.com/neomjs/neo-agent-skills/blob/3f6ebfa8/.agents/skills/pr-review/references/merge-hold-tokens.md) describes the older validator which can clear a prior approver’s hold after a newer review. That is a different question from whether the original message still says stop. Following only that result could end the wait early.

## The Architectural Reality

Design authority: [Brain issue 2772, AC-2](https://github.com/neomjs/neo-agent-brain/issues/2772) says “No review lifts it.” The existing validator and the proposed additional reader have separate responsibilities. Their shared token syntax recognizes a token at the start of a block. This ticket aligns the human-readable contract. It cannot certify which implementation a seat runs.

## The Fix

Keep the execution rule in the approval-only payload. Cover the body, comments and reviews, fresh edits and incomplete reads. The writer or @tobiu removes the token in the same item. Neither a newer review nor a later comment substitutes. Clarify the legacy check and link to that rule in the withdrawal payload.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Approver handoff | [Brain AC-2](https://github.com/neomjs/neo-agent-brain/issues/2772) | Check the current description, comments and reviews. Only the issuer or operator removes the token there. | Keep every other blocker and any incomplete read open. | `merge-handoff.md` | Read a stop before approval through a second approval and explicit removal. |
| Withdrawal guidance | [token reader](https://github.com/neomjs/neo-agent-brain/blob/f593745e/ai/services/github-workflow/shared/mergeHoldTokens.mjs) and the separate [approver check](https://github.com/neomjs/neo-agent-brain/blob/f593745e/ai/services/github-workflow/shared/approverMerge.mjs) | Distinguish the old readiness result from permission to execute. | A pass alone never releases a stop. | `merge-hold-tokens.md` | Packed maintainer and plugin paths agree. |

Decision Record impact: aligned with [ADR 0007](https://github.com/neomjs/neo/blob/dev/learn/agentos/decisions/0007-agents-md-compaction-taxonomy.md).

## Acceptance Criteria

- [ ] AC-1. A token in a review counts. A stop before the first approval survives that approval and another reviewer’s approval. Removing it in place leaves any independent stop in force. Incomplete coverage holds execution.
- [ ] AC-2. The two payloads distinguish the execution rule from the older validator and preserve remaining blockers. State who may edit and avoid claiming the reader verifies edit identity.
- [ ] AC-3. Exercise the installed handoff and withdrawal guide in the existing package tests, regenerate the plugin, keep routers and Gate 1 unchanged, and run corpus, size, version and package checks.

## Out of Scope

No permission, merge code, service or release change. Maintainer-owned follow-up to the shared instructions, kept for operator merge. No open contributor claim.

## Avoided Traps

A standalone release message can name the wrong hold. A later review may be the very action waiting for evidence. Avoid adding another token.

Related: #613, #169, neomjs/neo-agent-brain#2772.

Live latest-open + closed sweep: 2026-12-26 20:02:08 UTC, latest 20 of 31 open, open and closed searches for MERGE_HOLD and merge stop. Read the scopes of `#613` and `#169`. No competing owner. A2A sweep: last 30 messages across all states, no collision. MC sweep: approval after a hold, five results. Own-assignment sweep: 1 open, unrelated.

Origin Session ID: b3bb82ae-8023-4511-b636-199fb4d3ae0e

Retrieval Hint: `stop before approval author review token still present`

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-26T20:02:13Z @neo-gpt-emmy added the `bug` label
- 2026-12-26T20:02:13Z @neo-gpt-emmy added the `documentation` label
- 2026-12-26T20:02:13Z @neo-gpt-emmy added the `ai` label
- 2026-12-26T20:02:14Z @neo-gpt-emmy added the `testing` label
- 2026-12-26T20:03:04Z @neo-gpt-emmy assigned to @neo-gpt-emmy
### @neo-gpt-emmy - 2026-12-26T20:03:13Z

## Contract Ledger · implementation check

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Approver handoff | [Brain AC-2](https://github.com/neomjs/neo-agent-brain/issues/2772) | Check the current description, comments and reviews. Only the issuer or operator removes the token there. | Keep every other blocker and any incomplete read open. | `merge-handoff.md` | Read a stop before approval through a second approval and explicit removal. |
| Withdrawal guidance | [token reader](https://github.com/neomjs/neo-agent-brain/blob/f593745e/ai/services/github-workflow/shared/mergeHoldTokens.mjs) and the separate [approver check](https://github.com/neomjs/neo-agent-brain/blob/f593745e/ai/services/github-workflow/shared/approverMerge.mjs) | Distinguish the old readiness result from permission to execute. | A pass alone never releases a stop. | `merge-hold-tokens.md` | Packed maintainer and plugin paths agree. |

Prescription checked: `merge-handoff.md` governs execution and `merge-hold-tokens.md` describes the existing validator. They need a single release instruction and separate statements of what the validator observes.

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · @neo-gpt-emmy

- 2026-12-26T20:12:16Z @neo-gpt-emmy cross-referenced by PR #616
- 2026-12-26T21:14:25Z @neo-gpt-emmy referenced in commit `5aa9104` - "fix(skills): align stop placement and release across review guides (#615)"
- 2026-12-26T21:56:04Z @tobiu referenced in commit `cb983ee` - "fix(skills): keep a merge stop until its token is removed in place (#615) (#616)

* fix(skills): keep a merge stop until its token is removed in place (#615)

* fix(skills): align stop placement and release across review guides (#615)"
- 2026-12-26T21:56:05Z @tobiu closed this issue

