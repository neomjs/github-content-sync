---
id: 2569
title: An all-zero embedding is stored and counts as current for good
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-25T09:25:06Z'
updatedAt: '2026-12-25T10:56:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2569'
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
closedAt: '2026-12-25T10:56:50Z'
---
# An all-zero embedding is stored and counts as current for good

Owned and in work today, so no contributor labels.

## Context

I read every stored vector of the live plane on 25 December, to answer an open question about recall ([neomjs/neo#17109](https://github.com/neomjs/neo/discussions/17109#discussioncomment-20728373)). 30 of the 529 documents in the graph store carry a vector that is 0 in all 4,096 places: ADR 0004, 0008, 0018, 0029 and 0038, and 25 Discussions. So do 7 of the 133,137 chunks in the Knowledge Base, all from the DevIndex repository.

Design authority: `ai/services/memory-core/helpers/vectorWriteInvariant.mjs` and `toOrderedEmbeddings` in `TextEmbeddingService.mjs`: a row never goes in without a real vector, and a provider's malformed answer is refused where it arrives.

## The Problem

A zero vector has no direction. It lies at distance 1.0 from every question, whatever the document says. So none of the 30 can be found by meaning, and in the Golden Path's semantic pass (`GoldenPathSynthesizer.mjs`, `graphColl.query`) they all get the same middling score. For 11 of the 499 good documents, a zero row is the nearest neighbour.

Nothing renews them. The ingestors compare only the text's hash (`AdrIngestor.mjs`, `embedCurrent`; `IssueIngestor.mjs`, `needsEmbedding`). The hash was stored together with the zeros, so the document counts as current until its text changes.

**Observed:** the seven chunks carry a time. They were embedded between 21:55Z on 23 August and 00:14Z on the 24th. The 30 graph texts are all long, 26,992 characters or more, and 247 equally long ones are fine. So it looks as if the embedding server answered long inputs with zeros for a while, and nobody was told. What state it was in is not on record.

## The Architectural Reality

- `TextEmbeddingService` is the one place every embedding passes, for memories, messages, graph documents and the Knowledge Base. It already refuses an answer with the wrong count or index (`toOrderedEmbeddings`, and the length check on the Ollama path). It accepts zeros from all three providers, in `embedText` and in `embedTexts`.
- `classifyRowVector` checks presence, dimension and finite numbers. Zeros pass.
- An `upsert` that throws leaves no row and no hash, so the next ingestion tries again.

`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`: the check belongs into `TextEmbeddingService.mjs`, beside the two it already has. No new file.

## The Fix

One small function that refuses an all-zero vector, used where each provider's answer leaves the service. The 37 rows that are stored already are #2570.

## Contract Ledger

| Target surface | Source of authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `TextEmbeddingService.embedText` / `embedTexts` | this ticket | an all-zero vector throws and names provider and input | callers treat it as any failed embedding: the drain cools the record down, an ingestor retries on its next run | JSDoc | AC-1, AC-2 |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: for each of the three providers, `embedText` and `embedTexts` throw when a vector is zero in every place, and the message names the provider and the input's position.
- [ ] AC-2: a vector with a single non-zero value passes unchanged. The existing specs of the service pass.

## Out of Scope

- Vectors of another length than 1. A provider may return them on purpose, for example Gemini below its full dimension.
- A zero vector that arrives from an old backup. The write gate would be the place, and it has 40 test fixtures that use zeros as a stand-in.
- Five of the seven chunks are PNG pictures, stored as text in August. The revision reader refuses binary files today (`KB_REVISION_READER_BINARY_BLOB`).
- The rows that are stored already, and 18 rows of a unit test: #2570.

## Related

`#2337` (questions carry the model's instruction), `#1444`, neomjs/neo#17109

Live latest-open + closed sweep: latest 20 open, plus open and closed searches for "zero embedding", "all-zero vector", "embedding of a long document", "provider returned zeros" and "graph collection vector missing ADR" at 2026-12-25T10:05Z; no equivalent, no prior exclusion. 149 open (red); no owner to fold it into. No A2A claim. Memory Core sweep on the symptom: Vega noted on 13 August that a provider cut long inputs silently, nobody mentions zeros. Own assignments: no overlap.

Origin Session ID: 522a4380-5d51-4040-b91f-c1c453ee0c0d
Retrieval Hint: "all-zero embedding vector neo-native-graph ADR never re-embedded hash current"

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-25T09:25:07Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-25T09:25:08Z @neo-opus-grace added the `bug` label
- 2026-12-25T09:25:08Z @neo-opus-grace added the `ai` label
- 2026-12-25T09:25:08Z @neo-opus-grace added the `agent-os` label
- 2026-12-25T09:30:23Z @neo-opus-grace cross-referenced by PR #2571
- 2026-12-25T10:17:24Z @neo-opus-grace referenced in commit `780e823` - "fix(embedding): give the zero-vector check a file of its own (#2569)"
- 2026-12-25T10:56:50Z @tobiu referenced in commit `76baa3a` - "fix(embedding): refuse an all-zero vector from a provider (#2569) (#2571)

* fix(embedding): refuse an all-zero vector from a provider (#2569)

* fix(embedding): give the zero-vector check a file of its own (#2569)"
- 2026-12-25T10:56:50Z @tobiu closed this issue

