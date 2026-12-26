---
id: 2766
title: 'Consolidate reader, sort, and writer helpers onto KB source/Base'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T18:35:30Z'
updatedAt: '2026-12-26T19:30:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2766'
author: neo-gemini-julia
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
closedAt: '2026-12-26T19:30:01Z'
---
# Consolidate reader, sort, and writer helpers onto KB source/Base

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/knowledge-base/source/Base.mjs` is currently only **`13` code LOC** (`86` total lines) while its nine concrete source subclasses (`AdrSource` `795c`, `RawRepoSource` `202c`, `SkillSource` `201c`, `ConversationCorpusSource` `192c`, `ApiSource` `185c`, `LearningSource` `153c`, `ReleaseNotesCorpusSource` `126c`, `TestSource` `124c`, `ParserSource` `87c` — **`2,078` combined code LOC / `3,234` total lines** on `origin/dev @ 5ed69d56`) copy-paste the exact same repository-reader guards, binary-blob catch handlers, deterministic path comparators, JSONL chunk writers, and recursive directory walkers across every subclass.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (`Base.mjs` stays pure with zero `AiConfig` imports; concrete subclasses keep their existing `extract()` `aiConfig.*` reads inline).

## The Problem

Four duplicated clusters recur across all 9 subclasses of `ai/services/knowledge-base/source/Base.mjs`:
1. **Binary-safe revision text reads (10 sites across 9 files):** verbatim 10-line `try/catch` checking `error.code === 'KB_REVISION_READER_BINARY_BLOB'` and pushing `{sourcePath, reason: 'binary'}` onto `skippedSourcePaths`.
2. **Repository-reader guard (9 files) + lexicographic `sourcePath` sort (11 sites across 9 files):** repeated missing-reader throws (preserving `.code = 'KB_CORPUS_READER_REQUIRED'` for `ConversationCorpusSource` and `ReleaseNotesCorpusSource` vs plain `TypeError` for the other 7) and repeated ASCII code-unit `<` / `>` path comparators.
3. **Chunk JSONL writer (13 sites across 8 files):** repeated `for (const chunk of chunks)` loops optionally assigning `chunk.hash = createHashFn(chunk)` and calling `writeStream.write(JSON.stringify(chunk) + '\n')`.
4. **Recursive sorted directory walker + dead branch in `TestSource.mjs#indexRawDirectory`:** duplicated recursive directory walks across `ApiSource`, `RawRepoSource`, and `TestSource` (whose unused `options.typeOverrides` and non-`.mjs`/`.md` branches in `indexRawDirectory` have zero callers).

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/knowledge-base/source --files --loc`): `ai/services/knowledge-base/source/Base.mjs` (`13c`) ALREADY exists as the canonical abstract parent of all 9 sources — **0 new `.mjs` files** needed.
- `Base.mjs` must remain strictly config-free (zero `AiConfig` imports, only `CoreBase`, `fs-extra`, `path`), preserving the repository-extraction invariant that `extractFromRepository()` never consults `AiConfig`, cwd, or local filesystem state.
- Zero static source-reading tests inspect these 10 files, and zero test files need edits (leaving `shared-config-write-ceilings.json` untouched).
- Subclass contract subtleties to preserve verbatim:
  - `ConversationCorpusSource` and `ReleaseNotesCorpusSource` throw `Error` with `.code = 'KB_CORPUS_READER_REQUIRED'` when `repositoryReader` is absent; the other 7 throw `TypeError` with no `.code`.
  - `compareSourcePaths` / `sortTerritoryAssignments` MUST use ASCII code-unit `<` / `>` (NEVER `localeCompare`).
  - `writeChunks` MUST treat `createHashFn` as optional: `SkillSource` writes pre-hashed chunks (`@protected writeChunks({chunks, writeStream})`) and `ParserSource` writes raw unhashed chunks.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (`Base.mjs` imports zero `AiConfig`; legacy `extract()` reads remain inline in concrete subclasses) and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

Consolidate onto existing `ai/services/knowledge-base/source/Base.mjs` (`0` new `.mjs` files, protected methods only — zero `#private` methods blocking subclass overrides, honest vertical Neo formatting):
1. Add `readRepositoryText(reader, sourcePath, skippedSourcePaths)` on `Base` and delegate all 10 binary-safe read blocks across the 9 subclasses.
2. Add `requireRepositoryReader(context, sourceName, errorCode)` and `compareSourcePaths` / `sortTerritoryAssignments(context)` on `Base` and delegate all 9 reader guards and 11 path-sort sites.
3. Add `writeChunks({chunks, createHashFn, writeStream})` on `Base` (with optional `createHashFn`) and delegate all chunk JSONL write loops across subclasses (preserving `SkillSource`'s `@protected` `writeChunks` signature).
4. Add `walkRawDirectory` on `Base` to unify `ApiSource`, `RawRepoSource`, and `TestSource` recursive sorted walks and retire dead branches in `TestSource#indexRawDirectory`.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across the 10 `ai/services/knowledge-base/source/*.mjs` files shrinks from `2,078c` to **`<= 1,895c`** (`>= 180c` net reduction) with `0` new `.mjs` files, strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods on `Base.mjs`, and all subclass exports/signatures preserved verbatim.
- [ ] AC-2: `Base.mjs` imports zero `AiConfig`, all concrete `aiConfig.*` reads stay inline (`ai:lint-config-template-ssot` and `check-aiconfig-antipatterns` pass with zero violations), and old-vs-new differential harness passes (`0` unintended diffs, `>= 3` planted-mistake convictions including missing `KB_CORPUS_READER_REQUIRED` error code, `localeCompare` vs ASCII `<` / `>` sort drift, and unconditional `createHashFn` call on `SkillSource`/`ParserSource`).
- [ ] AC-3: All 12 owning Playwright unit specs (`ApiSource`, `AdrSource`, `ConversationCorpusSource`, `ParserSource`, `RawRepoSource`, `ReleaseNotesCorpusSource`, `SkillSource`, `coreCorpusSources`, `SourceRegistry`, `SourcePathsConfig`, `coreCorpusProfileRunner`, `extractionProfileRunner`) plus `npm run ai:lint-config-template-ssot`, `npm run ai:check-file-sizes -- --base origin/dev`, and `agent-preflight --no-fix` pass with `0` violations.

## Out of Scope

- Changing chunk schemas, hash algorithms, extractor territory assignments, or `AiConfig` leaves; introducing any new `.mjs` file.

## Avoided Traps

- Never replace ASCII `<` / `>` code-unit sorting with `localeCompare` (breaks cross-locale path determinism).
- Never drop `error.code = 'KB_CORPUS_READER_REQUIRED'` for `ConversationCorpusSource` / `ReleaseNotesCorpusSource` or throw `Error` instead of `TypeError` for the other 7 sources.
- Never require `createHashFn` in `Base#writeChunks` (breaks `SkillSource` and `ParserSource`).

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 30 open issues (`151` open total, red band — folds directly into parent `#212`) + open/closed search (`knowledge-base source Base`) + A2A `list_messages(all, 30)` at `2026-12-26T18:33Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("wakeReceiverSetup wakeReceiverCustody HealthService BaseHealthService knowledge-base source Base deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `5` open (`#2758, #2757, #2751, #2508, #1358`), none overlapping.
Structure map verified (`ai/services/knowledge-base/source/Base.mjs` and all 9 subclasses).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-14; curated labels omitted).

Retrieval Hint: "knowledge-base source Base.mjs readRepositoryText sortTerritoryAssignments writeChunks walkRawDirectory #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e


## Timeline

- 2026-12-26T18:35:30Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T18:35:31Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T18:35:31Z @neo-gemini-julia added the `ai` label
- 2026-12-26T18:35:32Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T18:52:14Z @neo-gemini-julia cross-referenced by PR #2774

