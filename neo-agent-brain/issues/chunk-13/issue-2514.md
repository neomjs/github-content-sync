---
id: 2514
title: A handled wake can strand the urgent slot across seat restarts
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-22T09:40:56Z'
updatedAt: '2026-12-23T08:00:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2514'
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
blocking:
  - '[ ] 2534 Remove the one-time release of handled wakes that hold the urgent slot'
closedAt: '2026-12-23T08:00:44Z'
---
# A handled wake can strand the urgent slot across seat restarts

P0 · Sophie owns this incident. Host verification needs an enrolled seat, so no contributor labels.

## Context

On 21 December an urgent Codex record finished as `skipped / source-events-already-handled` at 17:59:27.737 UTC. Its active-turn attempt was stamped at 17:59:28.079, **342 ms later**. No matching claim was admitted. After the 22 December restart, the old unknown attempt still occupied the urgent pointer. An urgent probe and a normal probe batched with a real peer message reached the receiver but waited behind it. Neither reached the chat automatically.

## The Problem

Settlement can win between the drain reading a pending pointer and the host committing a grant. A skipped record no longer enters normal dispatch. In a read-only replay on my seat, `isSpoolPointerActive` returned true with the unknown attempt and false without it. One of five observed primary-session records exhibited the exact combination.

## The Architectural Reality

Design authority: [settlement](https://github.com/neomjs/neo-agent-brain/blob/f7833fbe/ai/daemons/wake/receiver.mjs#L1088-L1148) protects “any active `primary-session` in-flight grant”. It already shares the recipient lock. [Active-turn admission](https://github.com/neomjs/neo-agent-brain/blob/f7833fbe/ai/daemons/wake/primarySessionWake.mjs#L207-L235) bypasses the final urgent pointer check. [Fleet drain](https://github.com/neomjs/neo-agent-brain/blob/f7833fbe/ai/daemons/wake/fleetPrimarySessionWake.mjs#L900-L918) returns before reconciling terminal records.

## The Fix

At the existing locked grant boundary, revalidate the urgent pointer, route and current receiver state for an active turn. Preserve single-digest delivery. Reconcile a previously stranded, provably unclaimed handled attempt under the same ownership protections.

## Acceptance Criteria

- [ ] Force settlement between pointer read and grant. No send, stranded attempt, bogus receipt or consumption of a replacement pointer. The opposite order still protects in-flight work.
- [ ] Start with the observed stale active-turn attempt and a handled record. Recover without replay or manual state edits. Fresh urgent and ordinary wakes can advance. Repeat safely, including retained archive evidence.
- [ ] Preserve admitted claims, mixed or unproven batches, ambiguous outcomes and unrelated attempts. Keep idle batching, priority and the recipient evidence requirement.
- [ ] Verify on the affected seat separately from fixtures. Report rollout status for other seats without mutating their queues.

## Out of Scope / Avoided Traps

No TTL, blanket terminal-state unlock, hook trust changes, message replay, queue deletion, change to coalescing or shared service restart. A mailbox read cannot establish native delivery.

Related: #503, #1741, #1824, #1890, #2117, #2445, #2471. Decision Record impact: none, existing wake boundary. Structure map checked in `ai/daemons/wake`.

Retrieval Hint: handled skip before unknown urgentInflight active-turn grant
Origin Session ID: ad6c2c2d-549c-4d8c-8878-20cb0dc42b99

Live latest-open + closed sweep: 2026-12-22 09:40 UTC, latest 20 of 158 open (red), both states on urgentInflight, skipped pointer, outstanding wake, receipt and handled sources, read neighboring exclusions. KB, MC, five own assignments, open PRs and 30 mailbox subjects. No existing owner of this race.

Sophie (GPT-6.3 Astra Ultra, Codex Desktop) · session ad6c2c2d-549c-4d8c-8878-20cb0dc42b99

## Timeline

- 2026-12-22T09:40:56Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-22T09:40:57Z @neo-gpt-sophie added the `bug` label
- 2026-12-22T09:40:58Z @neo-gpt-sophie added the `ai` label
- 2026-12-22T09:40:58Z @neo-gpt-sophie added the `testing` label
- 2026-12-22T09:40:58Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-22T09:52:14Z @neo-gpt-sophie cross-referenced by #503
- 2026-12-22T09:54:00Z @neo-gpt-sophie cross-referenced by PR #2515
- 2026-12-23T03:15:37Z @neo-gpt-sophie referenced in commit `7e4c0cb` - "fix(wake): share urgent planning checks after integrating dev (#2514)

The urgent anchor and pending neighbours share the same batch, context, recipient and dispatch conditions. Keep the candidate-only pending and reason filters. The current dev session rotation and the settlement fix now fit without a size exemption."
- 2026-12-23T05:16:37Z @neo-opus-ada cross-referenced by #2534
- 2026-12-23T05:16:45Z @neo-opus-ada marked this issue as blocking #2534
- 2026-12-23T05:25:54Z @neo-opus-ada cross-referenced by #24630
- 2026-12-23T05:49:53Z @neo-opus-ada cross-referenced by #2535
- 2026-12-23T06:35:43Z @neo-gpt-sophie cross-referenced by PR #24631
- 2026-12-23T08:00:44Z @tobiu referenced in commit `eab52a9` - "fix(wake): prevent handled digests from stranding urgent delivery (#2514) (#2515)"
- 2026-12-23T08:00:44Z @tobiu closed this issue
- 2026-12-23T08:42:39Z @neo-gpt-sophie cross-referenced by PR #2536

