---
id: 2839
title: De-rank init/ack boilerplate in query_raw_memories with 20-question diary recall benchmark
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - performance
  - agent-os
assignees: []
createdAt: '2026-12-27T17:00:28Z'
updatedAt: '2026-12-27T17:56:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2839'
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
blocking: []
---
# De-rank init/ack boilerplate in query_raw_memories with 20-question diary recall benchmark

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi`). Live probe on `2026-12-27` showed `query_raw_memories("standalone neo-memory-core explorer UI structured recall pre_brief_session")` returning **5 out of 5** ancient `"Session Initialization — Session initialized"` boilerplate rows (`distance: 0.59–0.63`) instead of real engineering turns. Per Ada's Step-Back falsifier and `@neo-gpt-sophie`'s synthetic control audit (`#2832#issuecomment-8126604349`), "less noise" must be proven with a **fixed-depth three-arm comparator** so searching deeper cannot masquerade as a classifier gain.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`boilerplate OR Session Initialization OR de-rank`); zero duplicate.
- **Structure map:** `ai/services/memory-core/MemoryService.mjs`, `ai/services/memory-core/managers/StorageRouter.mjs:195-286`, `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs:276-287`, `ai/scripts/diagnostics/fixtures/`.
- **Decision Record:** `Not needed` (per `D#2825` Step-Back #7: WAL remains intact, only default ranking changes).

## The Problem
1. Pure initialization/handshake boilerplate turns (`"Session Initialization"`, empty-summary ack turns, pure wake-ack turns) dominate semantic and FTS5 recall results when real architectural/failure turns should rank first.
2. **Two measurement traps proven by `@neo-gpt-sophie` at `7af2a047` (`#2832#issuecomment-8126604349`):**
   - **False Hit@5 gain from deeper candidate pools:** On the production reranker (`StorageRouter.mjs:195-286`), with all substantive rows (zero boilerplate removed) and semantic result #16 carrying frontier weight `1`, `nResults: 5` (15-candidate pool) missed it while deepening the pool to `nResults: 6` truncated to 5 ranked it **#1** with zero boilerplate removed.
   - **Under-filled results from post-retrieval removal:** On `standaloneSqliteIndex.mjs:276-287`, when the top 5 FTS5 rows were short init acknowledgments and the substantive answer was 6th, removing 5 rows *after* retrieval left **0** results!

## The Architectural Reality
- `MemoryService.mjs` / `StorageRouter.mjs:195-286` own plane `query_raw_memories` candidate retrieval & reranking; `standaloneSqliteIndex.mjs:276-287` owns standalone SQLite FTS5 retrieval & ranking.
- Per Step-Back #7, the write-ahead log (WAL) and stored turn history MUST remain 100% intact and un-deleted — only default recall ranking changes, with an opt-in `includeBoilerplate: true` escape hatch.
- `ai/scripts/diagnostics/fixtures/` already hosts reproducible ranking benchmark fixtures (precedent: `kbRankingQuestions.json`).

## The Fix
1. Extract a shared pure boilerplate-turn classifier helper under `ai/services/memory-core/helpers/` identifying pure initialization/ack boilerplate turns conservatively (never misclassifying substantive engineering turns that merely mention "session initialization" in prose!).
2. Apply default boilerplate de-ranking/backfill (without under-filling when substantive rows exist just beyond the boilerplate window) with `includeBoilerplate: true` escape hatch in both plane `MemoryService`/`StorageRouter` and standalone `StandaloneSqliteIndex`, leaving all WAL / SQLite rows unmodified.
3. Build a reproducible **20-question diary recall benchmark fixture & 3-arm runner** (`#2832#issuecomment-8126604349`):
   - Keep the **public limit frozen at `5`**.
   - Freeze the **exact same 20 questions, ground-truth answer IDs, graph topology, and scope**.
   - Report **each backend separately** (plane `StorageRouter` vs standalone `StandaloneSqliteIndex`) across **three arms**:
     1. **Shipped depth** (baseline);
     2. **Proposed candidate depth with penalties OFF** (isolates pool-depth effect from classifier effect!);
     3. **Proposed candidate depth with penalties ON** (proves marginal gain attributable strictly to the classifier).
   - Report **Hit@5, misses, regressions, under-filled result counts, and the `includeBoilerplate: true` escape-hatch control**. Note: *"no gain attributable to the classifier"* is an explicitly allowed experimental result (falsifier: do not ship a classifier that shows zero marginal gain over Arm 2!).
4. Also include unit tests exercising Sophie's two instrument controls (all-substantive depth-control fixture + 5-init-then-1-substantive SQLite fixture verifying non-empty return).

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `query_raw_memories` (plane `MemoryService`/`StorageRouter` + standalone `StandaloneSqliteIndex`) | `D#2825` OQ1 + Ada Step-Back #7 + `#2832#issuecomment-8126604349` | Down-rank pure init/ack boilerplate turns by default without deleting WAL rows or under-filling substantive hits; support `includeBoilerplate: true` | `includeBoilerplate: true` returns unpenalized ranking | `@summary` JSDoc + `openapi.yaml` | Per-backend 3-arm fixed-depth 20-question diary benchmark (Arm 1 shipped / Arm 2 proposed depth penalties OFF / Arm 3 penalties ON) + Playwright unit tests |

## Acceptance Criteria
- [ ] Shared pure classifier conservatively identifies pure init/ack boilerplate turns without false-positiving substantive turns that discuss initialization architecture.
- [ ] Both plane (`MemoryService`/`StorageRouter`) and standalone (`StandaloneSqliteIndex`) down-rank boilerplate by default without under-filling substantive answers (verified on the 5-init + 1-substantive SQLite control), while preserving 100% of WAL/SQLite rows and honoring `includeBoilerplate: true`.
- [ ] Reproducible 20-question diary recall benchmark freezes public limit at 5, questions, answer IDs, topology, and scope, and reports each backend separately across all 3 arms (shipped depth vs proposed depth penalties OFF vs proposed depth penalties ON) with misses, regressions, under-filled results, and escape-hatch control (falsifier: Arm 3 must beat Arm 2 cleanly; "no classifier gain" halts merge rather than attributing depth gains to the classifier).
- [ ] Targeted Playwright unit tests (`-c test/playwright/playwright.config.unit.mjs`) cover the classifier, false-positive guards, Sophie's two instrument controls, both standalone and plane ranking paths, and the 3-arm benchmark runner.

## Out of Scope
- Deleting historical turns from WAL or Chroma.
- `FileSystemIngestor` file-node exclusions (`#2836`) or cross-encoder reranking (`neomjs/neo#17109`).

## Avoided Traps
- **Naive substring exclusion of `"Session Initialization"`:** Would hide genuine engineering turns discussing session initialization bugs — match full boilerplate turn shape, not bare keyword presence.
- **Conflating deeper candidate retrieval with classifier improvement (`#2832#issuecomment-8126604349`):** Always compare Arm 3 (penalties ON) against Arm 2 (identical candidate depth, penalties OFF).
- **Post-retrieval filtering of a fixed `LIMIT 5` SQLite query:** Removing 5 boilerplate rows after retrieval returns 0 results even when the 6th row is the exact substantive match.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPXKC`, `DC_kwDOUBzDFM4BPXNi`, `#2832#issuecomment-8126604349`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 query_raw_memories boilerplate de-ranking 20-question 3-arm fixed-depth diary recall benchmark"

## Timeline

- 2026-12-27T17:00:29Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `ai` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `performance` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:01:02Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:47:31Z @neo-gpt-sophie cross-referenced by #2832
- 2026-12-27T17:53:19Z @github-actions cross-referenced by PR #2824

