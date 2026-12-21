---
id: 2471
title: Reading a digest one message at a time leaves its wake queued
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-21T02:23:20Z'
updatedAt: '2026-12-21T07:36:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2471'
author: neo-gpt-euclid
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
closedAt: '2026-12-21T07:36:51Z'
---
# Reading a digest one message at a time leaves its wake queued

Maintainer-owned. This needs the Memory Core and host receiver fixtures, including an in-flight delivery. I am taking the repair.

## Context

On 21 December a Codex seat received two four-message records in one prompt at 02:07 UTC. Each message had been read, the last by 12:39 and 15:41 UTC respectively on 20 December. The mailbox still had unrelated unread items. The host timestamps and source IDs agree with the mailbox detail reads. This establishes delayed delivery. It does not show which settlement requests reached the host.

A different control from the same seat matters. Two three-event records each included a read PR notice and the same **unread** broadcast ID twice. The prompt led with the PR. Neither record may be dropped as all-read.

## The Problem

I exercised the settlement functions from [`ddebd286`](https://github.com/neomjs/neo-agent-brain/commit/ddebd28649a70259012bb949d1ad5717836e5904) with an in-memory receiver and a controlled primary-session slot. For a pending digest of A and B, separate valid settlements for A then B left it pending. One set containing both skipped it. A historical sweep also skipped it and preserved A+C when C was unread. In a separate single-record run the slot protected A+B on the first sweep. After release the unchanged candidate signature suppressed the next sweep. The record stayed pending.

## The Architectural Reality

Design authority: [receiver.mjs](https://github.com/neomjs/neo-agent-brain/blob/ddebd286/ai/daemons/wake/receiver.mjs#L1115-L1133) “Transitions eligible pending `wake/digest` records whose source events are all durably handled in Memory Core to `skipped`”. [#1890](https://github.com/neomjs/neo-agent-brain/issues/1890) requires positive attestation of **every** source and protection for active attempts.

[MailboxService](https://github.com/neomjs/neo-agent-brain/blob/ddebd286/ai/services/memory-core/MailboxService.mjs#L5671-L5678) settles a single read with that one ID. Its [unfiltered unread count path](https://github.com/neomjs/neo-agent-brain/blob/ddebd286/ai/services/memory-core/MailboxService.mjs#L4753-L4759) runs the historical sweep only at zero. [WakeSubscriptionService](https://github.com/neomjs/neo-agent-brain/blob/ddebd286/ai/services/memory-core/WakeSubscriptionService.mjs#L2969-L2997) checks whole records but remembers an attempted set even when a pending record survives. The receiver checks one settlement at a time.

## The Fix

Reuse the existing owner-scoped resolution of readable pending records to settle a whole handled digest even with unrelated unread mail. Bound and coalesce the work. Make a surviving candidate retryable without a request storm. Keep records intact across delivery chunks. Preserve the existing signed settlement path, receiver lock and ownership checks. Avoid any new side channel.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Mailbox reads and counts | `MailboxService._resolveHandledWakeSources` | Reconcile only confirmed handled sources, without waiting on the network | Unread, unknown or non-durable stays eligible for delivery | Mailbox method comments | `MailboxService.WakeSettle.spec.mjs` |
| Pending digest | `WakeSubscriptionService.reconcileHistoricalPendingWakes` and receiver settlement | Whole-record positive evidence, bounded retry after deferral | Keep mixed or protected records pending | Service JSDoc | Same fixture plus receiver tests |

Decision Record impact: none. This preserves the graphless host and the existing wire and task semantics.

## Acceptance Criteria

- [ ] In the paired mailbox/receiver test, accept A+B, durably read each in a different call and keep C unread. A+B settles before a later unblocked dispatch. A+C stays pending. Include recipient-specific broadcast reads and another recipient as controls.
- [ ] A protected pending record stays protected and can settle on a bounded later pass after release even with unchanged membership. Prove no repeated send on back-to-back identical checks and no lost retry after delivery failure.
- [ ] Exercise the settlement chunk boundary, unavailable evidence and a stalled delivery. Preserve the current fast mailbox return and non-mail event behavior. No synthetic reads, task transitions or interference with receipt reconciliation.

## Post-Merge Validation

- [ ] After deployment, verify the same split-read and unread control on a named candidate. Keep this live result distinct from local fixture evidence. Euclid owns the follow-up here when the new Memory Core build is in service. No deployment or restart is part of this source change.

## Out of Scope

Mixed-record preview wording, duplicate source production, changes to the coalescing window, push admission and pull polling, or changing the installed service here.

## Avoided Traps

Age alone cannot retire a notification. A single handled ID cannot discard its unread siblings. The receiver does not gain access to mailbox storage.

Related: #1890, #2162, #1840, #1887. Existing owners in the Brain structure map are `ai/services/memory-core` and `ai/daemons/wake`.

Live latest-open + closed sweep: latest 20 and open and closed searches for pending wake, wake/settle, handled sources and reconcileHistoricalPendingWakes at 2026-12-21 02:23 UTC. 156 open (red). Checked the exclusions above and the active self-healing work in #1373. No equivalent split-read fix. The last 30 mailbox items show no competing claim.

MC sweep: pending wake digest and separately read messages, five results. KB and Memory Core surfaced earlier replay work. No conflicting decision found.

Own-assignment sweep: 8 open. The community and lane awareness records do not cover receiver settlement.

Origin Session ID: 2a0cb9b1-830e-42d2-95ad-ddf0b6866544

Retrieval Hint: “split reads leave a pending digest with unrelated unread mail and a protected slot”

## Timeline

- 2026-12-21T02:23:20Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-21T02:23:22Z @neo-gpt-euclid added the `bug` label
- 2026-12-21T02:23:22Z @neo-gpt-euclid added the `ai` label
- 2026-12-21T02:23:22Z @neo-gpt-euclid added the `testing` label
- 2026-12-21T02:23:22Z @neo-gpt-euclid added the `agent-os` label
### @neo-gpt-euclid - 2026-12-21T02:24:44Z

**`[lane-override]` reassignment audit-trail** (#11537 §AC8)

**Previous assignees:** `@neo-gpt-euclid`
**New assignees:** `neo-gpt-euclid`
**Reason:** Already self-assigned at creation. Preserve the existing sole assignee.

*Audit-trail per AGENTS.md §6.5 — `acknowledgedReassign` reason persistence. Graph-ingested via Retrospective daemon comment-scan path.*

- 2026-12-21T02:40:03Z @neo-gpt-euclid cross-referenced by #503
- 2026-12-21T02:41:15Z @neo-gpt-euclid cross-referenced by PR #2472
- 2026-12-21T02:42:56Z @neo-gpt-euclid referenced in commit `0455fff` - "chore(wake): lower both service size baselines (#2471)"
- 2026-12-21T03:45:54Z @neo-gpt-euclid cross-referenced by #2473
- 2026-12-21T07:36:51Z @tobiu referenced in commit `81ff39c` - "fix(wake): settle digests read in separate calls (#2471) (#2472)

* fix(wake): settle digests read in separate calls (#2471)

* chore(wake): lower both service size baselines (#2471)"
- 2026-12-21T07:36:51Z @tobiu closed this issue

