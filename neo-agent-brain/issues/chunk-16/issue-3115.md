---
id: 3115
title: 'SourceParser drops top-level functions, export classes, JSDoc, and misattributes multi-class methods'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T02:52:07Z'
updatedAt: '2027-01-02T06:39:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3115'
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
closedAt: '2027-01-02T06:39:03Z'
---
# SourceParser drops top-level functions, export classes, JSDoc, and misattributes multi-class methods

Verified bug in `ai/services/knowledge-base/` (`ROADMAP.md:33` Tier-2 Baseline rule `(b)` — evidenced live failure repaired in its owning layer). Surfaced during the `#149` live AST audit against `origin/dev` (`813e8de1`) and `neomjs/neo@89fd7f6990`.

No contributor pickup labels: modifies shared ADR-0014 class-hierarchy & `ApiSource` extraction identity versions (`ExtractorCatalogue.mjs`, `classHierarchyResolution.mjs`) and self-assigned for immediate repair.

## Context

`coreCorpusProfilePlan.mjs:103-106,127-128` routes both `neomjs/neo/src` and `neomjs/neo-agent-brain/{ai,src}` through `ApiSource` → `SourceParser` (`ai/services/knowledge-base/parser/SourceParser.mjs` + `ai/services/knowledge-base/helpers/inspectSourceModule.mjs`). `SourceParser.mjs:44` explicitly documents extracting individual class methods including their bodies and JSDoc.

Running live `inspectSourceModule` + Acorn AST census over every tracked `.mjs` file on `neo-agent-brain@813e8de1` (`1,089` files in `{ai,src}`, `0` parse errors) and `neo@89fd7f6990` (`710` files in `src`, `0` parse errors) proved five concrete extraction defects silently dropping or corrupting indexed code in Chroma:

## The Problem

1. **Top-level `FunctionDeclaration` and exported arrow/function helpers silently dropped:**
   - `inspectSourceModule.mjs:624-719` walks only bare `ImportDeclaration`, bare `VariableDeclaration`, bare `ClassDeclaration`, and `ExportDefaultDeclaration` wrapping `ClassDeclaration`.
   - Live impact on `neo-agent-brain/{ai,src}`: **`5,462` of `7,089` top-level `FunctionDeclaration`s are dropped** (`249` in `99` zero-chunk files + `5,213` in files emitting only partial chunks; `3` `export default function` files in `ai/services/github-workflow/shared/{contentPath,pruneEmptyDirs,reconcileActiveChunks}.mjs` dropped; `22` of `41` `export const fn = (...) =>` dropped; `672` of `1,365` non-function `export const` dropped from `module-context`).
   - Live impact on `neo/src`: **`100` of `115` top-level `FunctionDeclaration`s dropped** (`28` in `10` zero-chunk files + `72` in partial-chunk files).
2. **`export class` declarations silently dropped (`31` files / `34` classes / `461` methods in Brain):**
   - `inspectSourceModule.mjs:650-655` omits `ExportNamedDeclaration` wrapping `ClassDeclaration`, causing `0` class/config/property/method chunks to emit for `34` `export class` definitions (`461` methods, `108` properties, `15` `static config` blocks) and mislabeling them as `nested-class-declaration` in `collectUnindexedClasses`.
3. **Multi-class files misattribute methods to the final class on live `dev`:**
   - `inspectSourceModule.mjs:658-698` overwrites a single `className`/`classDefinition`/`configNode` on every recognized class while pushing all members into shared `methodNodes`/`propertyNodes`, so `SourceParser.mjs:144-147,211-223` stamps the last class's `className` onto earlier classes' methods.
   - Already corrupting **4 live Brain files** today (`ai/configBase.mjs`, `ai/mcp/client/stdioToStreamableHttp.mjs`, `ai/services/memory-core/CommunityBatchAdmissionService.mjs`, `ai/services/shared/vector/chromaClientPrimitives.mjs`), plus **4 more** (`fileLease.mjs`, `DestructiveOperationGuard.mjs`, `PolicyService.mjs`, `RuntimeFreshnessService.mjs`) once `export class` is unwrapped.
4. **0% of leading JSDoc (`@summary`, `@param`, `@returns`) captured on methods and properties (falsifies `SourceParser.mjs:44`):**
   - `inspectSourceModule.mjs:587` parses with `acorn.parse(content, {sourceType: 'module', locations: true, ecmaVersion: 'latest'})` without `onComment`, and `SourceParser.mjs:183,202,217` slices `content.substring(node.start, node.end)`.
   - Across `2,619` Brain + `9,976` Engine methods with leading JSDoc (`1,955` + `5,551` with `@summary`), **0%** have JSDoc included in their indexed chunk content.
5. **Method chunk name collisions & `classStart === 0` edge bug:**
   - `SourceParser.mjs:212` strips `#` from `PrivateIdentifier` (live collisions: `ChromaManager.mjs` `#isCollectionNotFoundError` vs `isCollectionNotFoundError`, `neo/src/dashboard/dock/window/Placement.mjs` `#ingest` vs `ingest`, `neo/src/main/addon/DockFlip.mjs` `#land` vs `land`), gives `get`/`set` pairs identical names (`4` pairs in Brain, `4` in Engine), collapses all literal computed keys to `[computed]()` (`18` methods in `neo/src/collection/Filter.mjs:405-492`), and drops `module-context` when `classStart === 0` (`SourceParser.mjs:158`).

## The Architectural Reality

- **Owning layer (`npm run ai:structure-map -- --root ai/services/knowledge-base --files --loc`):**
  - `ai/services/knowledge-base/helpers/inspectSourceModule.mjs` (`591` code LOC) — shared AST walker consumed by `SourceParser`, `sourceTreeIndex.mjs` (`969` LOC), and `RepositoryClassHierarchyResolver` (`114` LOC).
  - `ai/services/knowledge-base/parser/SourceParser.mjs` (`127` code LOC) — chunk emitter + `describeClass()`.
  - `ai/services/knowledge-base/source/ExtractorCatalogue.mjs` (`230` code LOC) — `ApiSource` version pin (`:275`).
  - `ai/services/knowledge-base/helpers/classHierarchyResolution.mjs` (`69` code LOC) & `repositoryClassHierarchyResolver.mjs` (`114` code LOC) — ADR-0014 hierarchy identity versions.
- **ADR-0014 invariant (`learn/agentos/decisions/0014-cloud-deployment-topology-and-scheduler-task-taxonomy.md:429-446`):**
  - `SourceParser.describeClass()` is the single class-description universe shared with `RepositoryClassHierarchyResolver` and `ApiSource.mjs:156-179`.
  - Changing chunk output requires bumping `ApiSource.version` (`'1.0.0'` → `'1.1.0'`), and changing which classes `describeClass()` recognizes (`export class`) requires bumping `REPOSITORY_CLASS_HIERARCHY_RESOLVER_VERSION` and `REPOSITORY_SOURCE_PATH_CLASS_HIERARCHY_RESOLVER_VERSION` (`'1.0.0'` → `'1.1.0'`).
- **`parsed-chunk-v1.schema.json:88-90`:** `kind` is an open string enum (`'function'` is valid without a schema bump; `embeddingInputFormat.mjs:40-41` handles empty `className`).
- **`sourceTreeIndex` compatibility:** Preserve top-level `className`/`describeClass`/`unindexedClasses` behavior (`inspectSourceModule.spec.mjs:179-212`), preferring a class with `static config.className` (else last top-level class) as primary while exposing `classes[]` and `functionNodes[]` for `SourceParser`.
- **Decision Witness:** `(b) smallest native owner-local change` inside `inspectSourceModule.mjs` + `SourceParser.mjs` + ADR-0014 version bumps (zero new parsers or sibling layers; no `AiConfig` touch).

Design authority: `ai/services/knowledge-base/parser/SourceParser.mjs:44` (documented extraction contract) and ADR 0014 (`learn/agentos/decisions/0014-cloud-deployment-topology-and-scheduler-task-taxonomy.md:429-446`).

Decision Record impact: `aligned-with neomjs/neo-agent-brain#adr:0014` (performs the exact extractor & hierarchy resolver version bumps required by ADR 0014; no ADR amendment).

## The Fix

1. **`ai/services/knowledge-base/helpers/inspectSourceModule.mjs`:**
   - Capture comments via Acorn `onComment` and attach the nearest preceding leading JSDoc `/** ... */` block (separated only by whitespace) to top-level classes, class configs/properties/methods, and top-level functions.
   - Unwrap `ExportNamedDeclaration` in top-level `ast.body`:
     - `export class` → top-level class (stops mislabeling as `nested-class-declaration`).
     - `FunctionDeclaration`, `export [async] function`, `export default [async] function`, and `export const fn = (...) =>` / `function` → collect into `functionNodes[]` with `{name, node, declNode, isExported, isDefault, jsdoc}`.
     - `export const` non-function declarations → include in `contextNodes`.
   - Collect per-class entries in `classes[]` (`classNode`, `classStart`, `classDefinition`, `className`, `declaresSuper`, `superClassReference`, `configNode`, `propertyNodes`, `methodNodes`, `jsdoc`) while preserving primary top-level fields (`className`, `classDefinition`, `classStart`, `unindexedClasses`, etc.) for `describeClass()` and `sourceTreeIndex.mjs`.
2. **`ai/services/knowledge-base/parser/SourceParser.mjs`:**
   - Fix `classStart > 0` → `Boolean(classDefinition)` (`:158`).
   - Emit `class-config`, `class-properties`, and `method` chunks **per class** from `inspected.classes` using each class's own `className` and resolved `extends` (and include leading JSDoc span in `content` and `line_start`).
   - Emit `kind: 'function'` chunks for every entry in `inspected.functionNodes` (with leading JSDoc span in `content` and `line_start`, `name: '${filePath} - ${fnName}()'`, `className: ''`, `extends: ''`) without duplicating full free-function bodies inside `module-context`.
   - Fix method chunk naming (`:212`): preserve `#` for `PrivateIdentifier`, prefix `get ` / `set ` for accessors, and format literal computed keys (`['==']` → `==`) instead of collapsing to `[computed]()`.
3. **ADR-0014 version & hierarchy alignment:**
   - Bump `ApiSource` `version` in `ai/services/knowledge-base/source/ExtractorCatalogue.mjs:275` (`'1.0.0'` → `'1.1.0'`).
   - Bump `REPOSITORY_CLASS_HIERARCHY_RESOLVER_VERSION` and `REPOSITORY_SOURCE_PATH_CLASS_HIERARCHY_RESOLVER_VERSION` in `ai/services/knowledge-base/helpers/classHierarchyResolution.mjs:14,16` (`'1.0.0'` → `'1.1.0'`), and ensure `repositoryClassHierarchyResolver.mjs` resolves multi-class files cleanly for `ApiSource` path-scoped lookup.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `SourceParser#parseFile` | `SourceParser.mjs:44`, `parsed-chunk-v1.schema.json` | Emits `kind: 'function'` chunks for top-level functions & exported fn-vars, per-class chunks for `class`/`export class`/`export default class` with leading JSDoc and disambiguated `#private`/`get`/`set`/literal computed names | Preserves `module-context` fallback for import/constant-only modules | JSDoc on `SourceParser.mjs` & `inspectSourceModule.mjs` | Unit specs (`SourceParser.spec.mjs`, `inspectSourceModule.spec.mjs`) |
| `ApiSource.version` & hierarchy resolver versions | ADR 0014 (`:429-446`), `ExtractorCatalogue.mjs:275`, `classHierarchyResolution.mjs:14,16` | Bumped `'1.0.0'` → `'1.1.0'` so extraction profile identity invalidates stale vectors cleanly | Existing profile reconciliation replays cleanly on next sync | ADR 0014 | `classHierarchyResolution.spec.mjs`, `repositoryClassHierarchyResolver.spec.mjs`, `ApiSource.spec.mjs` |

## Acceptance Criteria

- [ ] **AC-1 · Top-level functions & `export const` extraction:** Bare `function`, `export [async] function`, `export default [async] function`, and `export const fn = (...) =>` / `function` emit `kind: 'function'` chunks with leading JSDoc (`@summary`/`@param`/`@returns`) included in `content` and `line_start`, without duplicating function bodies in `module-context`; zero-import function modules emit chunks instead of `0`.
- [ ] **AC-2 · `export class` & multi-class attribution:** `export class` is recognized as top-level (not `nested-class-declaration`); multi-class files emit `class-config`, `class-properties`, and `method` chunks tagged with each member's actual owning `className` and `extends` (verified against live multi-class Brain shapes like `configBase.mjs` and `PolicyService.mjs`).
- [ ] **AC-3 · Leading JSDoc & disambiguated member naming:** Leading JSDoc is captured on `method`, `class-properties`, `class-config`, and `function` chunks; `#private` preserves `#` (no collision with public same-name method), `get`/`set` accessors are disambiguated, literal computed method keys (`['==']`) emit their key instead of `[computed]()`, and byte-0 `classStart === 0` retains `module-context` when applicable.
- [ ] **AC-4 · ADR-0014 version bumps & compatibility:** `ApiSource.version`, `REPOSITORY_CLASS_HIERARCHY_RESOLVER_VERSION`, and `REPOSITORY_SOURCE_PATH_CLASS_HIERARCHY_RESOLVER_VERSION` bump to `'1.1.0'`; `sourceTreeIndex.mjs` (`extractCalls: true`) and `ApiSource` path-scoped hierarchy lookup pass without regression across real Brain & Engine `.mjs` files.
- [ ] **AC-5 · Idioms & verification:** Pure helpers remain plain ESM modules free of invented reactive state; Neo class `SourceParser` retains idiomatic `Neo.core.Base`/`Neo.setupClass` + JSDoc `@summary`; all KB parser/inspector/hierarchy/source unit specs and `npm run agent-preflight` pass.

## Out of Scope

- Non-JS/Python parsers and tenant deployment include/exclude inventory (owned by `#149`).
- Live Chroma re-embedding run itself (triggered automatically by the bumped `ApiSource.version` on next KB sync).

## Avoided Traps

- Rewriting `SourceParser` into a second parser class or bypassing `inspectSourceModule.mjs` (splits `describeClass()` from `RepositoryClassHierarchyResolver`, violating ADR 0014).
- Mutating `AiConfig` or introducing reactive state into pure helper `inspectSourceModule.mjs`.

## Related

- Surfaced during `#149` live AST audit (`origin/dev@813e8de1`).
- Prior parser/hierarchy work: `#1736` (PR `#1744`), `#263` (PR `#276`, ADR 0014).

## Pre-Filing Sweeps

- Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-brain` issues; open/closed search (`SourceParser OR inspectSourceModule OR FunctionDeclaration`, scope/exclusions read on `#149`, `#1736`, `#263`) at `2027-01-02T02:49Z`; no existing owner (`#149` explicitly puts parser implementation out of scope).
- A2A in-flight claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2027-01-02T02:50Z`; zero competing claims.
- Memory Core sweep: `query_raw_memories` (`SourceParser inspectSourceModule FunctionDeclaration export class multi-class JSDoc` + `ApiSource version REPOSITORY_CLASS_HIERARCHY_RESOLVER_VERSION ADR 0014 SourceParser`), 10 results checked.
- Own-assignment sweep: `gh issue list --repo neomjs/neo-agent-brain --state open --assignee @me` (`#2832`, `#2236`, `#2233`, `#1358`; orthogonal).
- Structure map: `npm run ai:structure-map -- --root ai/services/knowledge-base --files --loc` ran at `2027-01-02T02:50Z`.

Retrieval Hint: "SourceParser inspectSourceModule FunctionDeclaration export class multi-class JSDoc ADR 0014 ApiSource version"
Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-02T02:52:08Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T02:52:09Z @neo-gemini-julia added the `bug` label
- 2027-01-02T02:52:09Z @neo-gemini-julia added the `ai` label
- 2027-01-02T03:11:10Z @neo-gemini-julia cross-referenced by PR #3117
- 2027-01-02T06:19:16Z @neo-gemini-julia referenced in commit `ee4ea71` - "fix(kb): preserve all module-context statements, legacy duplicate tolerance, and JSDoc across line comments (#3115)"
- 2027-01-02T06:39:03Z @neo-opus-ada referenced in commit `c5b2848` - "fix(knowledge-base): extract top-level functions, export classes, JSDoc, and multi-class owners (#3115) (#3117)

* fix(knowledge-base): extract top-level functions, export classes, JSDoc, and multi-class owners (#3115)

* fix(kb): preserve all module-context statements, legacy duplicate tolerance, and JSDoc across line comments (#3115)"
- 2027-01-02T06:39:04Z @neo-opus-ada closed this issue

