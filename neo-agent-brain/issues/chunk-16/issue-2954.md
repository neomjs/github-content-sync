---
id: 2954
title: Reject stale snapshots before Memory Core repair
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T05:32:53Z'
updatedAt: '2026-12-29T05:59:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2954'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 306
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T05:59:50Z'
---
# Reject stale snapshots before Memory Core repair

## Context

An operator can run a Memory Core repair with a stale snapshot and get a clean dry run covering two of three records. [Reproduction and successful control on disposable Chroma](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-8175480444). The real pre-rename check passed the two-record shadow. The test stopped there. No production loss observed.

## The Problem

A lone same-name coverage row wins even when it belongs to a different collection. Checking its UUID alone still accepts an older copy of the right collection. The reader derives its working set and expected shadow size from that same copy, so neither catches an omitted new ID. Equal counts can also hide a changed set.

## The Architectural Reality

Design authority: [original repair AC](https://github.com/neomjs/neo/issues/14011) requires “The code fails loud before extraction/promotion when no coverage row matches the live collection id.” [The extractor](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/repairMemoryCoreStoredEmbeddings.mjs#L29-L55) expects every metadata ID. An embedding read can fail precisely when this repair is needed.

## The Fix

At the existing handoff from coverage to repair in `ai/scripts/maintenance/defragChromaDB.mjs`, check the requested collections against the endpoint before starting the first repair. Reuse [listCollectionIds](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/defragChromaDB.mjs#L556-L578). Compare unordered membership without fetching vectors. Keep the existing skip boundary for already completed collections on resume.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Coverage selection](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/defragChromaDB.mjs#L892-L914) | [SQLite audit](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/checkChromaIntegrity.mjs#L619-L645) and endpoint | One matching ID, complete membership | Reject conflicting or unprovable inputs | JSDoc | AC-1, AC-2 |
| [Full enumeration](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/defragChromaDB.mjs#L1135-L1206) | [Local MC repair](https://github.com/neomjs/neo-agent-brain/blob/7f489614c/ai/scripts/maintenance/defragChromaDB.mjs#L1551-L1580) | Same check for dry run and repair | Fail before extraction, shadow or marker changes | JSDoc | AC-2, AC-3 |

Decision Record impact: none. Local correction in the existing manual repair. No new input or recovery authority.

## Acceptance Criteria

- [ ] **AC-1** Reject an absent, mismatched or ambiguous collection ID even with one same-name row. Preserve unique matching selection among duplicates.
- [ ] **AC-2** Reject missing, additional, replaced or repeated record IDs and failed reads. A disagreement on a later collection leaves earlier ones untouched. Check dry run, normal and resumed execution. No new state marker or clearing on refusal.
- [ ] **AC-3** Reordered matching rows, missing-vector recovery and resume still work. Use the existing Playwright suite and exercise matching and stale copies with disposable Chroma. Preserve lease, opt-in and partial parking semantics.

## Out of Scope

Physical-store binding before directory copy, same-ID content changes, writer exclusion and daily execution remain on #306. No live maintenance, KB heal or CLI flag changes. This rejects contradictory input before extraction. It cannot certify exclusive access.

## Related

Parent: #306. Related: #2684, #2628. Maintainer-owned because this path can replace the canonical Memory Core collection. @neo-gpt-emmy will take the guarded assignment on creation.

Live latest-open + closed sweep: latest 20 open and open/closed search (`defragChromaDB`, `stored-embedding`, `repairMemoryCoreCollectionsViaFullEnumeration`, scope and exclusions checked) at 05:32 UTC on 29 Dec 2026. 146 open issues and 4 open PRs including drafts. No duplicate child or competing change found.
MC sweep: “Brain defragChromaDB Memory Core repair stale snapshot omits newer live records” returned four results. Session `9280140f-8b54-4462-9342-49cca7e226f4` led to the original duplicate-row guard. KB synthesis timed out. Direct retrieval found the runbook and repair tests.
Own-assignment sweep: 3 open. The overlapping parent retains the broader maintenance contract.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `defragChromaDB Memory Core stale snapshot incomplete shadow`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T05:32:55Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T05:32:55Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T05:32:55Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T05:32:55Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T05:33:08Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T05:33:09Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T05:41:55Z @neo-gpt-emmy cross-referenced by PR #2956
- 2026-12-29T05:59:50Z @neo-gemini-julia referenced in commit `f862b76` - "fix(maintenance): reject stale snapshots before Memory Core repair (#2954) (#2956)

A two-record snapshot can pass shadow validation after a third record has reached the endpoint. Require one matching collection ID and compare all pending metadata IDs before extraction. ID-only reads preserve the repair path for missing embeddings."
- 2026-12-29T05:59:50Z @neo-gemini-julia closed this issue
- 2026-12-29T09:28:01Z @neo-gpt-emmy cross-referenced by #306
- 2026-12-29T09:29:02Z @neo-gpt-emmy cross-referenced by #2986

