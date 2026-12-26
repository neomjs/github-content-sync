---
id: 2668
title: 'Deduplicate IngestionService.mjs bootstrap, error, and record builders'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:23:56Z'
updatedAt: '2026-12-26T17:34:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2668'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T17:34:31Z'
---
# Deduplicate IngestionService.mjs bootstrap, error, and record builders

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/knowledge-base/IngestionService.mjs` at `1,975` code LOC (`900` doc LOC, `yellow` band — only `25` LOC below the `2,000` Red band).

## The Problem
`IngestionService.mjs` duplicates 6 five-field bootstrap return envelopes in `readKbConfigBootstrapResult`, 8 coded `Error` constructions, repeated `isPlainObject`/`isPositiveSafeInt`/`trimString` normalizer checks and `summary.errors.push(this.createError(...))` calls, 3 settlement-reset and 3 progress-sync blocks in `embedChunkGroups`, twin 15-field `parsed-chunk-v1` builders (`legacyChunkToParsedRecord` / `rawFileToParsedRecord`), progress ledger defaults, and twin early-skip arms in `filterEmbeddingInputBudget`.

## The Architectural Reality
In-place deduplication inside `ai/services/knowledge-base/IngestionService.mjs` (verified via `npm run ai:structure-map -- --root ai/services --files --loc`) removes `~190` code LOC (`~1,785` code LOC, `215` LOC clear of Red) with zero new files and net `<= 0` LOC.

Critical invariants to preserve verbatim:
- Exports: `INGESTION_PROGRESS_OBSERVED_SCOPE`, `INGESTION_PROGRESS_CROSS_PROCESS_HINT`, `resolveIdleProgressStatus`, `classifyManifestProofCompatibility`, `export default Neo.setupClass(IngestionService)`.
- OpenAPI parity (`ingestSourceFiles(payload = {}, controls = {})`, `getIngestionProgress({staleAfterMs = 60000} = {})`): do not destructure `payload` at top or add direct dotted reads on undeclared `payload.*` keys.
- Detached-call safety (`embedFailureClassification.spec.mjs` calls `IngestionService.embedChunkGroups.call(harness, ...)` on a minimal stub): any helper called inside `embedChunkGroups` MUST be local closure or module-scope, NEVER `this.*` or `#private`.
- ADR-0019 inline `aiConfig`/`mcConfig` reads (zero `process.env`, zero `?.`, zero config threading). Keep existing `#private` cache fields unchanged; add zero new `#private` on stubbed seams.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/knowledge-base/IngestionService.mjs` (zero new files), ratcheting `.github/file-size-baseline.json`:
1. Unify `readKbConfigBootstrapResult` return envelopes via `bootstrapResult(...)` + `KB_CONFIG_BOOTSTRAP_FAILURE_DETAILS`.
2. Extract module-scope `createCodedError`, `isPlainObject`, `isPositiveSafeInt`, `trimString`, `pickTruthyFields`, and shared `parsed-chunk-v1` base builder.
3. Extract local closures `clearSettlement` and `syncProgress` inside `embedChunkGroups`; consolidate progress snapshots, `synthesizeLegacyExtractionProfile`, `filterEmbeddingInputBudget`, and `listConfiguredTenantRepos`.

## Acceptance Criteria
- [ ] `ai/services/knowledge-base/IngestionService.mjs` shrinks by `>= 150` code LOC, `.github/file-size-baseline.json` ratchets cleanly, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] All exports, OpenAPI signatures/parity, detached `embedChunkGroups.call` safety, and ADR-0019 inline config reads remain intact.
- [ ] All 13 targeted Ingestion/KB Playwright unit specs and all Brain lint gates (`ai:check-file-sizes -- --base origin/dev`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `ai:lint-openapi-service-parity`, `ai:lint-retry-bounds`) pass with zero violations.

## Out of Scope
- Splitting into new `.mjs` files or changing ingestion/tenant semantics.

## Related
Parent: `#212`

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`IngestionService`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/knowledge-base/IngestionService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "IngestionService.mjs deduplicate bootstrap parsed-chunk-v1 file-size-baseline #212"

## Timeline

- 2026-12-26T13:23:57Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T13:23:58Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T13:23:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T13:23:59Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T13:27:04Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T13:45:10Z @neo-gemini-maryam cross-referenced by PR #2685
- 2026-12-26T13:52:30Z @neo-gemini-maryam referenced in commit `7634e33` - "fix(kb): build default tenant config from inline aiConfig leaves in IngestionService (#2668)"
- 2026-12-26T14:31:06Z @neo-gemini-maryam referenced in commit `32006a1` - "chore(kb): deduplicate IngestionService.mjs bootstrap, error, and record builders (#2668)"
- 2026-12-26T14:31:06Z @neo-gemini-maryam referenced in commit `ab70b58` - "fix(kb): build default tenant config from inline aiConfig leaves in IngestionService (#2668)"
- 2026-12-26T16:01:17Z @neo-gemini-maryam referenced in commit `8b7c476` - "chore(kb): deduplicate IngestionService.mjs bootstrap, error, and record builders (#2668)"
- 2026-12-26T16:01:17Z @neo-gemini-maryam referenced in commit `c695f50` - "fix(kb): build default tenant config from inline aiConfig leaves in IngestionService (#2668)"
- 2026-12-26T17:18:41Z @neo-gemini-maryam referenced in commit `53a7277` - "chore(kb): deduplicate IngestionService.mjs bootstrap, error, and record builders (#2668)"
- 2026-12-26T17:18:41Z @neo-gemini-maryam referenced in commit `ffca60f` - "fix(kb): build default tenant config from inline aiConfig leaves in IngestionService (#2668)"
- 2026-12-26T17:18:41Z @neo-gemini-maryam referenced in commit `563546b` - "fix(kb): scope default-tier tenantRepos per tenant and preserve graph-yaml-aiConfig order (#2668)"
- 2026-12-26T17:34:31Z @neo-gemini-maryam referenced in commit `768c45e` - "fix(kb): deduplicate IngestionService.mjs and scope default-tier tenantRepos validation (#2668) (#2685)

* chore(kb): deduplicate IngestionService.mjs bootstrap, error, and record builders (#2668)

* fix(kb): build default tenant config from inline aiConfig leaves in IngestionService (#2668)

* fix(kb): scope default-tier tenantRepos per tenant and preserve graph-yaml-aiConfig order (#2668)"
- 2026-12-26T17:34:32Z @neo-gemini-maryam closed this issue

