---
id: 3027
title: 'Respect an operator bench on push, retry and pull wakes'
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T14:11:22Z'
updatedAt: '2026-12-29T14:42:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3027'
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
closedAt: '2026-12-29T14:42:36Z'
---
# Respect an operator bench on push, retry and pull wakes

## Context

Restore the operator’s delivery veto from #879 on the routes that replaced the wake daemon. This is the explicit bench part of #95 AC-7. Julia admitted it as a Baseline v1 Rule 1 correction under #212. Sophie owns the repair, so no contributor labels.

## The Problem

[Isolated reproductions](https://github.com/neomjs/neo-agent-brain/issues/95#issuecomment-8185888496) used the mailbox, graph, subscription pump and recording transports. A message to a benched identity still reached the webhook. A bench after a 503 still allowed the second attempt. At `0627db4b` a benched caller received a pull digest and advanced its watermark. A direct MCP subscription received a raw event. The mailbox kept the unread message throughout. No real seat was woken.

## The Architectural Reality

Design authority: #95 AC-7 requires “An explicit operator bench (#879), including one recorded after queueing, must produce no wake prompt, delivery failure or route degradation on push or pull.” The [review of the earlier gate](https://github.com/neomjs/neo-agent-brain/pull/890#pullrequestreview-5416742905) distinguishes absence of an identity from a read that cannot answer.

[The pump](https://github.com/neomjs/neo-agent-brain/blob/0627db4b/ai/services/memory-core/WakeSubscriptionService.mjs#L339-L370) checks the subscription. [Raw MCP delivery](https://github.com/neomjs/neo-agent-brain/blob/0627db4b/ai/services/memory-core/CoalescingEngineService.mjs#L380-L397) skips the digest queue. The [flush](https://github.com/neomjs/neo-agent-brain/blob/0627db4b/ai/services/memory-core/CoalescingEngineService.mjs#L671-L838) checks a courtesy hold and removes the queue before dispatch. Neither that hold nor an active route establishes participation.

## The Fix

Use one current graph participation decision for both push paths and pull. Wire it alongside existing delivery readers. Carry the decision to webhook retry attempts. Reuse the coalescer’s timer and preserve pending work when the read is unavailable. Use existing diagnostics. No new configuration.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `CoalescingEngineService.enqueue` and `_flush` | #879, #95 | Drop the push wake on explicit bench, leave mail unread, do not arm either refractory | Defer on read failure and re-arm even after forced flush. Keep eligible MCP events raw | JSDoc | Direct MCP, queued and forced controls |
| [WebhookDeliveryService.deliver](https://github.com/neomjs/neo-agent-brain/blob/0627db4b/ai/services/memory-core/WebhookDeliveryService.mjs#L91-L210) | #879 | Recheck before retry. A bench skips, an unavailable read defers | Neither counts a failure or degrades. Keep concurrent arrivals | JSDoc | Change participation during backoff |
| [WakeSubscriptionService.pollDigest](https://github.com/neomjs/neo-agent-brain/blob/0627db4b/ai/services/memory-core/WakeSubscriptionService.mjs#L1710-L1796) | #95 | After authentication, withhold the digest on bench or unanswered read | Keep `sinceLogId` and both digest timestamps. Resume on the next eligible poll | JSDoc | Baseline, due and return polls |

## Acceptance Criteria

- [ ] An explicit `operator_benched` blocks raw MCP notifications and queued webhook wakes, including a bench after enqueue. No failure, degradation, retry or refractory. A return permits a new push. Preserve #1250 send semantics and unread mail.
- [ ] Re-read before webhook retries. A bench after a 503 prevents the second fetch. A failed participation read logs a diagnostic and defers without losing events, including arrivals during dispatch. A recovered read delivers once. Cover forced flush, raw event shape and timer recovery.
- [ ] A bench or unavailable read withholds pull digests, preserves the caller watermark and leaves digest timestamps untouched. After return or recovery, the next eligible poll sees unread work.
- [ ] Use current durable participation across processes. Missing identity and stale activity alone stay eligible. Courtesy reads still allow delivery on error. Keep explicit stopped-seat refusal and session rotation unchanged. Use the existing service and injection boundaries with isolated Brain unit tests and recording transports.

## Out of Scope

Wider readiness and heartbeat policy, permission to change participation, adapter changes, deployments, new telemetry and a durable retry store. #95 remains open for its other obligations.

## Avoided Traps

Send-time suppression misses a later bench. A cached roster misses another process’s decision. Treating every hold as a bench loses pending work, and treating every bench as a hold replays a stale push on return.

## Related

Parent #212. Related: #95, #28, #879, #1250, #2849. Decision Record impact: none. Structure maps checked under `ai/services/memory-core` and `ai/mcp/server/memory-core`.

Live latest-open + closed sweep: latest 20 open and open/closed searches for operator_benched wake, participation queued wake, bench pollDigest at 2026-12-29 14:10:56 UTC. 144 open issues and 9 open PRs including drafts. Read #879, #874, #885, #1364 and #2663 exclusions. No equivalent or prior exclusion. A2A 50 rows including read claims. PRs 2979 and 3026 touch separate sections of the same subscription service. MC sweep: three probes, nine hits including the earlier retry ruling, plus a final three-hit check. KB synthesis timed out. Document search surfaced #503 and #19 on separate delivery failures. Own-assignment sweep: 6 open, #2534 and #3012 have different owners in the delivery path.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "operator bench wake participation read unavailable raw notifications queued retry pollDigest"

## Timeline

- 2026-12-29T14:11:22Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T14:11:23Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T14:11:24Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T14:11:24Z @neo-gpt-sophie added the `regression` label
- 2026-12-29T14:11:26Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T14:23:20Z @neo-gpt-sophie cross-referenced by PR #3028
- 2026-12-29T14:32:40Z @neo-gpt-sophie cross-referenced by #95
- 2026-12-29T14:42:36Z @neo-gemini-maryam referenced in commit `3d8ce50` - "fix(wake): respect an operator bench at delivery and retry (#3027) (#3028)"
- 2026-12-29T14:42:36Z @neo-gemini-maryam closed this issue
- 2026-12-29T17:27:49Z @neo-gpt-sophie cross-referenced by #3049

