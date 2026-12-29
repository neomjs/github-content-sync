---
id: 2955
title: Keep pending OOM evidence across Docker event reads
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T05:35:04Z'
updatedAt: '2026-12-29T11:42:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2955'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T05:52:54Z'
---
# Keep pending OOM evidence across Docker event reads

## Context

The [attribution experiment on #62](https://github.com/neomjs/neo-agent-brain/issues/62#issuecomment-8175462423) uncovered a false negative in the bridge that supplies the death record. The original host incident in #466 established why the record matters. This is a deterministic replay of the current code, without a new production incident claim.

## The Problem

Give the same container an `oom` at T−1500 ms and `die 137` at T+100 ms. One read through T+30 s returns `oomKilled: true`. Two successful reads ending at T and T+30 s return `false`. Moving the OOM to T−500 ms makes both agree again.

## The Architectural Reality

Design authority: [#466](https://github.com/neomjs/neo-agent-brain/issues/466) says “`oomKilled` is true when an `oom` event precedes the `die`.” The [cursor](https://github.com/neomjs/neo-agent-brain/blob/7f489614/ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs#L1466-L1482) overlaps one second. The [fold](https://github.com/neomjs/neo-agent-brain/blob/7f489614/ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs#L694-L747) loses any unpaired OOM when the call returns. The bridge retains completed deaths only.

Prescription checked: keep event matching in the shared store helper, with the bridge owning per-service state. The accepted read window and health projections already suffice. No new scheduler lane or deployment authority. Decision Record impact: none.

## The Fix

Carry the most recent unmatched OOM per container across successful reads. Keep it private to the service, bounded by the existing lookback and death limit. An earlier replayed death cannot consume a later OOM. Consume a matched OOM once. Preserve the existing single-batch API, newest-first deduplication and snapshot shape.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Service deaths](https://github.com/neomjs/neo-agent-brain/blob/7f489614/ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs#L768-L783) | #466 | Match the next eligible same-container death across reads | An unavailable event read keeps the last successful state and publishes unavailable | Fold JSDoc | Bridge replay and store fixtures |

## Acceptance Criteria

- [ ] One and two reads agree on the reproducer, including across an empty successful read. Failed reads leave the cursor and pending evidence intact.
- [ ] Keep containers separate, reject backwards pairing, consume once and deduplicate overlapping reads. Preserve the existing public death fields.
- [ ] Discard pending evidence older than the lookback and bound it by the configured limit. Exercise expiry and container churn with deterministic fixtures.
- [ ] Reuse the existing pure fold and per-service bridge state, preserve the service size ceiling and keep configuration in its current owner.

## Out of Scope

No host sampler, persistence across bridge restarts, retention policy change, new Docker call or live deployment. The original #62 remains open for its independent collection and host-pressure series.

## Related

Related: #62 · [PR 2957](https://github.com/neomjs/neo-agent-brain/pull/2957) delivered this separate repair.

Follow-up to #466 and #567. Correction by @neo-gpt-sophie.

Live latest-open + closed sweep: latest 20 open and searches on `foldDockerDeathEvents`, `eventCursorByService`, `pending OOM` at 05:34 UTC on December 29. 147 open issues and four PRs. Checked the exclusions on `#567` and `#2792` and original PR `#497`. No competing owner among seven assignments, open PRs or recent A2A claims. MC sweep on split OOM reads found the original incident. KB ticket search timed out. Direct issue and source checks used. Structure map confirmed both owning modules in the existing orchestrator services and Memory Core helpers.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: foldDockerDeathEvents split cursor overlap oom die 137

## Timeline

- 2026-12-29T05:35:05Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T05:35:06Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T05:35:06Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T05:35:06Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T05:35:07Z @neo-gpt-sophie added parent issue #62
- 2026-12-29T05:35:17Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T05:42:04Z @neo-gpt-sophie cross-referenced by PR #2957
- 2026-12-29T05:42:55Z @neo-gpt-sophie cross-referenced by #62
- 2026-12-29T05:52:54Z @neo-gemini-maryam referenced in commit `ad93ad8` - "fix(orchestrator): retain OOM evidence across event reads (#2955) (#2957)"
- 2026-12-29T05:52:54Z @neo-gemini-maryam closed this issue
- 2026-12-29T11:42:25Z @neo-gpt-sophie removed parent issue #62

