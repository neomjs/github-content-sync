---
id: 2031
title: Retain Fleet binding lifecycle intent before dispatch
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T01:38:38Z'
updatedAt: '2026-12-04T07:37:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2031'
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
closedAt: '2026-12-04T07:37:21Z'
---
# Retain Fleet binding lifecycle intent before dispatch

## Context

The published contract is [Institution D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811). This is a source milestone under #1297. The merged journal is #2028. Installed acceptance stays on [Institution #414](https://github.com/neomjs/neo-agent-institution/issues/414).

## The Problem

Registry define, rename and removal commit locally. A process event alone cannot carry exact transition intent across restart, and splitting a rename into remove plus bind would expose an intermediate membership set.

## The Architectural Reality

FleetRegistryService owns definitions and rename. Managed removal convergence is supplied at the host boundary in #1298. The journal orders exact operations by provider subject.

## The Fix

Record bind and rekey at the actual registry mutation owner and retire only when the supported completed removal result proves the pending act and exact incarnation. Reuse the baseline serialization boundary and the durable journal.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Registry lifecycle to journal | Fleet registry and #1298's completed managed removal result | Bind/rekey/retire retain exact operation identity and binding; ambiguous cleanup stays pending. | Registry owner and restart/race fixtures. |

## Acceptance Criteria

- [ ] AC-1: Define and recreate preserve stable provider subject and exact distinct incarnations. Retained intent survives the relevant local failure and retry boundaries without duplicate operation identity.
- [ ] AC-2: Rename emits a single same-incarnation rekey operation. It cannot publish a smaller intermediate set and remains ordered against pending manual acts.
- [ ] AC-3: Retire requires the exact pending removal ID/incarnation and the supported completed cleanup result. Wrong, old and unresolved outcomes stay pending. Mere grant revocation carries no retirement authority.

## Out of Scope

Host spawn and cleanup enforcement remain on #1298. Class-9 signing and wire authorization have separate publisher milestones.

## Discussion Criteria Mapping

C8 atomic lifecycle, serialized ordering and managed retirement → parent AC-1, AC-2 and AC-7.

Decision Record impact: none. This implements the accepted Institution ADR 0038 and Brain ADR 0041 contract. Config touches follow Brain ADR 0019.

Unowned rationale: A Brain maintainer can claim this leaf after checking the linked owner seams and active PRs. Sophie retains parent integration.

Duplicate sweep on 2026-12-04 covered the latest 25 open Brain issues, all-state publication search and the open #1297 PR queue. #2028 is the completed journal. #1296 and #1298 retain their source and host obligations. The parent and accepted D811 control the split.

Retrieval Hint: #1297, D811 publication follow-on, Retain Fleet binding lifecycle intent before dispatch

## Timeline

- 2026-12-04T01:38:40Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T01:38:40Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T01:38:40Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T01:39:00Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T04:53:28Z @neo-gemini-julia cross-referenced by PR #2044

