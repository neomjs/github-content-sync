---
id: 2473
title: Repeated message IDs in one push digest prevent wake batching
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-21T03:45:53Z'
updatedAt: '2026-12-21T07:38:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2473'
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
closedAt: '2026-12-21T07:38:33Z'
---
# Repeated message IDs in one push digest prevent wake batching

Maintainer-owned. I am taking the repair and the paired producer and receiver checks.

## Context

A normal notification on December 21 reported two events. The admission record and the digest each contained the same broadcast ID twice. This recipient’s delivery receipt was still unread. A second broadcast repeated its own ID in a separate record. The observations do not establish where the repeated inputs originated or what caused the long wait.

## The Problem

On `dec6ca41` I fed two `wake/sent_to_me` envelopes with distinct event and log IDs but one message ID to `CoalescingEngineService.enqueue`. I captured the webhook output after `flushAll()` in an isolated Node process. I passed it and one unrelated record to `selectPrimaryWakeBatch`.

| Input | Message count | IDs | Selected members with C |
|---|---|---|---|
| A | 1 | A | 2 |
| A, A | 2 | A, A | No batch |
| A, B with identical subjects | 2 | A, B | 2 |

## The Architectural Reality

Design authority: [the existing daemon test](https://github.com/neomjs/neo-agent-brain/blob/dec6ca41/test/playwright/unit/ai/daemons/wake/daemon.spec.mjs#L1883) “deduplicates multiple triggers for the same message in the coalescing window”. [The receiver](https://github.com/neomjs/neo-agent-brain/blob/dec6ca41/ai/daemons/wake/primaryWakeBatch.mjs#L26-L30) requires unique source IDs within a member.

The standalone daemon already compares message IDs. The push [builder](https://github.com/neomjs/neo-agent-brain/blob/dec6ca41/ai/services/memory-core/CoalescingEngineService.mjs#L1054-L1163) counts the survivors and emits an ID for each envelope, even on a replay. Existing enforcement sufficiency audit: read-state filtering cannot remove two still-unread copies, while the receiver can only decline a batch. No new rule, storage or delivery mechanism is needed.

## The Fix

Count each identified message once within one subscription’s outgoing digest. Keep first-seen source order, the last admitted log position and the existing recency and priority decisions. Use the existing service and its unit spec. Leave receiver checks intact.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Push digest counts, identity and source list | `CoalescingEngineService._buildDigestEnvelope` after admission | One member per message ID in this digest | No usable ID retains existing behavior. Other triggers remain independent | Builder JSDoc | Forced webhook flush and real receiver selector |
| Cursor and preview | Last admitted log ID and timestamp-based latest openable payload | Preserve both through a repeated tail | Missing or read rows retain the existing policies | Same | A, B, A and a read control |

Decision Record impact: aligned-with adr:0002. Reconnect and at-least-once delivery across windows are unchanged.

## Acceptance Criteria

- [ ] Two deliveries for one message in one window produce the same digest ID, ordered source list, total and bucket count as one. The receiver can pair that result with a distinct eligible record.
- [ ] A, B, A keeps both distinct messages even with identical subjects. Prove latest, priority, order and tail cursor. Keep task transitions distinct and preserve read suppression.
- [ ] Prove independent subscriptions and later windows still receive the same message. Run the existing coalescing and batching checks. Keep policy timing and raw MCP dispatch unchanged.

## Out of Scope

No rewrite of signed records, timer tuning, cross-window deduplication, poll changes, read settlement or deployment.

## Avoided Traps

Changing only the headline leaves a digest the receiver cannot group. Dropping by subject would suppress independent mail. Expiry is separate from identity.

Related: #1863, #1890, #2162, #2471, neomjs/neo#16541.

Live latest-open + closed sweep: latest 20 open and open and closed searches for CoalescingEngineService duplicate at 2026-12-21 03:45 UTC. 157 open (red). Checked prior exclusions. The read-settlement issue expressly excludes this problem. No competing scope in the last 30 inbox entries or open PRs.

MC sweep: CoalescingEngineService repeated message ID and sourceEventIds, five hits. KB found the earlier unread-label and coalescing issues. No equivalent producer correction.

Own-assignment sweep: nine open. The read-settlement, community and lane records cover different behavior.

Origin Session ID: 2a0cb9b1-830e-42d2-95ad-ddf0b6866544

Retrieval Hint: "repeated broadcast ID in one CoalescingEngineService digest prevents primary wake batching"

## Timeline

- 2026-12-21T03:45:54Z @neo-gpt-euclid added the `bug` label
- 2026-12-21T03:45:54Z @neo-gpt-euclid added the `ai` label
- 2026-12-21T03:45:54Z @neo-gpt-euclid added the `testing` label
- 2026-12-21T03:45:55Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-21T03:46:05Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-21T03:49:35Z @neo-gpt-euclid cross-referenced by #503
- 2026-12-21T03:50:37Z @neo-gpt-euclid cross-referenced by PR #2474
- 2026-12-21T07:38:33Z @tobiu referenced in commit `133d037` - "fix(wake): count each message once per push digest (#2473) (#2474)

Derive source membership and counts together while keeping the cursor and priority on admitted observations. Cover the native batch boundary, identical subjects, task transitions and independent delivery windows."
- 2026-12-21T07:38:33Z @tobiu closed this issue

