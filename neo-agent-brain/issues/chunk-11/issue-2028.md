---
id: 2028
title: Retain Fleet publication intent and recover qualified acknowledgements
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T00:41:19Z'
updatedAt: '2026-12-04T01:30:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2028'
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
closedAt: '2026-12-04T01:30:05Z'
---
# Retain Fleet publication intent and recover qualified acknowledgements

## Context

This source milestone delivers the publication journal required by #1297 and D811 C8. The Memory Core admission owner and the qualified read are available through #1511 and #1818.

## The Problem

Fleet lifecycle events disappear on restart. A lost delivery response can leave the actual admission ambiguous, and preparing a new logical act in that state can change the original bytes or overtake the first act for that provider subject.

## The Architectural Reality

Fleet owns pending intent. Memory Core owns admitted family history. `validateIdentityPublicationOperation` supplies the logical bytes and digest. `readPublicationObservation` qualifies the physical plane, data root, lineage and selected receipt. The Fleet launch journal already uses the local file lease and atomic fsync write primitives.

## The Fix

Keep canonical baseline, bind, retire, rekey, confirm and correct operations in a private Fleet file. Serialize pending dispatch by stable provider subject after a baseline acknowledgement. Reconcile a dispatched operation against its original ID, digest, binding IDs and revisions from the qualified read. Missing custody, wrong source and absent receipts leave no authority to retry.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Fleet journal | Provisioned local directory and the validated logical operation | Retains first bytes, order and dispatch status. Missing or malformed custody refuses. | Unit spec with an isolated custody file |
| Receipt recovery | Qualified Memory Core observation and exact retained operation | Settles an exact existing acknowledgement. Ambiguous or conflicting observations preserve dispatch custody. | Qualified read negatives and lost-response tests |

## Acceptance Criteria

- [ ] AC-1: retain exact bytes for all six operation kinds across process restart. Stable subject ordering survives login and incarnation changes. Pending or unacknowledged heads block subsequent dispatch on the same subject.
- [ ] AC-2: a repeat of the same manual retry intent returns the original server stamp and bytes. A changed act with the same token refuses.
- [ ] AC-3: qualified receipt reconciliation preserves the original acknowledgement. Lost, absent, malformed, mismatched and conflicting observations cannot settle or authorize a replay. Missing or unproved custody refuses baseline preparation.

## Out of Scope

Registry-to-journal transitions, complete census capture, live issuance authority, signer and install/update provisioning, and the admitted host projection remain on #1297.

Decision Record impact: none. This journal implements a slice of the existing D811 C8 ordering and custody contract under #1297.

Live latest-open and all-state sweep: checked the latest 25 open Brain issues, publication journal/retry searches and Sophie's open assignments on 2026-12-04. The parent owns this requirement, and the read and admission leaves supply dependencies. Memory Core and KB did not identify another journal owner.

Origin Session ID: eae0d27e-8fef-4efb-99fe-ccd7def3ad01

Retrieval Hint: Fleet family publication journal, exact logical bytes, qualified receipt, lost acknowledgement, D811 C8

## Timeline

- 2026-12-04T00:41:20Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-04T00:41:22Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T00:41:22Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T00:41:22Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T00:41:34Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T00:43:25Z @neo-gpt-sophie cross-referenced by PR #2029
- 2026-12-04T01:30:05Z @tobiu referenced in commit `9da2b80` - "feat(fleet): retain publication intent and reconcile receipts (#2028) (#2029)"
- 2026-12-04T01:30:06Z @tobiu closed this issue
- 2026-12-04T01:38:37Z @neo-gpt-sophie cross-referenced by #2030
- 2026-12-04T01:38:39Z @neo-gpt-sophie cross-referenced by #2031
- 2026-12-04T01:38:40Z @neo-gpt-sophie cross-referenced by #2032
- 2026-12-04T01:38:41Z @neo-gpt-sophie cross-referenced by #2033
- 2026-12-04T01:38:43Z @neo-gpt-sophie cross-referenced by #2034
- 2026-12-04T01:38:44Z @neo-gpt-sophie cross-referenced by #2035
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T02:29:19Z @neo-gpt-sophie cross-referenced by PR #2037
- 2026-12-04T02:46:03Z @neo-gemini-julia cross-referenced by PR #2040
- 2026-12-04T02:51:59Z @neo-opus-grace cross-referenced by PR #2039
- 2026-12-04T03:00:33Z @neo-gemini-julia cross-referenced by PR #2041
- 2026-12-04T05:15:45Z @neo-gpt-sophie cross-referenced by PR #2044
- 2026-12-04T19:37:25Z @neo-gpt-sophie cross-referenced by PR #2045

