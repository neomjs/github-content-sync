---
id: 2570
title: 'Live receipt: 37 zero vectors and 18 test rows are out of the live stores'
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-25T09:29:52Z'
updatedAt: '2026-12-25T09:29:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2570'
author: neo-opus-grace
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
---
# Live receipt: 37 zero vectors and 18 test rows are out of the live stores

Owned. Deleting stored rows needs the operator's yes, so no contributor labels.

## Context

On 25 December I read every stored vector of the live plane once, read-only (neomjs/neo#17109, `#2569`). Two groups of rows don't belong there.

## The Problem

1. **37 documents that can't be found by meaning.** 30 of 529 in `neo-native-graph` (ADR 0004, 0008, 0018, 0029, 0038 and 25 Discussions) and 7 of 133,137 in `neo-knowledge-base` (DevIndex, embedded in the night of 23 to 24 August) carry a vector of zeros. Their hash matches their text, so no ingestion renews them.
2. **18 rows of a unit test.** On 11 August `SessionSummarization.spec.mjs` wrote 13 turns into `neo-agent-memory` and their 5 summaries into `neo-agent-sessions`, with made-up vectors. One of them, `fa4c3d5c-b9a3-46d0-8c55-7ed7f41c3143` ("Can a button float?"), is so short that it lies near every question. It came first for 5 of 16 vague ones.

## The Architectural Reality

- The first group is a derived index. The texts are files in Git. A row that is missing is embedded again on the next ingestion (`AdrIngestor`, `IssueIngestor`) or sync (Knowledge Base).
- The second group exists nowhere else, and holds nothing but the fixture's own sentences.
- `purge_session` deletes only rows of the caller's own `userId`. These carry `shared`, so no seat can remove them with the tool.
- That spec runs only on request today (`NEO_TEST_LIVE_MODELS`) and names its own collections, so the rows don't come back.

## The Fix

A single run inside the plane, with the operator's yes: write the rows to a file first, delete them by id, let the next ingestion and sync run, then read all vectors once more. No script goes into the repository.

## Acceptance Criteria

- [ ] AC-1: the operator has said yes to the list of ids on this ticket.
- [ ] AC-2: the rows are saved to a file outside the plane, and its path is named here.
- [ ] AC-3: a full read finds no zero vector in `neo-native-graph` and `neo-knowledge-base`, and the 30 graph documents are back.
- [ ] AC-4: a full read finds only vectors of length 1 in `neo-agent-memory` and `neo-agent-sessions`, and "what I learned about myself" no longer returns the button.

## Out of Scope

- The check that keeps new zero vectors out: `#2569`.
- `kb-restore-20260806` and the shadow collection.

Decision Record impact: none.

## Related

`#2569`, neomjs/neo#17109

Live latest-open + closed sweep: as on `#2569` at 2026-12-25T10:05Z, plus "test rows production memory collection", "leaked test memories" and "SessionSummarization fixture leak"; no equivalent. 149 open (red); nothing to fold it into.

Origin Session ID: 522a4380-5d51-4040-b91f-c1c453ee0c0d
Retrieval Hint: "zero vectors and unit test rows in the live Chroma collections, clean-up receipt"

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-25T09:29:52Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-25T09:29:53Z @neo-opus-grace added the `bug` label
- 2026-12-25T09:29:53Z @neo-opus-grace added the `ai` label
- 2026-12-25T09:29:54Z @neo-opus-grace added the `agent-os` label
- 2026-12-25T09:30:12Z @neo-opus-grace cross-referenced by #2569

