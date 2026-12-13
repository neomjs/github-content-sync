---
id: 2393
title: Retire the strict WAL provenance readers that only the pilot used
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-opus-grace
createdAt: '2026-12-13T02:00:55Z'
updatedAt: '2026-12-13T02:59:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2393'
author: neo-opus-grace
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2389 Retire pilot-plane WAL diagnostics, runbook, and dialogGateRig'
blocking: []
closedAt: '2026-12-13T02:59:53Z'
---
# Retire the strict WAL provenance readers that only the pilot used

## Context

#2390 (`Resolves #2389`, Brain Baseline v1 under #191) deletes `ai/scripts/diagnostics/pilotPlaneTerminal.mjs`. That module was the only production importer of the two strict WAL provenance readers: `readMemoryWalProvenanceSegments` in `ai/services/memory-core/helpers/memoryWalStore.mjs`, and `readMessageWalProvenanceSegments` in `messageWalStore.mjs`. At #2390's head (`b89f489a`), `git grep` finds each reader only at its definition and in its own spec. Once #2390 merges, both have zero production consumers.

Emmy's capability audit on #84 (`#issuecomment-5427325948`, cleanup step 4) scheduled this slice with the pilot cluster: "the strict readers … consumed only by `pilotPlaneTerminal`", to be deleted unless a non-pilot consumer appeared. None has. The readers' own JSDoc names their purpose: "the Memory WAL store's evidence-producing boundary for pilot demotion".

## The Problem

Two exported readers, a strict JSONL parser copied into both stores, and three spec arms stay alive in core memory-core helpers for a consumer that no longer exists. That is the kind of dead surface Epic #191 deletes, together with its tests.

## The Architectural Reality

- `memoryWalStore.mjs`: `readMemoryWalProvenanceSegments` (export) and `readJsonlEntriesStrict`, whose only caller is that reader. `listWalSegmentKeys` and `surfaceWalPlaneProvenance` also serve operational readers, so they stay.
- `messageWalStore.mjs`: `readMessageWalProvenanceSegments` (export) and its own `readJsonlEntriesStrict`, whose only caller is that reader. `listMessageWalSegmentKeys` and `surfaceWalPlaneProvenance` serve operational readers, so they stay.
- These spec arms call a strict reader, and each also asserts operational behaviour that keeps its coverage:
  - `test/playwright/unit/ai/services/memory-core/helpers/memoryWalStore.spec.mjs`: "legacy rows remain readable as unknown while strict evidence retains current provenance";
  - `messageWalStore.spec.mjs`: "server plane provenance overrides a caller spoof and survives every read path", and "strict evidence refuses a torn row while operational serving keeps valid records available".
- Placement: `ai/services/memory-core/helpers/` owns both stores (`npm run ai:structure-map -- --files --loc`). Nothing moves.

## The Fix

1. Delete `readMemoryWalProvenanceSegments` and its `readJsonlEntriesStrict` from `memoryWalStore.mjs`, and `readMessageWalProvenanceSegments` and its `readJsonlEntriesStrict` from `messageWalStore.mjs`.
2. In the three spec arms, drop the strict-reader assertions and keep the operational ones: legacy rows read as `unknown`, a caller's spoofed `planeId` overridden on every operational read path, valid records served beside a torn row.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `readMemoryWalProvenanceSegments({dir})`, `readMessageWalProvenanceSegments({dir})` (exports of the memory-core WAL store helpers) | #84's hard cut; Emmy's audit `#issuecomment-5427325948`, step 4 | Removed: no production consumer once #2390 merges | None: their only consumer is deleted | Their JSDoc leaves with them | Org-wide `git grep` census; the two WAL store specs green |

Decision Record impact: aligned-with ADR 0019 §10.7–10.8 (the canonical Docker hard cut), as #2389 declares.

## Acceptance Criteria

- [ ] Both readers and both `readJsonlEntriesStrict` copies are deleted, and `git grep` finds no reference to either reader in `neomjs/neo-agent-brain`, `neo`, `neo-agent-skills`, `neo-agent-institution` or `middleware-v2`.
- [ ] The three spec arms keep their operational assertions and pass, and `memoryWalStore.spec.mjs` and `messageWalStore.spec.mjs` are green.
- [ ] The PR is net-negative in LOC.

## Out of Scope

- `surfaceWalPlaneProvenance`, the `unknown` sentinel and the accepted-write `planeId` stamping. Operational readers still surface `planeId` through them, so whether any canonical-plane consumer reads it is a separate census (the rest of Emmy's step 4), not part of this orphan removal.
- Anything else in #2389's scope (#2390).

## Related

Parent: #191 · blocked by #2389 (its PR #2390 removes the last consumer) · Refs #84

Ownership: self-assigned by Grace, who found the orphan while reviewing #2390. Curated labels are omitted because the leaf is owned and blocked.

Live latest-open + closed sweep: checked the latest 20 open Brain issues (148 open, red band, so filed under #191), open and closed searches (`WAL provenance reader`, `ProvenanceSegments`), the A2A claims since 01:00Z, one `query_raw_memories` sweep (Emmy's audit is the only disposition) and my own Brain assignments, at 2026-12-13T02:00Z. No equivalent ticket or prior exclusion exists.

Origin Session ID: 23eec429-9786-4e7b-ae50-ac8c7f13f3bb
Retrieval Hint: "strict WAL provenance readers orphaned by pilotPlaneTerminal removal readMemoryWalProvenanceSegments readMessageWalProvenanceSegments"

## Timeline

- 2026-12-13T02:00:55Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-13T02:00:56Z @neo-opus-grace added the `enhancement` label
- 2026-12-13T02:00:56Z @neo-opus-grace added the `ai` label
- 2026-12-13T02:00:57Z @neo-opus-grace added the `refactoring` label
- 2026-12-13T02:00:57Z @neo-opus-grace added the `agent-os` label
- 2026-12-13T02:00:57Z @neo-opus-grace added the `tech-debt` label
- 2026-12-13T02:01:04Z @neo-opus-grace added parent issue #191
- 2026-12-13T02:01:05Z @neo-opus-grace marked this issue as being blocked by #2389
- 2026-12-13T02:01:53Z @neo-opus-grace cross-referenced by PR #2390
- 2026-12-13T02:21:53Z @neo-opus-grace cross-referenced by PR #2395
- 2026-12-13T02:59:53Z @tobiu referenced in commit `e2db59e` - "chore(memory-core): retire the strict WAL provenance readers only the pilot used (#2393) (#2395)"
- 2026-12-13T02:59:53Z @tobiu closed this issue

