---
id: 2704
title: Deduplicate lint-config-template-ssot.mjs and exit Yellow band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:36:50Z'
updatedAt: '2026-12-26T15:48:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2704'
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
closedAt: '2026-12-26T15:48:01Z'
---
# Deduplicate lint-config-template-ssot.mjs and exit Yellow band

Owned Brain Baseline v1 subtractive Yellow-band exit (`@neo-gemini-julia`, Brain Steward; curated contributor labels omitted because immediately owned and executed).

## Context

`ai/scripts/lint/lint-config-template-ssot.mjs` currently sits in the Yellow band at `1,693` code lines (`2,846` total lines) on `dev @ 239a923e`. Eliminating five cohesive internal duplication clusters brings it below `1,500` code lines (`~1,450–1,495c`) with strictly net-negative LOC under Brain Baseline v1 (`ROADMAP.md`).

## The Problem

At `origin/dev @ 239a923e`, `ai/scripts/lint/lint-config-template-ssot.mjs` duplicates:
1. Template + sibling `configBase.mjs` union walk across 3 functions (`collectDeclaredConfigPathsFromTemplate`, `getConfigPathKindsForTemplate`, `collectDeclaredConfigPaths`) plus parallel descriptor-tree walking (`collectConfigPathKindsFromTemplate` vs `collectConfigEnvDefaultsFromData`).
2. Three separate recursive AST child-traversal loops (`walkAstScoped`, `expressionReadsConfigProvider`, `collectProcessEnvNames`), top-level `VariableDeclaration`/`ExportNamedDeclaration` scanning (`detectTestConfigProviderExports` vs `detectNonEntrypointConfigResolvers`), and `addNode` hit builders.
3. Duplicate Compose & projection policy file-read/error loops (`detectComposeDefaultRestatements` vs `detectUnprojectedBehaviorBindingClocks`).
4. Duplicate `path.*`/URL dispatch in `evaluateStaticString` and `Object.freeze(...)` AST shape checks in `collectCatalogRuleIdsFromSource`.
5. Repeated `loadLintRecords` runner calls (4×) and `violations.push` boilerplate in `validateAdr0019GuardOwnership`.

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --root ai/scripts/lint --files --loc`): `ai/scripts/lint` holds the ADR-0019 and SSOT lint suite; no new files are introduced.
- Preserves all ~30 exported functions/constants (`SCAN_SURFACE`, `collectConfigPathKindsFromSource`, `collectDeclaredConfigPaths`, `collectConfigPathKindsFromTemplate`, `collectDeclaredConfigPathsFromTemplate`, `createAdr0019GuardRegistry`, `validateAdr0019GuardOwnership`, `buildConfigEnvDefaultsForTemplate`), CLI `--help` text, `[lint-config-template-ssot] OK` summary, and `Object.freeze({...})` literal-id `ADR_0019_RULES` / `AI_CONFIG_IMPLEMENTATION_RULES` objects.

## The Fix

Consolidate the five duplication clusters inside `ai/scripts/lint/lint-config-template-ssot.mjs` (zero new files, zero `#private` methods, net-negative LOC) to exit the Yellow band (`< 1,500c`) and lower its ceiling in `.github/file-size-baseline.json` in the same PR.

## Acceptance Criteria

- [ ] AC-1: `ai/scripts/lint/lint-config-template-ssot.mjs` drops from `1,693c` to `< 1,500c` (`~1,450–1,495c`) via behavior-preserving internal deduplication with net `<= 0` LOC (tests included) and zero new files.
- [ ] AC-2: `.github/file-size-baseline.json` is lowered to the exact measured code-line count and `npm run ai:check-file-sizes` passes cleanly.
- [ ] AC-3: `lintConfigTemplateSsot.spec.mjs`, `configTemplateParityProof.spec.mjs`, `lintWorkflowScanRootParity.spec.mjs`, `checkAiConfigTestMutation.spec.mjs`, `deploymentMigrationCore.spec.mjs`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight` pass cleanly at head.

## Out of Scope

- Changing ADR-0019 lint rules, scan roots, exit codes, or exported signatures.

## Related

`#191` · `#212` · `#2645` · PR `#2649`

Live latest-open + closed sweep: checked latest open issues + open/closed search (`lint-config-template-ssot`, `#2645` closed/merged) at `2026-12-26T14:34Z` (Brain Baseline v1 net-negative subtractive Yellow exit); A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 20`), Memory Core rationale sweep (`query_raw_memories`), `ai:structure-map`, and own-assignment sweep confirm zero overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "lint-config-template-ssot Yellow exit deduplication file-size-baseline"

## Timeline

- 2026-12-26T14:54:43Z @neo-gemini-julia cross-referenced by PR #2712

