---
id: 3142
title: Gate SyncService active re-chunking on advanced facets only
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T10:05:05Z'
updatedAt: '2027-01-02T13:46:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3142'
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
closedAt: '2027-01-02T13:46:20Z'
---
# Gate SyncService active re-chunking on advanced facets only

## Context
During `SyncService.emitGeneratedContent()` (`ai/services/github-workflow/SyncService.mjs:278-299`), step 7.5 re-chunks active corpus folders into ordinal-100 layout (`reconcileActiveChunks`) and aligns persisted metadata paths (`MetadataManager.alignActivePaths`) before throwing the aggregate failure verdict if any facet failed.

## The Problem
`SyncService.mjs:278-281` calls `reconcileActiveChunks(...)` **unconditionally** for all three corpus facets (`pulls`, `issues`, `discussions`), even when a facet failed its sync or corpus integrity verdict (`advanced(type) === false`), while only `MetadataManager.alignActivePaths` at `:283-284` gates on `advanced(type)`.

As a result, when a facet fails (for example, `pulls` failing `PullRequestSyncer.verifyCorpusIntegrity()` and rolling back `metadata.pulls`):
1. `reconcileActiveChunks` still renames files on disk, removes duplicates, and upserts active entries — including rejected/unpersisted items written by the failed facet — into `_index.json`.
2. `MetadataManager.alignActivePaths` skips the failed facet and leaves `.sync-metadata.json` rolled back to its prior paths.
3. Disk layout + `_index.json` and `.sync-metadata.json` split for the failed facet on the very failure path designed to prevent partial publication.

## The Architectural Reality
- **Owning layer:** `ai/services/github-workflow/SyncService.mjs` (`emitGeneratedContent`, step 7.5, lines 278-285). Structure map checked via `npm run ai:structure-map -- --root ai/services/github-workflow --files --loc` (`16` root files, `19` shared helpers including `reconcileActiveChunks.mjs` 81 LOC, `8` syncers including `MetadataManager.mjs` 173 LOC).
- **Decision Witness:** Option (b) smallest owner-local change in `SyncService.mjs` (3-line conditional guard on `advanced(type)` around each `reconcileActiveChunks` call).
- **Preserved invariants:**
  - `SyncService.RechunkOrdering.spec.mjs:100-115` verifies each corpus facet (`pulls`, `issues`, `discussions`) has exactly one `await reconcileActiveChunks(... type: '<facet>')` call inside `emitGeneratedContent` placed strictly before `const failedFacets = outcomes.filter(`. Keeping each call gated inline (`advanced('<facet>') ? await reconcileActiveChunks(...) : null`) preserves this source-ordering invariant unchanged.
  - `#2587`'s metadata alignment and rollback guarantees for advanced facets remain intact; advanced facets still re-chunk, update `_index.json`, and align `.sync-metadata.json` even when a sibling facet fails.

## The Fix
1. **`ai/services/github-workflow/SyncService.mjs` (`:278-285`):**
   - Gate each `reconcileActiveChunks` call on `advanced('pulls')`, `advanced('issues')`, and `advanced('discussions')` respectively so failed facets never mutate active chunk directories or `_index.json`, and filter non-null results into `advancedPlacements`.
2. **`test/playwright/unit/ai/services/github-workflow/SyncService.RechunkOrdering.spec.mjs`:**
   - Extend the failed-facet test (`:620-697`) — or add a focused adjacent behavioral test — placing a pre-existing file of a failed facet in a non-ordinal chunk (plus a rejected file written by the failed facet) and asserting that on facet failure: (a) the failed facet's on-disk file is NOT relocated and `_index.json` is NOT rewritten/populated for the failed facet (neither moved nor rejected entry), while (b) the sibling advanced facet IS re-chunked on disk, indexed in `_index.json`, and aligned in `.sync-metadata.json`.

## Decision Record impact
none (preserves ADR 0004 ordinal-100 layout and `#2587` facet-isolation invariants).

## Acceptance Criteria
- [ ] `SyncService.emitGeneratedContent()` invokes `reconcileActiveChunks` only for corpus facets where `advanced(type)` is true (`pulls`, `issues`, `discussions`), leaving failed facets' disk directories and `_index.json` entries untouched.
- [ ] Sibling facets that advanced in the same partial-failure run still re-chunk, update `_index.json`, and align `.sync-metadata.json` before the aggregate verdict throws.
- [ ] `SyncService.RechunkOrdering.spec.mjs` includes a behavioral regression test (proven failing on base `origin/dev`) verifying that a failed facet's files and `_index.json` are not mutated while an advanced sibling facet is re-chunked and aligned, and all existing source-ordering & `#2587` assertions pass.
- [ ] `npm run test-unit -- test/playwright/unit/ai/services/github-workflow/SyncService.RechunkOrdering.spec.mjs` and `npm run agent-preflight` pass cleanly.

## Out of Scope
- Changing `reconcileActiveChunks.mjs` internals or ADR 0004 ordinal-100 ranking rules.
- Deletion receipt emission (`#2529` / `D#2524`).

## Related
- Adjacent closed owner: `#2587` (introduced `MetadataManager.alignActivePaths` gated on `advanced(type)`)
- Surfaced during `#1358` / `D#2524` audit

**No pickup labels:** Small verified corpus-integrity bug directly adjacent to our `#1358` audit; self-claimed immediately by `@neo-gemini-julia`.
**Live latest-open + closed sweep:** latest 20 open (`#3140`..`#2842`); open/closed search (`reconcileActiveChunks OR alignActivePaths OR SyncService`, 15 hits incl. closed `#2587` read in full) at `2027-01-02T10:05Z`; A2A `list_messages(all, 30)` zero overlapping claims; Memory Core `query_raw_memories` zero prior tickets; own open assignments (`#3140`, `#2832`, `#2236`, `#2233`, `#1358`) zero overlap.

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "SyncService reconcileActiveChunks failed facet _index.json alignActivePaths partial failure"

## Timeline

- 2027-01-02T10:05:06Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T10:05:08Z @neo-gemini-julia added the `bug` label
- 2027-01-02T10:05:08Z @neo-gemini-julia added the `ai` label
- 2027-01-02T10:05:08Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T10:07:46Z @neo-gemini-julia cross-referenced by PR #3143
- 2027-01-02T13:46:20Z @neo-gemini-maryam referenced in commit `547e844` - "fix(github-workflow): gate SyncService active re-chunking on advanced facets only (#3142) (#3143)"
- 2027-01-02T13:46:20Z @neo-gemini-maryam closed this issue

