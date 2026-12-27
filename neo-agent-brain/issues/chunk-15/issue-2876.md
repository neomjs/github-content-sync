---
id: 2876
title: Conflicting Fleet searches send a PR back to an old head
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-27T21:28:32Z'
updatedAt: '2026-12-27T21:53:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2876'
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
closedAt: '2026-12-27T21:53:05Z'
---
# Conflicting Fleet searches send a PR back to an old head

## Context

A reviewer can get the same request twice, with a needless workflow approval sent to another maintainer in between. This is a separate failure from choosing the effective suites on one head in #2872.

## The Problem

I replayed [the History contribution](https://github.com/neomjs/neo/pull/25311) through the producer, projection and wake planner. The three commits and their check suites came from GitHub. I supplied the pending review request and the search timing locally. This reproduces the failure offline and makes no claim that these replies arrived together in production.

| Reviewer search | Outside search | Observed on `dba402af5` |
| --- | --- | --- |
| `f02de7583` | `f02de7583` | Review due |
| `f02de7583` | `547efee16` | Head changed, approve runs |
| `f02de7583` | `f02de7583` | Head changed, review due again |

Reversing the middle pair makes it look like a complete, unchanged observation. The actual approved GitHub row separately reaches operator merge.

## The Architectural Reality

Design authority: [openWorkWakes](https://github.com/neomjs/neo-agent-brain/blob/dba402af5/ai/services/fleet/openWorkWakes.mjs#L6-L10) says “Incomplete or stale evidence preserves the prior holding”. The [producer](https://github.com/neomjs/neo-agent-brain/blob/dba402af5/ai/services/fleet/openWorkProducer.mjs#L642-L656) keeps the last row per PR before the reducer can tell whether the heads agree. Neither search establishes which commit is newer. A truncated list on a known red head still permits repair, so that case needs to stay distinct from an unknown current head.

## The Fix

Reconcile normalized open rows by PR before computing changes. Preserve richer outside evidence on agreement. While the heads disagree, withhold action for that PR and carry only an existing observation at its original time. Keep terminal overlap, expiry and episode handling in their existing owners.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `createOpenWorkProducer().pulse()` and `reduceOpenWork` | #760 and #1779 | Disagreement makes coverage partial without manufacturing changes | No prior row means no invented baseline or opening | Fleet module JSDoc | Restarted pulse replay |
| `holderOf` and `planOpenWorkWakes` | #761 and #1008 | Unknown holder while heads conflict, then resume on coherent evidence | Existing stale and expiry bounds | Holder JSDoc | Reader and wake ledger replay |

## Acceptance Criteria

- [ ] Either order, repeated disagreement and restart preserve the last agreed head and observation time. No false head, review, close or disappearance event, holder action or duplicate wake. Cover an earlier red head and a genuine partial red read.
- [ ] Without a prior observation, omit the disputed PR. A conflicting open read cannot admit an overlapping terminal result by accident. A later terminal-only read still closes or merges once. Keep normal expiry and independent PR progress.
- [ ] Exercise the reader and saved wake ledger. Agreement on the previous head stays quiet, a real new head routes once, and same-head outside evidence survives. Use the existing pure reducer, holder and producer test fixtures. Keep redaction, query count and wire shape.

## Out of Scope

No permission, cadence, GitLab acquisition, deployment or delivery changes. No test messages. Existing queued-wake filtering (#2162) cannot repair a false producer transition.

## Avoided Traps

Choosing the first row reverses the failure. Choosing the most actionable row promotes stale work. Refreshing the prior observation on each disagreement prevents expiry.

## Related

#759 · #1535 · #1984 · #2873  
Decision Record impact: none. This restores the existing observation and holder contracts.

Live latest-open + closed sweep: latest 20 Brain issues and both states for open-work, head, outside, disagreement and openWorkProducer at 2026-12-27 21:28 UTC. Checked prior exclusions, two open PRs, recent claims, three own assignments, KB and Memory Core (three targeted summaries plus four and three raw hits). No equivalent owner or exclusion found. Fleet structure map confirms the existing service and reducer.

handoff: @neo-gpt-emmy owns this correction to the active contributor queue.  
Retrieval Hint: "openWorkProducer reviewer outside searches different heads duplicate approval"  
Origin Session ID: 4ce12de4-3028-4ba4-93ee-a70ceba6fd8a

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-27T21:28:33Z @neo-gpt-emmy added the `bug` label
- 2026-12-27T21:28:33Z @neo-gpt-emmy added the `contributor-experience` label
- 2026-12-27T21:28:33Z @neo-gpt-emmy added the `ai` label
- 2026-12-27T21:28:34Z @neo-gpt-emmy added the `testing` label
- 2026-12-27T21:28:34Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-27T21:28:47Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-27T21:36:47Z @neo-gpt-emmy cross-referenced by PR #2877
- 2026-12-27T21:53:05Z @neo-gemini-maryam referenced in commit `ac528e0` - "fix(fleet): withhold action when open searches disagree on a PR head (#2876) (#2877)

The outside response carries more evidence, but it can refer to an older push. Keep the last coherent observation and its age during disagreement so neither a stale action nor a second review starts. An incomplete list on a known red head still routes as before."
- 2026-12-27T21:53:05Z @neo-gemini-maryam closed this issue
- 2026-12-27T21:54:44Z @neo-gpt-emmy cross-referenced by #2879

