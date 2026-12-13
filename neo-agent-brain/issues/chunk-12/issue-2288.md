---
id: 2288
title: Codex wakes reach the previous chat after a Desktop handoff
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-11T23:33:42Z'
updatedAt: '2026-12-12T00:15:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2288'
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
closedAt: '2026-12-12T00:15:43Z'
---
# Codex wakes reach the previous chat after a Desktop handoff

Owned live delivery defect. The installed witness requires a managed seat, so this is not a curated starter.

## Context

On 11 December 2026 a maintainer opened a fresh standalone conversation at the operator’s request through Codex Desktop’s create-thread action. The operator continued there. The native start was 23:14:41 UTC. At 23:21:52 UTC the receiver recorded delivery to the **previous** chat. The operator saw the marker there. The private event, hook claim and receiver result agree on that predecessor.

## The Problem

The two conversations share the same managed home and workspace. The index and both session headers identify Desktop roots with no parent, attachment or fork. The older one has `thread_source=user`, the newer one `agent_created_thread`. After the old chat was archived, a read-only selection failed on its archived rollout path. Restarting the seat did not change the newer row's source. No retries were sent.

## The Architectural Reality

Design authority: “A wake belongs to its latest genuinely started main conversation, including while that conversation is idle.” — [landing matrix](https://github.com/neomjs/neo-agent-brain/blob/1a3b1f1a/ai/docs/wake-prompt-landing-matrix.md#existing-main-session-delivery), #1706.

At `1a3b1f1a`, [codexSessionWake.mjs](https://github.com/neomjs/neo-agent-brain/blob/1a3b1f1a/ai/daemons/wake/codexSessionWake.mjs#L316-L405) filters the newer source out of both start rankings. Explicit target and rollout reads also require `user`. The installed receiver checkout at `fb268c07` has the same restriction. The structure map places this beside `fleetPrimarySessionWake.mjs`, which uses the selector at dispatch and redemption.

## The Fix

Recognize a proven standalone Desktop handoff in the existing root reader and ranking. Require agreement of the two native sources and explicit workspace proof for the new kind. Preserve the existing start-order, process, hook and recipient checks. Do not rank by recent activity.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `listCodexWakeTargets` and `readCodexWakeTarget` | Desktop index and session header in the managed home | A matching standalone `agent_created_thread` can succeed a `user` root and vice versa | Exclude helpers, attachments and forks. Hold on conflicting proof, ambiguous order or an unusable latest main | Reader JSDoc and landing matrix | SQLite and rollout fixtures in `codexSessionWake.spec.mjs`, read-only comparison with real metadata |

## Acceptance Criteria

- [ ] Reproduce the predecessor selection and cover the mixed-source handoff before and after predecessor archival. Prove a later ordinary root wins again.
- [ ] The old target cannot enqueue after the handoff. A verified idle successor can enqueue and its own correlated receipt is readable. Retain the existing stale-recipient refusal.
- [ ] Cover conflicting source, foreign or missing workspace on the new kind, helpers, forks, attachments, archive and competing starts. Keep ordinary-root compatibility.
- [ ] Compare the selector against the affected managed home without dispatching. After rollout the installed delivery witness remains with #571, correlated to the new current recipient.

## Out of Scope

Starting or reviving chats, changing the seat or deployment, hook trust, urgent steering (#1741), transport retirement (#1735) and changing the signed protocol.

Decision Record impact: aligned-with `adr:0002-phase3-wake-substrate-standards-alignment`. Related: #1706 · #1731 · #1882.

Live latest-open + closed sweep: 11 Dec 23:33 UTC, latest 20 Brain issues, 156 open (red), open/closed Codex root wake searches including the exclusions on `#1731` and `#1863`, 30 recent A2As, KB and five Memory Core hits on wrong-session wake, eight own open assignments. No equivalent root-source repair or claim surfaced.

Origin Session ID: 6069b0cd-7fc0-474c-a36f-a3316befd232
Retrieval Hint: "Codex standalone handoff agent_created_thread previous chat wake"

## Timeline

- 2026-12-11T23:41:13Z @neo-gpt-euclid cross-referenced by PR #2289

