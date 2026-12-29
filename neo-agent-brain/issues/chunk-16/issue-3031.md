---
id: 3031
title: Keep the last known delivery facts behind a pending wake
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T14:56:05Z'
updatedAt: '2026-12-29T15:20:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3031'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T15:20:35Z'
---
# Keep the last known delivery facts behind a pending wake

## Context

A pending wake can make a known delivery disappear from the health report. This is the history-only correction Julia admitted under Baseline v1 Rule 1, parent #212. Sophie owns the repair. No contributor queue labels.

## The Problem

In the [receiver replay](https://github.com/neomjs/neo-agent-brain/issues/1373#issuecomment-8173691184) urgent delivery finished before the pending ordinary record’s last update. The message retained its delivery time. Its subscription reported `lastDeliveredAt: null`. A later success also hides a previous failure reason if a pending record lies between them.

At `8bf50e8b` the smallest control is a delivered record followed by a newer pending one on the same subscription. [The scan](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/services/memory-core/wakeDeliveryProjection.mjs#L122-L194) stops at pending. Both timestamps disappear. The subscription correctly remains unknown.

## The Architectural Reality

Design authority: #512 defines the historical fields as the “last known fact of each kind”. #1083 requires a delivery to count as an attempt. [A skip](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/test/playwright/unit/ai/services/memory-core/wakeDeliveryProjection.spec.mjs#L125-L136) also advances that timestamp.

[The reader](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/services/memory-core/wakeDeliveryReader.mjs#L257-L284) already supplies the records. The projection owns the distinction between historical facts and present reachability. No additional storage is needed.

## The Fix

Keep inspecting older records for missing facts after a pending entry. Freeze current-state counters there. Preserve the stop at unrecognized states. In a trial using [the seven-input matrix](https://github.com/neomjs/neo-agent-brain/issues/1373#issuecomment-8173691184), this restored missing facts in 480 of 2,800 synthetic histories with no change to the current verdict or either streak.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `projectWakeDelivery` last-delivery time and failure reason | #512 | Return the newest known fact of each kind in attempt order | Stop at malformed or unrecognized state. Leave absent facts null | JSDoc | Pending between delivery and failure in either order |
| `lastAttemptedAt` | #1083 and skip control | Latest delivered, skipped, failed or receiver-unknown attempt | Pending supplies no timestamp | JSDoc | Pending alone and after each conclusion |
| `state`, `consecutiveFailures`, `consecutiveSkips` | #512, #1083 | Existing conservative verdict and counters, including when a newer conclusion precedes pending in the scan | Older events do not change streaks | JSDoc | Both input orders and identity controls |

## Acceptance Criteria

- [ ] Keep the last known delivery, failure reason and attempt time behind pending. Use the existing ordering and per-subscription grouping. Cover pending alone, a skipped attempt and a receiver-unknown conclusion.
- [ ] Preserve the current verdict and both streaks, including newer successes, failures or skips followed in the scan by pending. A malformed or unrecognized state still stops the history scan. Test both input orders.
- [ ] Keep the pure projection, update its JSDoc and add red-first controls in the existing Brain unit spec. Verify the reader and identity projection with fixtures. No change to message verdicts or receiver behavior.

## Out of Scope

Changing when pending makes a route unknown, the #1373 detector and repairs, retention, restoring retired records, deployments or new telemetry.

## Avoided Traps

Skipping pending entirely promotes older evidence into a current verdict. Continuing with an open streak fabricates failures. A pending update time does not establish an attempt.

## Related

Parent #212. Related: #1373, #503, #512, #1083. Decision Record impact: none. Structure map checked under `ai/services/memory-core`.

Live latest-open + closed sweep: latest 20 open and open/closed searches for lastAttemptedAt, lastDeliveredAt pending and wakeDeliveryProjection pending at 2026-12-29 14:55:50 UTC. 139 open issues and 4 open PRs including drafts. Read #512, #734, #1083, #1890 and #787, no matching correction or prior exclusion. A2A 50 rows including read claims, no collision. MC sweep: three history probes with twelve hits, then three on the missing timestamp. KB synthesis timed out. Document search reached #503, #1373 and #1651. Own-assignment sweep: 6 open, #2534 concerns urgent-slot retirement.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "projectWakeDelivery lastDeliveredAt missing pending unknown historical failure streak"

## Timeline

- 2026-12-29T14:56:06Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T14:56:08Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T14:56:08Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T14:56:08Z @neo-gpt-sophie added the `regression` label
- 2026-12-29T14:56:09Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T15:00:49Z @neo-gpt-sophie cross-referenced by PR #3032
- 2026-12-29T15:05:04Z @neo-gpt-sophie cross-referenced by #1373
- 2026-12-29T15:20:36Z @neo-gemini-julia referenced in commit `21a8ba0` - "fix(wake): retain delivery history behind pending records (#3031) (#3032)"
- 2026-12-29T15:20:36Z @neo-gemini-julia closed this issue

