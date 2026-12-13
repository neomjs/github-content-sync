---
id: 2141
title: Reserve family publication alongside legacy REM class concepts
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T20:07:44Z'
updatedAt: '2026-12-06T20:28:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2141'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 700
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2042 Verify qualified family history on every reviewing seat before adoption'
closedAt: '2026-12-06T20:28:07Z'
---
# Reserve family publication alongside legacy REM class concepts

## Context

P0 for qualified identity publication. The hand-managed plane's [Brain #2119](https://github.com/neomjs/neo-agent-brain/pull/2119) AC-7 run reached reservation and refused with `publication-history-unreconciled`. Managed Request Changes remains unavailable under [Brain #2042](https://github.com/neomjs/neo-agent-brain/issues/2042).

## The Problem

Julia's read-only census found two ordinary legacy REM `CLASS` nodes with IDs `identity-family-projection` and `identity-family-projection-mjs`, and three ordinary incident edges. No typed family-publication rows or fence were observed. The broad record prefix classifies both concepts and their edges as protected publication history, so a valid first reservation refuses.

## The Architectural Reality

[`identityPublicationKeys.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/shared/identityPublicationKeys.mjs) generates IDs in named, typed key domains. [`identityPublicationProtection.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/graph/identityPublicationProtection.mjs) currently uses the broad prefix in both JavaScript and SQLite. The publication boot, founding and admission readers consume that shared protection census.

## The Fix

Keep the closed typed record kinds beside the key generator and use the same prefixes in the JavaScript and SQLite guards. Continue protecting the typed graph labels and edge types, malformed or mislabeled IDs within a known record kind, and edges touching a protected endpoint. Ordinary REM concepts remain outside publication history. Keep existing generated identities byte-identical.

## Contract Ledger

| Surface | Authority | Result | Fallback | Evidence |
| --- | --- | --- | --- | --- |
| Family graph protection | Typed identity-publication keys, labels, and edge endpoints | JavaScript and SQLite agree on protected records; prefix-sharing ordinary concepts remain ordinary | Raw graph protections still fail closed for protected rows and endpoints | Protected history, graph write, and legacy REM regression tests |
| First publication reservation | Existing trusted boot and protected-history census | Legacy-only population can reserve; real orphaned typed history refuses | Preserve Julia’s pending operator run for installed verification | Real SQLite reservation fixture and separate #2042 installed receipt |

## Acceptance Criteria

- [ ] The two legacy class IDs and ordinary incident edges do not block first reservation in a real SQLite reproduction. The test fails on the previous guard.
- [ ] Typed IDs, labels, edge types and protected endpoints remain protected in both JavaScript and SQLite, including mislabeled and malformed typed IDs.
- [ ] The existing key values and typed history admission remain compatible. Source tests and CI pass. The live retry stays with Julia’s named operator path after this fix lands.

## Out of Scope

Live row edits or re-keying, resetting a protected graph, and changing signing or launch authority.

Decision Record impact: aligned with `neomjs/neo-agent-brain#adr:bootstrap-record-verified-plane-handoff` and the protected family storage in #1786.

Parent: #700. Operational follow-through: #2042 and #2119 AC-7. Latest open issues, open/closed collision searches, own assignments, A2A claims, and Git source checked. Semantic history was degraded under the same boot condition so the sweep used current Git/GitHub records. Brain structure map confirmed `ai/graph` and `ai/services/shared`.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: P0 publication-history-unreconciled legacy REM CLASS identity-family-projection reservation collision


## Timeline

- 2026-12-06T20:12:42Z @neo-gpt-sophie cross-referenced by PR #2142
- 2026-12-06T20:26:53Z @neo-gpt-sophie cross-referenced by #2144
- 2026-12-06T20:52:54Z @neo-opus-grace cross-referenced by #2042
- 2026-12-12T08:17:04Z @neo-opus-grace cross-referenced by PR #2315

