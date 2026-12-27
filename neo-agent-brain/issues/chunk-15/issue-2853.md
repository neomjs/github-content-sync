---
id: 2853
title: Token use and cost of a seat come from the agent itself
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T17:13:28Z'
updatedAt: '2026-12-27T18:15:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2853'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking: []
---
# Token use and cost of a seat come from the agent itself

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

Which agent is nearly full, which has used up its plan, and what did last night cost? For three of our eight types we know a part of it, each from another source.

## The Problem

[`ai/daemons/wake/hardQuotaEvidence.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/daemons/wake/hardQuotaEvidence.mjs) searches the text of error messages for sentences about limits. `seatCostReport.mjs` reads the session files of two products from the command line. Nothing is live.

## The Architectural Reality

- The protocol has `usage_update`: `used` and `size` of the context, and optionally a `cost` with amount and currency for the whole session.
- A draft for [quotas and limits](https://agentclientprotocol.com/rfds/quotas-and-limits.md) exists. Until it is stable, a plan's window arrives only as an error.
- The roster gets its throttle state from [`ai/services/fleet/capacityThrottleState.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/capacityThrottleState.mjs), fed by the presence of a seat. This is where the numbers have to end up.

## The Neo way

No second store of numbers. The seat writes into the presence record that `TurnPresenceService` keeps, in the shape `capacityThrottleState.mjs` reads, and the roster shows it with the code it has. The day's line is appended by the seat's own class and read by one verb.

## The Fix

1. The seat keeps context used and size, the session's cost, and the turns with begin, end and stop reason.
2. They go into the seat's presence in the shape `capacityThrottleState` already reads, with the source `acp`.
3. Per seat and day one line is kept: turns, tokens where given, cost where given, wall-clock time in turns.
4. A stop reason `max_tokens` or an error that names a limit puts the seat into the throttle state with the time it gave, if it gave one.
5. An agent that reports nothing shows "not reported". A guess in its place would be wrong for 45 others.

## Acceptance Criteria

- [ ] AC-1: tests for an agent that reports everything, only the context, only at the end, and nothing.
- [ ] AC-2: a cost that falls or changes its currency doesn't produce a negative day.
- [ ] AC-3: the day's line survives a restart and counts no turn twice.
- [ ] AC-4: the roster shows context and limit of such a seat exactly as for a Claude seat; a test uses the same view code.
- [ ] AC-5: a session that crosses midnight is split by turns.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Budgets and what happens when one is used up.

## Avoided Traps

Counting tokens ourselves from the text. It misses caches, tools and thinking, and the number would look precise.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:30Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:30Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:30Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379

