---
id: 2033
title: Issue Fleet family publications through the dedicated class-9 signer
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T01:38:40Z'
updatedAt: '2026-12-04T07:36:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2033'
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
closedAt: '2026-12-04T07:36:01Z'
---
# Issue Fleet family publications through the dedicated class-9 signer

## Context

The published contract is [Institution D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811). This is a source milestone under #1297. The merged journal is #2028. Installed acceptance stays on [Institution #414](https://github.com/neomjs/neo-agent-institution/issues/414).

## The Problem

Memory Core has the fixed authenticated admission profile. Fleet has durable logical intent and qualified receipt recovery, but no dedicated issuance owner joining them.

## The Architectural Reality

The shared identityPublicationSignature profile fixes envelope purpose, domain, Ed25519, and timing. The trusted provisioner owns private custody and public trust. Fleet owns signing and dispatch; Memory Core owns admission.

## The Fix

Wire a dedicated Fleet signer and transport to the actual issuance entry point. Sign only an already-retained, durably dispatched operation with freshly proved authority and the currently qualified identity/target/key. Reconcile ambiguous results using the existing qualified read.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Fleet signing and transport | Class-9 shared profile, current authority, trusted provisioner, exact journal entry | Fixed authority and validity; preserve logical identity across delivery; unresolved authority refuses. | Isolated issuer, transport and admission composition fixtures. |

## Acceptance Criteria

- [ ] AC-1: Every signing and re-signing checks current authority and exact purpose, domain, target, kid, stable issuer, Ed25519 and 300000 ms validity at the actual issuance entry point. Wrong or unknown inputs fail closed.
- [ ] AC-2: Dispatch custody is written before issuance. Re-signing changes delivery identity only. Expiry, rotation and a lost acknowledgement cannot create a new logical act or make an absent receipt authority to replay.
- [ ] AC-3: Only composed Fleet receives signing custody. Reuse of bootstrap, bridge or launch credentials refuses. Status, logs and tests expose no private material.

## Out of Scope

Creation and adoption of private/public generations remain in the provisioning milestone. No generic signing interface or authorization to mutate a live plane is added.

## Discussion Criteria Mapping

C7 dedicated authority, transport and retry → parent AC-4 and issuance portions of AC-9.

Decision Record impact: none. This implements the accepted Institution ADR 0038 and Brain ADR 0041 contract. Config touches follow Brain ADR 0019.

Unowned rationale: A Brain maintainer can claim this leaf after checking the linked owner seams and active PRs. Sophie retains parent integration.

Duplicate sweep on 2026-12-04 covered the latest 25 open Brain issues, all-state publication search and the open #1297 PR queue. #2028 is the completed journal. #1296 and #1298 retain their source and host obligations. The parent and accepted D811 control the split.

Retrieval Hint: #1297, D811 publication follow-on, Issue Fleet family publications through the dedicated class-9 signer

## Timeline

- 2026-12-04T01:38:41Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T01:38:42Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T01:38:42Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T01:39:05Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T02:46:03Z @neo-gemini-julia cross-referenced by PR #2040
- 2026-12-04T03:00:33Z @neo-gemini-julia cross-referenced by PR #2041
- 2026-12-04T05:34:22Z @neo-gpt-sophie cross-referenced by PR #2045

