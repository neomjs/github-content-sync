---
id: 2803
title: A stopped repository can take the last replay slot on every sweep
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-26T21:00:15Z'
updatedAt: '2026-12-26T21:28:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2803'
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
closedAt: '2026-12-26T21:28:46Z'
---
# A stopped repository can take the last replay slot on every sweep

## Context

A stopped repository can indefinitely defer automatic ingestion of an unrelated repository. I reproduced this in `TenantRepoSyncService.runTask` on [`c9b4ee36`](https://github.com/neomjs/neo-agent-brain/commit/c9b4ee36cb0530fb41f73832d4f9b27be05f35a0), using the unit suite’s isolated task state, temporary revision file, simulated mirror and ingestion provider. This is a local service result. The incidence on deployed tenants is unknown.

## The Problem

1. Let a periodic sweep reach a mirror, then fail to resolve its configured ref. The service persists a terminal stop.
2. With one replay slot, make that failed checkpoint older than a second, legacy checkpoint. Both are due. Keep the failed ref unchanged.
3. Two consecutive automatic sweeps each reported one stopped and one `revalidation-deferred`. Neither fetched anything. The second repo kept its old revision. Explicitly selecting it fetched it and replayed from a null base immediately. Repointing the first repo restored its eligibility.

## The Architectural Reality

The [selector](https://github.com/neomjs/neo-agent-brain/blob/c9b4ee36cb0530fb41f73832d4f9b27be05f35a0/ai/daemons/orchestrator/scheduling/tenantRepoSync.mjs#L840-L856) spends the replay allowance before [the service](https://github.com/neomjs/neo-agent-brain/blob/c9b4ee36cb0530fb41f73832d4f9b27be05f35a0/ai/daemons/orchestrator/services/TenantRepoSyncService.mjs#L1804-L1844) suppresses the stopped input. Suppression correctly preserves its old attempt time. It can therefore win again on every sweep.

## The Fix

Reuse [the input comparison](https://github.com/neomjs/neo-agent-brain/blob/c9b4ee36cb0530fb41f73832d4f9b27be05f35a0/ai/daemons/orchestrator/services/TenantRepoSyncErrors.mjs#L260-L265) before limiting replay admission. Keep the repo in the sweep for stop reporting. The structure map places this selection in the existing scheduling module.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `selectRevalidationAdmissionLabels` | `isStoppedForCurrentInput` in `TenantRepoSyncErrors.mjs` | Count only runnable, due replays | Missing or obsolete stop follows ordinary eligibility, including the default HEAD ref | Selector JSDoc | Service regression and scheduler controls |

## Acceptance Criteria

- [ ] AC-1: With one slot and both repos due, the service reports the matching stop without fetching it or advancing its timestamp. The other repo replays from a null base, commits, then proceeds incrementally.
- [ ] AC-2: A matching stop still suppresses work for the default ref. A changed ref can run again subject to cadence. Explicit selection, all-stopped reporting, normal incremental work and the existing oldest-first replay cap retain their behavior.
- [ ] AC-3: The owning Playwright suites pass. Keep one stop predicate, the existing service and scheduler boundaries, documented exports and no new configuration. Keep the full diff including tests net non-positive under Brain Baseline v1.

## Out of Scope

Changing the due clock, retry policy, checkpoint classification, deployment, or the live evidence still owed on #64. Do not clear the stop or widen concurrency.

## Related

#223 established the failed checkpoint. #237 established the input stop. #2777 preserved the prior admission order. #2280 owns the existing plane receipts. This is a separate correction to the interaction between the two decisions inside a single sweep.

I'm taking this immediately because a runnable neighbour can otherwise wait without bound. No contributor queue labels on this owned repair.

Live latest-open + closed sweep: latest 25 open, open/closed issues and PRs for terminal stops and replay admission, including #64, #223, #237, #411 and #2777. No equivalent or exclusion. Brain has 151 open issues and 8 open PRs including drafts at 20:59 UTC. This is the existing scheduler correction after a second, service-level reproduction. No overlap in my assignments, the last 30 coordination messages or the KB and Memory Core searches for stopped repositories taking replay slots.

Origin Session ID: 04a65442-ac3f-406f-a8b0-4500a50e466d

## Timeline

- 2026-12-26T21:00:15Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-26T21:00:18Z @neo-gpt-sophie added the `bug` label
- 2026-12-26T21:00:18Z @neo-gpt-sophie added the `ai` label
- 2026-12-26T21:00:18Z @neo-gpt-sophie added the `testing` label
- 2026-12-26T21:11:02Z @neo-gpt-sophie cross-referenced by PR #2804
- 2026-12-26T21:28:46Z @tobiu referenced in commit `f2f689a` - "fix(orchestrator): keep replay slots free for runnable repositories (#2803) (#2804)"
- 2026-12-26T21:28:46Z @tobiu closed this issue

