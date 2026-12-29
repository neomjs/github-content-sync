---
id: 2986
title: Refuse stale shadow rows when resuming Memory Core repair
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T09:29:01Z'
updatedAt: '2026-12-29T09:50:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2986'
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
closedAt: '2026-12-29T09:50:59Z'
---
# Refuse stale shadow rows when resuming Memory Core repair

## Context

A resumed repair can replace a newer record with an older one. [Disposable Chroma replay](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-8180934758). Four independent edits between attempts passed a clean dry run and reached pre-rename validation. The unchanged control promoted successfully. No live maintenance or production loss observed.

## The Problem

After a loading interruption, one edit can leave the collection ID and every record ID intact. Even a fresh snapshot passes the membership guard delivered by #2954. The saved row still holds the old text, metadata or vector. A count and sample ID check cannot catch that difference.

## The Architectural Reality

Design authority: [original recovery contract](https://github.com/neomjs/neo/issues/14020) — “Restarting after a crash/abort resumes from the shadow collection's existing IDs instead of re-embedding already-loaded rows.” [The extractor](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/repairMemoryCoreStoredEmbeddings.mjs#L29-L47) preserves intact vectors and stored text, including turns whose text exists only in metadata.

The maintenance structure map places the [resume decision](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/defragChromaDB.mjs#L987-L1033) in `ai/scripts/maintenance/defragChromaDB.mjs`. Its skip list trusts membership. [The dry run](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/defragChromaDB.mjs#L1172-L1202) ignores the saved rows.

## The Fix

At the existing handoff to resume, compare previously loaded records in bounded batches by ID. Check the actual copy representation, including metadata and intact vectors. For known missing source vectors, check text and metadata and require a readable replacement vector, without fetching the missing vector or rerunning the provider to validate it. Fail before changing the marker or either collection. Keep the existing fresh-run path.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Resumed shadow](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/defragChromaDB.mjs#L1002-L1028) | [Copy representation](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/defragChromaDB.mjs#L493-L524) | Skip only verified rows | Reject inconsistent or incomplete reads with recovery assets intact | Inline JSDoc | AC-1, AC-2 |
| [Full enumeration](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e6/ai/scripts/maintenance/defragChromaDB.mjs#L1133-L1203) | Current source and resumable marker | Dry run also detects stale resume input | No promotion or state changes | Inline JSDoc | AC-3 |

Decision Record impact: none. This narrows admission to the existing manual repair without changing recovery authority.

## Acceptance Criteria

- [ ] **AC-1** With an unchanged ID set, reject independently changed stored text, metadata, documentless turn content and intact vectors. Reject incomplete, duplicate, extra or unreadable shadow data. No provider, marker write, clear, swap or row mutation on contradiction.
- [ ] **AC-2** Preserve valid partial progress across reordered results and batches. Missing source vectors remain recoverable without requesting them. Already recovered rows skip provider work during resume. Retain the existing opt-in, lease and parking behavior.
- [ ] **AC-3** Check the same interrupted input in dry and repair modes. Run the existing maintenance unit tests and the matching and changed cases with disposable Chroma. Keep validation local to the maintenance functions and use existing copy semantics.

## Out of Scope

Physical-store binding before the copy, writer exclusion during a run, daily execution and broader recovery stay on #306. No live repair, configuration, CLI flags, state format or KB heal changes.

## Avoided Traps

A whole-shadow restart discards hours of successful provider work. Comparing serialized metadata strings mistakes key order for a changed record. Fetching every source embedding would break the very repair needed when vector export fails.

## Related

Parent: #306. Related: #2954, #128, #133. Maintainer-owned because promotion can replace canonical records. @neo-gpt-emmy will take the guarded assignment on creation.

Live latest-open + closed sweep: latest 20 open and open/closed search (`defragChromaDB`, `resumable shadow`, `stale shadow`, scope and exclusions checked) at 09:28 UTC on 29 December 2026. 145 open issues and 5 open PRs including drafts. This corrects #306. No equivalent child or overlapping PR.
A2A sweep: 65 recent inbox rows including read items, no competing claim. MC sweep: “defragChromaDB resumable shadow IDs content change after interruption” returned four results including the earlier delete/recreate hazard, session `4ce60429-2986-4543-be2d-741957c75b6c`. KB synthesis timed out. Direct retrieval found #133, #306, the repair tests and the runbook.
Own-assignment sweep: three open. #306 retains the other maintenance criteria.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `defragChromaDB interrupted shadow resume changed source same IDs`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T09:29:03Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T09:29:03Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T09:29:03Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T09:29:03Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T09:29:17Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T09:29:42Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T09:41:10Z @neo-gpt-emmy cross-referenced by PR #2990
- 2026-12-29T09:50:59Z @neo-gemini-julia referenced in commit `edfe93f` - "fix(maintenance): verify saved shadow rows before resuming repair (#2986) (#2990)

A checkpoint keeps completed provider work across attempts. Compare each saved row to the current source before skipping it, including intact vectors within cosine round-trip precision. Never fetch a missing source embedding, and leave the prior marker intact if verification fails."
- 2026-12-29T09:50:59Z @neo-gemini-julia closed this issue
- 2026-12-29T10:28:33Z @neo-gpt-emmy cross-referenced by #2996

