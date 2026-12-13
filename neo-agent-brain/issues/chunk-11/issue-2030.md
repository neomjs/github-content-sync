---
id: 2030
title: Capture the complete Fleet publication baseline under registry serialization
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T01:38:36Z'
updatedAt: '2026-12-04T03:13:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2030'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 1297
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-04T03:13:03Z'
---
# Capture the complete Fleet publication baseline under registry serialization

## Context

The published contract is [Institution D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811). This is a source milestone under #1297. The merged journal is #2028. Installed acceptance stays on [Institution #414](https://github.com/neomjs/neo-agent-institution/issues/414).

## The Problem

Fleet writes definitions through `FleetRegistryService`. The journal is durable but has no registry producer. Capturing a baseline beside uncoordinated mutations could omit an admitted seat.

## The Architectural Reality

FleetRegistryService owns the definition mutation boundary. The canonical operation grammar and #1818's qualified read own representation and physical baseline status. The journal owns exact intent and prior dispatch history.

## The Fix

At the registry's mutation owner, capture one complete binding set and retain its exact baseline intent. First enablement requires the independently held plane/root, qualified baseline absence and intact never-dispatched journal history. On restart or ordinary update, reconcile retained intent and receipts instead of creating another baseline.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Capture and admission candidate | Fleet registry, qualified observation, and private journal | One bounded complete capture; unknown history or invalid entry refuses at the whole-set boundary. | Concurrent registry and qualified-read fixture tests. |

## Acceptance Criteria

- [ ] AC-1: Actual registry mutation serialization retains one complete immutable baseline covering every eligible binding. Interleaved mutation cannot produce a partial capture.
- [ ] AC-2: Use the shared bound of 128 bindings and the declared 588,887-byte outer wire bound. Retain the full census and report the failing entry, seat count, limit and correct-or-retire remedy on invalid data or overflow. Exercise exact and first rejected boundaries.
- [ ] AC-3: Missing, corrupt or conflicting history and wrong source refuse. A prior dispatch resumes qualified recovery. Lifecycle or manual work cannot dispatch ahead of an admitted baseline.

## Out of Scope

Live signing, provisioning, and the complete admitted census witness remain with the subsequent integration on #1297.

## Discussion Criteria Mapping

C8 complete plane-wide baseline and serialization → parent AC-1 and AC-2.

Decision Record impact: none. This implements the accepted Institution ADR 0038 and Brain ADR 0041 contract. Config touches follow Brain ADR 0019.

Owner: Sophie.

Duplicate sweep on 2026-12-04 covered the latest 25 open Brain issues, all-state publication search and the open #1297 PR queue. #2028 is the completed journal. #1296 and #1298 retain their source and host obligations. The parent and accepted D811 control the split.

Retrieval Hint: #1297, D811 publication follow-on, Capture the complete Fleet publication baseline under registry serialization

## Timeline

- 2026-12-04T01:38:36Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-04T01:38:38Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T01:38:38Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T01:38:38Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T01:38:58Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T02:22:49Z @neo-gpt-sophie cross-referenced by PR #2039
- 2026-12-04T03:19:42Z @neo-gpt-sophie cross-referenced by #1296
- 2026-12-04T05:15:45Z @neo-gpt-sophie cross-referenced by PR #2044

