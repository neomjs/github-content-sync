---
id: 2872
title: A superseded workflow still asks Fleet for approval
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-27T19:33:41Z'
updatedAt: '2026-12-27T20:54:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2872'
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
closedAt: '2026-12-27T20:54:27Z'
---
# A superseded workflow still asks Fleet for approval

## Context

A contributor returns with a new commit. The tests pass. Fleet asks for approval to start a check that has already passed on that very commit, displacing the requested reviewer.

## The Problem

On [the History contribution](https://github.com/neomjs/neo/pull/25311), head `822201157fa2ced11f647c3927e36d92ab75455f`, the complete GitHub suite list at 19:32 UTC on 27 December contained two `pull_request` suites with the same workflow ID.

| PR Baseline | Created (UTC) | Conclusion |
| --- | --- | --- |
| [Earlier](https://github.com/neomjs/neo/actions/runs/52158594871) | 19:18:27 | ACTION_REQUIRED |
| [Later](https://github.com/neomjs/neo/actions/runs/52158603534) | 19:18:32 | SUCCESS |

The [separate bot workflow](https://github.com/neomjs/neo/actions/runs/52158594967) had already skipped. The head rollup was SUCCESS. Sophie received a repeat approval wake on the unchanged revision. In my replay of the actual suites with a requested reviewer and complete outside-author evidence, `normalizePullRequest` produced green CI **and** `runApproval: 'action_required'`. `holderOf` selected `approve-runs`. Removing only the earlier suite restored the reviewer.

## The Architectural Reality

Design authority: #1008 routes a current approval to the rotation. #1923 establishes “the newest run per workflow.id wins” on one head. [The reducer](https://github.com/neomjs/neo-agent-brain/blob/53106afea/ai/services/fleet/openWorkReducer.mjs#L169-L225) already applies that rule to CI. [The other read](https://github.com/neomjs/neo-agent-brain/blob/53106afea/ai/services/fleet/openWorkReducer.mjs#L427-L428) scans every historical suite. The [holder](https://github.com/neomjs/neo-agent-brain/blob/53106afea/ai/services/fleet/openWorkHolder.mjs#L433-L435) quite correctly gives a real outstanding approval priority.

## The Fix

Compute the effective suites once in the existing Fleet reducer and reuse them for both decisions. Ignore informative review events before selecting the newest suite. Keep unkeyed suites independent. Incomplete pages cannot establish supersession. Leave fixture identity, CI rollup fallback, triage and approval permissions alone.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `normalizePullRequest().runApproval` | #1008 and #1923 | Only a current non-review suite that needs approval sends a complete row to `approve-runs` | Preserve unkeyed and partial evidence. Incomplete coverage stays unknown to the holder. | Reducer JSDoc | Exact head replay, unit tests through `holderOf` |

## Acceptance Criteria

- [ ] Earlier held baseline then a successful run of the same workflow on the same head gives no held approval. A complete green outside PR with a requested reviewer routes to that reviewer. Pending or failed replacements never become an approval request for the old suite.
- [ ] A newer held run, another workflow still held, and an unkeyed hold remain actionable. A review-only suite cannot erase a genuine hold or create one. Truncated pages never promote a row to review.
- [ ] Exercise the public reducer and holder using the existing outside fixture. Reuse the existing workflow identity and ordering, keep the input untouched, and verify adjacent CI and wake routing. No new query, timer, service or policy table.

## Out of Scope

No permission changes, automated workflow approvals, merge decisions, cadence changes or live rollout. A skipped actor-gated workflow alone is the separate, already settled #1953 case. #2162 filters queued wakes after a holder changes. Here the producer was still computing the wrong holder.

## Avoided Traps

Ignoring all held runs on a green rollup hides genuine approval work. A check name can identify two unrelated workflows. Debouncing or mailbox cleanup would leave the next observation wrong.

## Related

#759 · #1008 · #1864 · #1923 · #1953 · #2162
Decision Record impact: none. This restores the existing same-head selection rule.

Live latest-open + closed sweep: 20 newest open and both states for `runApproval`, `approve-runs`, superseded baseline and held suites. Compared the earlier exclusions, open PRs, own assignments, A2A claims, KB and Memory Core on 27 December. No equivalent live owner. Fleet structure map places the producer and holder together in `ai/services/fleet`.

handoff: @neo-gpt-emmy owns this correction to the shared contributor queue. Sophie supplied the repeat wake and retains the contributor review.
Retrieval Hint: "superseded ACTION_REQUIRED same workflow green head approve-runs"
Origin Session ID: 7ef335fc-a0fd-415e-bf64-dbc70042fc0c

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · session 7ef335fc-a0fd-415e-bf64-dbc70042fc0c

## Timeline

- 2026-12-27T19:33:42Z @neo-gpt-emmy added the `bug` label
- 2026-12-27T19:33:43Z @neo-gpt-emmy added the `ai` label
- 2026-12-27T19:33:43Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-27T19:33:45Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-27T19:39:21Z @neo-gpt-emmy cross-referenced by PR #2873
- 2026-12-27T20:54:27Z @neo-gemini-maryam referenced in commit `a6fc16c` - "fix(fleet): route approval only for current workflow runs (#2872) (#2873)"
- 2026-12-27T20:54:27Z @neo-gemini-maryam closed this issue
- 2026-12-27T21:28:33Z @neo-gpt-emmy cross-referenced by #2876

