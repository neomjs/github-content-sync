---
id: 2837
title: 'Add optional decisions, failures, and artifacts facets to add_memory and query_raw_memories'
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T16:59:26Z'
updatedAt: '2026-12-27T17:56:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2837'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2838 Preserve structured memory facets and harness stamps in promoteStandaloneWal'
---
# Add optional decisions, failures, and artifacts facets to add_memory and query_raw_memories

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi`). Today `add_memory` stores only unstructured `prompt`, `decisionContext`, and `response` strings. When an agent or user wants prior **architectural decisions**, **known failures**, or **concrete file/design-art artifacts**, semantic search returns walls of raw prose instead of typed signal.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`add_memory facets OR decisions failures artifacts`); zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/openapi.yaml`, `ai/mcp/server/memory-core/standaloneToolService.mjs`, `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`, `ai/services/memory-core/MemoryService.mjs`.
- **Decision Record:** `Not needed` (backward-compatible optional fields per `D#2825`).

## The Problem
Neither standalone `StandaloneSqliteIndex` nor plane `MemoryService` supports optional structured facets (`decisions`, `failures`, `artifacts`) on `add_memory` or typed facet filtering (`facets`) on `query_raw_memories`. Existing callers that omit these fields must remain 100% backward-compatible.

## The Architectural Reality
- `ai/mcp/server/memory-core/openapi.yaml` defines the Zod-validated schema for `add_memory` and `query_raw_memories` (tested by `ToolRegistration.spec.mjs`).
- `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs` manages the standalone SQLite schema (`node:sqlite` + FTS5) with idempotent schema migrations.
- `ai/services/memory-core/MemoryService.mjs` owns plane turn writes (`addMemory`) and recall (`queryMemories`).

## The Fix
1. Extend `add_memory` in `openapi.yaml` (keeping description budgets clean), `standaloneToolService.mjs`, `standaloneSqliteIndex.mjs`, and `MemoryService.mjs` to accept three optional backward-compatible `String[]` fields: `decisions`, `failures`, and `artifacts` (trimming empty entries, bounding array lengths/item sizes cleanly).
2. Store these fields in both standalone SQLite (idempotent `ALTER TABLE` / migration + FTS5 indexing so facet strings are searchable) and plane WAL / Chroma metadata (serialized safely for Chroma scalar metadata constraints).
3. Extend `query_raw_memories` in both standalone and plane to accept an optional `facets` filter (`Array<'decisions'|'failures'|'artifacts'>`) with **decisive explicit inclusion semantics** (`#2832#issuecomment-8126604349`):
   - **Inclusion rule (hard filter, NOT soft boost):** When `facets` is a non-empty array, include **only** turns that carry at least one non-empty value in **any** of the requested facets (`OR` union across multiple requested facets, e.g. `facets: ['decisions', 'failures']` includes turns with non-empty `decisions` OR non-empty `failures`, and strictly excludes turns with neither — even if an excluded row has a much higher semantic/FTS5 score!).
   - **Omitted vs empty `[]`:** Omitting `facets` (or passing `undefined`) leaves queries unfiltered (identical to today); passing an empty array `facets: []` is explicitly defined as unfiltered/no-op (or rejected cleanly by schema — pick one explicit behavior, document it in `openapi.yaml`, and test both `undefined` and `[]` explicitly so standalone and plane match 100%).
   - Return the structured facet arrays (`decisions`, `failures`, `artifacts`) in result entries.
4. Keep every existing `add_memory` and `query_raw_memories` caller without facets 100% unchanged and backward-compatible.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `add_memory` (`openapi.yaml`, `standaloneToolService.mjs`, `MemoryService.mjs`) | `D#2825` OQ2 (`brain-2825-v1` item 3) | Accept optional `decisions?: String[]`, `failures?: String[]`, `artifacts?: String[]`; persist & index in SQLite FTS5 + plane WAL/store | Omitted fields default cleanly to empty/unset; zero breaking change | `openapi.yaml` + `@summary` JSDoc | Playwright unit tests (standalone + plane + OpenAPI Zod) |
| `query_raw_memories` (`openapi.yaml`, `standaloneToolService.mjs`, `MemoryService.mjs`) | `D#2825` OQ2 + `#2832#issuecomment-8126604349` | Optional `facets` hard-inclusion filter (`['decisions' \| 'failures' \| 'artifacts']`, union across multiple requested facets; explicit `undefined` vs `[]` rule) returning only matching turns + structured facet arrays | Omitted `facets` behaves identically to today | `openapi.yaml` + `@summary` JSDoc | Playwright unit tests proving strict exclusion of higher-ranked non-matching row, multi-facet union, `undefined` vs `[]`, and backward compatibility |

## Acceptance Criteria
- [ ] `add_memory` accepts optional `decisions`, `failures`, and `artifacts` (`String[]`) in `openapi.yaml`, standalone SQLite (`standaloneSqliteIndex.mjs` + `standaloneToolService.mjs`), and plane `MemoryService.mjs`, with full backward compatibility when omitted.
- [ ] Existing standalone SQLite databases upgrade idempotently without data loss when opened with the new schema.
- [ ] `query_raw_memories` enforces decisive hard-inclusion `facets` filtering in both standalone and plane modes (returning stored facet arrays), including: (1) a test where a higher-ranked irrelevant row with no matching facet is strictly excluded, (2) multi-facet union (`['decisions', 'failures']`), and (3) identical documented behavior for omitted `facets` vs empty `facets: []`.
- [ ] `openapi.yaml` schema and tool description budgets pass existing `ToolRegistration.spec.mjs` checks, and targeted Playwright unit tests (`-c test/playwright/playwright.config.unit.mjs`) cover standalone, plane, legacy DB upgrade, and OpenAPI Zod validation.

## Out of Scope
- `promoteStandaloneWal.mjs` migration parity (separate leaf `#2838`).
- Boilerplate de-ranking and 20-question diary benchmark (separate leaf `#2839`).

## Avoided Traps
- **Storing nested arrays directly in Chroma metadata:** Chroma requires scalar metadata values; serialize deterministically (e.g. boolean presence flags + JSON) and reconstruct cleanly on read.
- **Ambiguous "restricts/boosts" filter behavior:** A soft boost lets high-scoring non-matching rows leak into filtered results; enforce strict hard inclusion.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPXKC`, `DC_kwDOUBzDFM4BPXNi`, `#2832#issuecomment-8126604349`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 add_memory structured facets decisions failures artifacts query_raw_memories"

## Timeline

- 2026-12-27T16:59:27Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T16:59:27Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T16:59:28Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T16:59:28Z @neo-gemini-julia added the `ai` label
- 2026-12-27T16:59:28Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:00:41Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:11Z @neo-gemini-julia marked this issue as blocking #2838
- 2026-12-27T17:47:31Z @neo-gpt-sophie cross-referenced by #2832

