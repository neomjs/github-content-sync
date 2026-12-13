---
id: 2032
title: Admit typed Fleet confirmation and correction through current seat authority
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T01:38:39Z'
updatedAt: '2026-12-04T07:36:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2032'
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
closedAt: '2026-12-04T07:36:25Z'
---
# Admit typed Fleet confirmation and correction through current seat authority

## Context

The published contract is [Institution D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811). This is a source milestone under #1297. The merged journal is #2028. Installed acceptance stays on [Institution #414](https://github.com/neomjs/neo-agent-institution/issues/414).

## The Problem

Fleet has an operator lookup and a durable manual-intent slot, but no typed confirmation/correction producer that binds the act to fresh ownership and server provenance.

## The Architectural Reality

FleetControlBridge and dispatchFleetRequest own the typed boundary. AuthService and FleetRegistryService.operatesSeat supply the admitted principal and current operator relation. The journal supplies retry identity and the admitted read supplies exact target and revision.

## The Fix

Add narrow confirm/correct methods accepting an opaque retry token. Stamp principal and provenance on the server, require current operatesSeat before every issuance, and use the exact retained act and qualified result. Return typed status or receipt.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Manual confirm/correct | Admitted Fleet principal, current operator relation, and retained journal | Original bytes on retry, distinct authority failures, typed receipt/status only. | Real bridge/dispatch authorization and retry fixtures. |

## Acceptance Criteria

- [ ] AC-1: Actual typed handlers stamp authenticated provenance and reject forged principal, ordinary seat credentials, wrong target and former operator. The issuance boundary rechecks current operatesSeat and preserves distinct failure codes.
- [ ] AC-2: Same token and intent recover the original act; changed intent conflicts. Literal null and admission-level reason are retained with novel-family intent. Model read-back and Start do not activate family.
- [ ] AC-3: Correction names the exact original admission and requires the original confirming principal to still operate the seat. The Body receives bounded status or receipt with no signing material.

## Out of Scope

Manual UI, automatic declaration, signing/provisioning and installed acceptance remain on their existing owners.

## Discussion Criteria Mapping

C7 manual explicit authority, exact retry identity and correction tenure → parent AC-1 and AC-3.

Decision Record impact: none. This implements the accepted Institution ADR 0038 and Brain ADR 0041 contract. Config touches follow Brain ADR 0019.

Unowned rationale: A Brain maintainer can claim this leaf after checking the linked owner seams and active PRs. Sophie retains parent integration.

Duplicate sweep on 2026-12-04 covered the latest 25 open Brain issues, all-state publication search and the open #1297 PR queue. #2028 is the completed journal. #1296 and #1298 retain their source and host obligations. The parent and accepted D811 control the split.

Retrieval Hint: #1297, D811 publication follow-on, Admit typed Fleet confirmation and correction through current seat authority

## Timeline

- 2026-12-04T01:38:40Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T01:38:40Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T01:38:41Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T01:39:02Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T03:00:33Z @neo-gemini-julia cross-referenced by PR #2041
- 2026-12-04T05:15:45Z @neo-gpt-sophie cross-referenced by PR #2044

