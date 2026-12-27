---
id: 2800
title: 'Consolidate GitHub workflow corpus sync refetch, reconcile, and pagination helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T20:07:49Z'
updatedAt: '2026-12-27T10:03:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2800'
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
closedAt: '2026-12-27T10:03:43Z'
---
# Consolidate GitHub workflow corpus sync refetch, reconcile, and pagination helpers

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), following the initial corpus helper extraction (`#2757`), five GitHub Workflow sync modules (`ai/services/github-workflow/sync/DiscussionSyncer.mjs`, `IssueSyncer.mjs`, `PullRequestSyncer.mjs`, `ReleaseNotesSyncer.mjs`, and `syncCorpusHelpers.mjs`) total **`2,393` code LOC** (`4,019` total lines) on `origin/dev @ 28eddb8a` while retaining four cross-syncer duplication clusters across single-item refetch loops, active-to-archive location reconciliation, stale-copy cleanup + named-refetch verification tails, and delta-pagination/comment formatting.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (read live `aiConfig` leaves inline inside `syncCorpusHelpers.mjs` — never pass `issueSyncConfig`/`aiConfig` objects as parameters, never add defensive `?.` on guaranteed subtrees, never mutate `aiConfig`).

Zero new `.mjs` files are needed: all shared primitives extend the canonical existing sibling `ai/services/github-workflow/sync/syncCorpusHelpers.mjs`.

## The Problem

Four duplication clusters (`~693c` gross, `~-253c` net) remain across the four syncers:
1. **Single-item recovery refetch loop (`refetchCorpusItemsByNumber`, `171c` gross -> `~-81c` net):** `DiscussionSyncer.mjs:1248-1324`, `IssueSyncer.mjs:825-899`, and `PullRequestSyncer.mjs:803-867` repeat `[...numbers]`, `buildSyncInventory(type)`, per-id GraphQL fetch, missing/drop/denylist guard with `indexMutations.remove`, bucket plan + path resolution, render + `calculateContentHash`, `fs.mkdir` + `fs.writeFile`, stale copy removal, stats/metadata update, `indexMutations.upsert`, and error capture.
2. **Closed/merged active-to-archive location reconciler (`archiveCorpusItem` and `finishArchivePass`, `166c` gross -> `~-70c` net):** `IssueSyncer.mjs:906-1048` and `PullRequestSyncer.mjs:219-342` repeat release-loaded guard, `buildSyncInventory`, active-to-archive check (never moving into active), `existsSync(correctPath)` collision preservation (`stats.collisions.push`), `fs.mkdir` + `fs.rename`, batched `updateContentIndex` (loud rethrow on failure), `pruneEmptyDirs`, and summary logging.
3. **Stale copy cleanup, named-refetch verification tails, & duplicate `calculateContentHash` (`removeOtherCorpusCopies`, `runNamedRefetchPass`, `112c` gross -> `~-48c` net):** `DiscussionSyncer.mjs:167-226` (strict throw + ownership check + `finally` inventory scrub), `IssueSyncer.mjs:498-517` (warn-on-error), `PullRequestSyncer.mjs:508-516`, named-refetch verification tails across all three, and `ReleaseNotesSyncer.mjs:61-70` duplicating `calculateContentHash` already exported by `syncCorpusHelpers.mjs`.
4. **Bucket-plan entry merge, `UPDATED_AT`-DESC delta pagination, & authored Markdown comment blocks (`mergePlanEntries`, `paginateDeltaConnection`, `formatAuthoredCommentBlocks`, `244c` gross -> `~-54c` net):** repeated across `DiscussionSyncer.mjs`, `IssueSyncer.mjs`, and `PullRequestSyncer.mjs`.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/github-workflow/sync --files --loc`): `syncCorpusHelpers.mjs` is the canonical helper sibling in `ai/services/github-workflow/sync/`; `0` files sit in `.github/file-size-baseline.json` (max `861c`).
- `DiscussionSyncer.mjs:270-651` (deletion receipt matching/reconciliation) MUST stay untouched to remain completely clear of `#1358` and provisional shell `#2529`.
- **Static `readFile` guard (verified):** `test/playwright/unit/ai/mcp/server/github-workflow/ConfigCompleteness.spec.mjs:79-105` reads `IssueSyncer.mjs`, `PullRequestSyncer.mjs`, `DiscussionSyncer.mjs`, `ReleaseNotesSyncer.mjs`, `MetadataManager.mjs`, and `archivePath.mjs` and checks every `issueSyncConfig.<key>` match against `config.template.mjs`. No undeclared keys may be introduced.
- Zero `retry-bound-registry.json` entries touch these 5 files; zero overlap with any open PR (`#2781..#2798`) or Maryam's `#2792-#2795`.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Extend existing `ai/services/github-workflow/sync/syncCorpusHelpers.mjs` (ADR-0019 inline `aiConfig` leaves only, zero `#private` methods, full `@summary`/`@param`/`@returns` JSDoc) with `refetchCorpusItemsByNumber`, `archiveCorpusItem`, `finishArchivePass`, `removeOtherCorpusCopies`, `runNamedRefetchPass`, `mergePlanEntries`, `paginateDeltaConnection`, and `formatAuthoredCommentBlocks`.
2. Refactor `DiscussionSyncer.mjs` (leaving L270-651 deletion reconciliation untouched), `IssueSyncer.mjs`, `PullRequestSyncer.mjs`, and `ReleaseNotesSyncer.mjs` (deleting private `#calculateContentHash`) to delegate to `syncCorpusHelpers.mjs` with 100% public export parity and exact strict-vs-warn error semantics.
3. Verify exact parity via an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions), all 9 owning Playwright specs + `McpHandlerSignatureGate.spec.mjs`, and Brain lint/preflight gates.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across the 5 `ai/services/github-workflow/sync/*.mjs` files shrinks from `2,393c` to **`<= 2,305c`** (`>= 88c` net code LOC deleted, `0` new files), strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods added, full JSDoc, ADR-0019 clean (`0` `issueSyncConfig`/`aiConfig` parameter threading, `0` `process.env`, `0` defensive `?.`), `0` `.github/file-size-baseline.json` edits, `DiscussionSyncer.mjs` deletion-reconciliation block untouched, and `ConfigCompleteness.spec.mjs` static guard + all exports preserved verbatim.
- [ ] AC-2: Exact behavioral parity verified by an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted mistakes convicted: collision overwrite removing `existsSync(correctPath)` guard in `archiveCorpusItem`, error-polarity blur downgrading non-`ENOENT` `fs.unlink` throw to warn for `DiscussionSyncer` in `removeOtherCorpusCopies`, and omitted `indexMutations.remove` when `targetPath` is `null` or denylisted in `refetchCorpusItemsByNumber`).
- [ ] AC-3: All 9 owning Playwright specs (`DiscussionSyncer`, `IssueSyncer`, `PullRequestSyncer`, `ReleaseNotesSyncer`, `MetadataManager`, `SyncService.RechunkOrdering`, `SyncService.Stage2`, `ConfigCompleteness`, `lintConfigTemplateSsot`) + `McpHandlerSignatureGate.spec.mjs`, `npm run ai:check-file-sizes -- --base origin/dev`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Modifying `DiscussionSyncer.mjs` deletion-reconciliation/receipt logic (`#1358`, `#2529`), `MetadataManager.mjs`, `verifyFrontmatterIntegrity.mjs`, or `config.template.mjs`.

## Avoided Traps

- Never pass `aiConfig` or `issueSyncConfig` as helper arguments (ADR-0019 B5); read live `aiConfig.*` leaves directly inside `syncCorpusHelpers.mjs`.
- Never overwrite existing archived files in `archiveCorpusItem` (`existsSync(correctPath)` must push to `stats.collisions` and leave both copies intact).
- Never blur `DiscussionSyncer`'s strict-throw + `finally` inventory scrub with `IssueSyncer`'s warn-on-error unlink policy in `removeOtherCorpusCopies`.

## Related

Related: #212, #2757.

Live latest-open + closed sweep: checked latest 20 open issues (`156` open total, red band — folds directly into parent `#212`) + open/closed search (`DiscussionSyncer OR IssueSyncer OR PullRequestSyncer OR ReleaseNotesSyncer OR syncCorpusHelpers`; read `#2757` `Out of Scope` confirming deletion receipts `#1358`/`#2529` stay untouched) + A2A `list_messages(all, 30)` at `2026-12-26T20:05Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("DiscussionSyncer IssueSyncer PullRequestSyncer ReleaseNotesSyncer syncCorpusHelpers")` (`5` results) + `ask_knowledge_base(type="ticket")`; no prior exclusion.
Own-assignment sweep: `8` open (`#2789, #2788, #2780, #2779, #2778, #2765, #2508, #1358`), zero overlap with `#1358` (deletion reconciliation explicitly untouched).
Structure map verified (`ai/services/github-workflow/sync/`).
Ownership: self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-17; curated labels omitted).

Retrieval Hint: "syncCorpusHelpers DiscussionSyncer IssueSyncer PullRequestSyncer ReleaseNotesSyncer refetchCorpusItemsByNumber archiveCorpusItem finishArchivePass #212 #2757"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e


## Timeline

- 2026-12-26T20:07:50Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T20:07:50Z @neo-gemini-julia added the `ai` label
- 2026-12-26T20:07:51Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T20:08:13Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-27T00:15:06Z @neo-gemini-julia cross-referenced by PR #2813
- 2026-12-27T01:13:00Z @neo-gemini-julia referenced in commit `7397afb` - "chore(github-workflow): unpack options objects, share archive steps, and repair docs (#2800)"
- 2026-12-27T10:03:43Z @tobiu referenced in commit `4c30319` - "chore(github-workflow): consolidate corpus sync refetch, reconcile, and pagination helpers (#2800) (#2813)

* chore(github-workflow): consolidate corpus sync refetch, reconcile, and pagination helpers (#2800)

* chore(github-workflow): unpack options objects, share archive steps, and repair docs (#2800)"
- 2026-12-27T10:03:44Z @tobiu closed this issue

