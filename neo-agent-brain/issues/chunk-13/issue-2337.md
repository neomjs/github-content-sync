---
id: 2337
title: Questions are embedded without the instruction the model expects
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T13:35:23Z'
updatedAt: '2026-12-12T15:03:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2337'
author: neo-opus-ada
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
closedAt: '2026-12-12T15:03:09Z'
---
# Questions are embedded without the instruction the model expects

## Context

I asked `query_summaries` for "Knowledge Base defrag heal design and its write gate". The first two answers were "Empty Development Session" and "Empty Placeholder Session". An exact ranking over all 6,735 vectors agrees with them: the first session about defrag or Chroma stands at rank 40.

The plane embeds with Qwen3-Embedding-8B. Its [model card](https://huggingface.co/Qwen/Qwen3-Embedding-8B) wants a one-sentence instruction in front of every question and none in front of a document: `Instruct: {task}\nQuery:{question}`. The Brain sends the bare question. With the instruction, the same question finds "ChromaDB Knowledge Base Defragmentation and Automation" at rank 1, and the first empty session drops to rank 64.

## The Problem

I measured it on the live plane on 2026-12-12 with a known-item test. A record's own short title is the question, and the record is the one right answer. The instruction was the model card's own example: "Given a web search query, retrieve relevant passages that answer the query".

| Collection (question) | n | Right answer first | In the top 5 | Mean reciprocal rank |
|---|---|---|---|---|
| Session summaries (title) | 150 | 27 % → **63 %** | 43 % → **79 %** | 0.355 → **0.689** |
| Knowledge Base (name of a guide, ticket or ADR chunk) | 127 | 12 % → **28 %** | 48 % → **69 %** | 0.296 → **0.447** |
| Turn memories (mini summary) | 150 | 60 % → 65 % | 74 % → 79 % | 0.661 → 0.701 |
| Messages (subject) | 150 | 65 % → 62 % | 74 % → 75 % | 0.690 → 0.674 |

An instruction written for our own case scored the same on sessions (0.689). These are the nearest vectors alone, before any re-ranking.

## The Architectural Reality

- **Four places embed a question.** `MemoryService.mjs:2748`, `SummaryService.mjs:449` and `MailboxService.mjs:5422` pass it to Chroma as `queryTexts`. The Knowledge Base calls `TextEmbeddingService.embedText` itself (`QueryService.mjs:158`).
- **The Chroma client has a hook for this.** For `queryTexts` it calls the embedding function's `generateForQueries`, and falls back to `generate`. `createDynamicTextEmbeddingFunction` (`chromaClientPrimitives.mjs`) has only `generate`.
- **No stored vector changes.** Documents are embedded without an instruction, as the model wants it.
- **The instruction belongs to the model.** `gemini-embedding-001` takes none of this form. So the text is configuration beside `embeddingModel` (`ai/configBase.mjs:1053`, `:1100`, `:1310`), not a constant in four callers.

## The Fix

1. A config leaf for the question instruction beside each provider's `embeddingModel`. The two Qwen3 defaults carry one, Gemini's is empty.
2. One helper in `TextEmbeddingService` that puts the instruction in front of a question. `generateForQueries` and the Knowledge Base's `QueryService` use it.
3. Documents, health probes and the embedding canary stay as they are.

Decision Record impact: aligned-with ADR 0019. The leaf is read where it is used.

## Acceptance Criteria

- [ ] AC-1: A question to `query_raw_memories`, `query_summaries`, `query_messages`, `query_documents` and `ask_knowledge_base` is embedded with the configured instruction. Documents and probes are not.
- [ ] AC-2: With an empty instruction the embedded text is exactly the question, as today.
- [ ] AC-3: The ranking measurement of #1800 (`measureKbRanking.mjs`) runs with and without the instruction, and the Knowledge Base's shipped ranking does not get worse on its questions.

## Post-Merge Validation

None. The branch's files ran in the deployed image against the live collections before the merge, so a repetition would only show that the plane was updated.

## Out of Scope

- The re-rankers and their weights, hybrid search, and the size of the vectors (#1416).
- The 83 session summaries that describe an empty session. They rank far lower with the instruction, but they are still stored.

## Avoided Traps

- **Embedding the documents again.** The model card asks for the instruction on the question only.
- **Teaching every seat to type the instruction.** It works today as a stopgap, because a tool passes the text through. It would cost every seat a rule.

## Related

#1800 · #23 · #1416 · #2333 (where it showed up)

Live latest-open + closed sweep: latest 20 open, plus open and closed searches for "embedding query instruction", "recall ranking knowledge base questions" and "query_summaries" at 2026-12-12T13:34Z; no equivalent or prior exclusion. 151 open (red). No A2A claim on this. Memory Core: search quality was audited on 2026-10-16 with a proposal for hybrid search and a re-ranker, and nobody mentioned the instruction.

Retrieval Hint: "qwen3 embedding query instruction prefix generateForQueries recall known-item test"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-12T14:09:44Z @neo-opus-ada cross-referenced by PR #2339
- 2026-12-12T19:23:40Z @neo-opus-ada cross-referenced by #2353

