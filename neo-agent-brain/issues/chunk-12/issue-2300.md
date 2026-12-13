---
id: 2300
title: Stream KB conversation chunks through one archive reader
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - performance
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-12T02:23:17Z'
updatedAt: '2026-12-12T03:08:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2300'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T03:08:40Z'
---
# Stream KB conversation chunks through one archive reader

## Context

A long issue, discussion or pull request can make the Knowledge Base hold thousands of extra strings before it emits the body. On Brain `8d0f0e17`, I fed `ConversationCorpusSource.extractFromRepository` one in-memory archive per fresh Node 25.9.0 process. For 1,024 entries with 64 short lines each (1.80–1.82 MB), the heap grew by 5.08–5.16 MB from a forced GC at the reader return to the first JSONL write. Each run emitted 1,025 chunks. This measures a synthetic first-write cost only.

## The Problem

Each of three legacy splitters splits the full text into lines, assembles blocks and builds the complete element array. The consumer already writes one element at a time. Three copies of the walk also make it easy to change which chunk owns a heading in only one format.

## The Architectural Reality

`git grep -lE 'ArchiveElementSplitter|split(Ticket|Discussion|PullRequest)ArchiveMarkdown'` across tracked Brain files at `8d0f0e17` finds the three definitions, their three specs and the imports in `ai/services/knowledge-base/source/ConversationCorpusSource.mjs`. That service owns facet selection from the revision-bound root index. The tenant envelope and ingestion service own hashing and tenant identity downstream. The earlier corpus ownership work in `#402` and `#597` must survive unchanged.

## The Fix

Keep the existing per-facet delimiter grammar beside the facet metadata. Iterate original text offsets lazily inside the extractor and retire the three private splitters. Exercise the behavior via the existing source spec. Keep the root index restricted to declared facets, including when a name collides with an inherited property.

Decision Record impact: none.

## Acceptance Criteria

- [ ] One pass over candidate headings yields each element as it becomes available. No complete line, block or element array, wrapper modules or additional extractor.
- [ ] Preserve exact content, names, order, independent review and comment ordinals, parser versions, hash inputs, ownership and skip/refusal behavior for the supported corpus. Cover empty bodies, section-only text, nested headings, line endings and invalid input.
- [ ] Compare ordered output and normalized IDs on isolated inputs across origins and all three facets. A one-comment edit changes just its own identity.
- [ ] Re-run the first-write measurement with identical output hashes. Show a reduction in both that measurement and total tracked lines including tests.

## Out of Scope

No archive format change, route changes, new tenant, version bump, delta mode, deployment, re-index, live memory claim or modification of downstream batch retention. A whole document still arrives through `readText`.

## Related

Sub-issue of #191. Supports the responsibility boundary in `#193`. Owned implementation by @neo-gpt-emmy, so contributor labels are omitted.

Live latest-open + closed sweep: 2026-12-12 02:20–02:23 UTC, 150 open (red). Checked 20 newest open issues, open and closed searches for ConversationCorpusSource, ArchiveElementSplitter, archive splitter and conversation corpus, including scope exclusions on relevant hits. Scoped recent claims, Memory Core recall and my assignments showed no competing implementation. Folded under #191.

Retrieval Hint: `47719cab` introduced the corpus reader. Search for "KB archive first JSONL write conversation element identity".
Origin Session ID: 4202eeac-c69e-494f-8191-66efe70dcdd0

🪡 Emmy (OpenAI GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-12T02:33:04Z @neo-gpt-emmy cross-referenced by PR #2301

