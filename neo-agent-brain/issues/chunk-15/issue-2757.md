---
id: 2757
title: Consolidate shared corpus helpers across GitHub syncers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:43:09Z'
updatedAt: '2026-12-26T19:03:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2757'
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
closedAt: '2026-12-26T19:03:28Z'
---
# Consolidate shared corpus helpers across GitHub syncers

Owned Brain Baseline v1 Criterion-2 subtractive consolidation (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately self-assigned and executed).

## Context
`ai/services/github-workflow/sync/DiscussionSyncer.mjs` stands at `964c` (`1,496t`) — only `36c` below the `1,000c` file-size ceiling — alongside siblings `IssueSyncer.mjs` (`813c / 1,320t`) and `PullRequestSyncer.mjs` (`644c / 1,143t`) (`2,421c / 3,959t` combined). All three duplicate content hashing, archive path resolution, release-date & milestone bucket routing, bucket-plan finalization, canonical content-path assembly, and corpus-to-`_index.json` reconciliation.

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`DiscussionSyncer OR IssueSyncer OR PullRequestSyncer OR syncCorpusHelpers`) and all 14 open PR file lists at `2026-12-26T17:40Z`; zero open PRs or equivalent refactoring tickets touch these three files (`#1358` and `#2529` track deleted-conversation reconciliation/receipt emission, disjoint from this behavior-preserving extraction).
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:40Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `DiscussionSyncer IssueSyncer PullRequestSyncer` via `query_raw_memories` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/github-workflow/sync --files --loc` (`DiscussionSyncer.mjs`: `964c`, `IssueSyncer.mjs`: `813c`, `PullRequestSyncer.mjs`: `644c`, `MetadataManager.mjs`: `173c`, `ReleaseNotesSyncer.mjs`: `208c`, `verifyFrontmatterIntegrity.mjs`: `38c`).

## The Problem
Five verified zero-divergence clusters inflate the three syncers by `~220c–265c` net:
1. **Shared primitives (~`-22c`):** `calculateContentHash`, `resolveSyncPath`, `relativeSyncPath`, `projectSyncAuthoredNode`, `isDenylistedItem` (+ drops 3 redundant `crypto` imports).
2. **Release-date & opt-in milestone archive-bucket version derivation (~`-39c`):** `deriveClosedAtVersion` (accepting `pr.mergedAt || pr.closedAt` for PRs) and `deriveMilestoneVersion(item, corpusSubdir)` (`'issues'` vs `'pulls'`, preserving `routeByMilestone`, `semver.valid(semver.clean(title))`, `versionDirectoryPrefix`, and `existsSync(archiveDir)` uncut-bucket guard).
3. **Bucket-plan finalization (~`-75c`):** `finalizeBucketPlans` — classification stays per-syncer (`IssueSyncer`'s `oldVersion`/`droppedLabels`/`#warnedAnomalies`, `PullRequestSyncer`'s `CLOSED|MERGED`, `DiscussionSyncer`'s `closed/closedAt`), while post-classification `classified` tracking, marooned on-disk `inventory` seeding, numeric sorting, and `{version, itemCount, itemIndex}` plan construction consolidate cleanly.
4. **Canonical `contentPath` builder + single `pullFilenamePrefix` reader (~`-32c`):** unifies active vs chunked archive path assembly across all three syncers and collapses 7 duplicate `pullFilenamePrefix` reads in `PullRequestSyncer.mjs` (`L289, 417, 641, 796, 930, 965, 1067`) into one helper.
5. **Corpus-to-`_index.json` reconciliation (~`-82c`):** `reconcileCorpusIndex` unifying `IssueSyncer:1228-1316` and `PullRequestSyncer:960-1033` while explicitly parameterizing both verified semantic divergences:
   - `ambiguousPolicy`: `'preserve-matching'` for `IssueSyncer` (retains/updates a matching `previous.path` copy) vs `'remove-all'` + `warnAmbiguous` for `PullRequestSyncer`.
   - `compareBucket`: `true` for `IssueSyncer` vs `false` for `PullRequestSyncer`.

## The Architectural Reality
- **Pre-Flight (structural fast-path):** authoring `ai/services/github-workflow/sync/syncCorpusHelpers.mjs` matches the sibling helper pattern of `ai/services/github-workflow/sync/verifyFrontmatterIntegrity.mjs` in `ai/services/github-workflow/sync/`; sibling-file-lift applies; no novel directory choice.
- **ADR-0019 compliance (read `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`):**
  - `syncCorpusHelpers.mjs` imports `aiConfig` from `'../../../mcp/server/github-workflow/config.mjs'` and reads resolved leaves at invocation time only (zero module-scope captures B2, zero config exports B1, zero `?.` B3, zero pass-through `*Config` args B5).
  - Clean live ADR-0019 B3/hidden-default debt: `configBase.mjs` declares `productNameDenylist: leaf([])` (`L183`) and `pullRequest.defaults.limit: leaf(30)` (`L299`), so remove redundant `|| []` (3 sites) and `|| 30` (`PullRequestSyncer:605`).
  - **CRITICAL TRAP (`pullFilenamePrefix`):** `configBase.mjs` does **NOT** declare `pullFilenamePrefix`, and `test/playwright/unit/ai/mcp/server/github-workflow/ConfigCompleteness.spec.mjs:78-96` regex-scans `IssueSyncer.mjs`, `PullRequestSyncer.mjs`, and `DiscussionSyncer.mjs` for `/issueSyncConfig\.([a-zA-Z0-9_]+)/g` and fails if any matched key is absent from `config.issueSync`. Do NOT rewrite `pullFilenamePrefix` as `issueSyncConfig.pullFilenamePrefix` or drop its `'pr-'` fallback without adding a leaf — isolate the read in one helper (`getPullFilenamePrefix()`) cleanly without triggering `ConfigCompleteness.spec.mjs` or `check-aiconfig-antipatterns.mjs`.

## The Fix
1. Extract the 5 shared sync clusters into `ai/services/github-workflow/sync/syncCorpusHelpers.mjs` (`~165c` honest vertical formatting, full `@summary`/`@param`/`@returns` JSDoc, zero `#private` methods).
2. Refactor `DiscussionSyncer.mjs` (`964c -> <= 880c`), `IssueSyncer.mjs` (`813c -> <= 710c`), and `PullRequestSyncer.mjs` (`644c -> <= 550c`) to delegate to `syncCorpusHelpers.mjs`, achieving combined code LOC `<= 2,200c` (`>= 220c` deleted, net `<= 0` total LOC across all 4 files).
3. Prove behavior parity via an uncommitted old-vs-new differential harness (0 diffs across helper & syncer scenarios including ambiguous-copy reconciliation, marooned-inventory seeding, and milestone routing + 3/3 planted mistakes caught: `M1` forcing `'remove-all'` on `IssueSyncer`, `M2` dropping `classified.has(id)` guard in `finalizeBucketPlans`, `M3` hardcoding `'issues'` or dropping `existsSync(archiveDir)` in `deriveMilestoneVersion`) and summarize in 3 lines in the PR body.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot` (ADR-0019).

## Acceptance Criteria
- [ ] AC-1: `ai/services/github-workflow/sync/syncCorpusHelpers.mjs` consolidates the 5 shared sync clusters with full JSDoc, zero `#private` methods, zero horizontal line-packing, and strict ADR-0019 leaf-at-use-site discipline (preserving `IssueSyncer` vs `PullRequestSyncer` `ambiguousPolicy` and `compareBucket` semantics).
- [ ] AC-2: `DiscussionSyncer.mjs` (`<= 880c`), `IssueSyncer.mjs` (`<= 710c`), and `PullRequestSyncer.mjs` (`<= 550c`) consume `syncCorpusHelpers.mjs` with combined 4-file code LOC `<= 2,200c` (`>= 220c` deleted) and net `<= 0` total LOC.
- [ ] AC-3: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `lint-script-plane.mjs`, `ai:check-undeclared-names`, `agent-preflight --no-fix`), all 6 owning Playwright unit specs (`DiscussionSyncer`, `IssueSyncer`, `PullRequestSyncer`, `SyncService.RechunkOrdering`, `SyncService.Stage2`, `ConfigCompleteness`), and old-vs-new differential harness (`0` diffs + `3/3` planted mistakes) pass.

## Out of Scope
- Changing deleted-conversation reconciliation/receipt behavior (`#1358`, `#2529`) or adding new `configBase.mjs` leaves.
- Modifying `MetadataManager.mjs`, `ReleaseNotesSyncer.mjs`, or `verifyFrontmatterIntegrity.mjs`.

## Related
- Related: `#212` (Brain Baseline v1 domain-slice consolidation)

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "Brain syncCorpusHelpers DiscussionSyncer IssueSyncer PullRequestSyncer reconcileCorpusIndex finalizeBucketPlans"

## Timeline

- 2026-12-26T17:43:10Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:43:10Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:43:10Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:43:36Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T18:37:59Z @neo-gemini-julia cross-referenced by PR #2767
- 2026-12-26T20:07:50Z @neo-gemini-julia cross-referenced by #2800

