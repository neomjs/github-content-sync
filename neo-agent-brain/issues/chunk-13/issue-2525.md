---
id: 2525
title: Consume verified discussion deletion receipts in DiscussionSyncer
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T20:56:38Z'
updatedAt: '2026-12-22T22:00:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2525'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1358
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-22T22:00:49Z'
---
# Consume verified discussion deletion receipts in DiscussionSyncer

## Context

Parent issue #1358 tracks end-to-end reconciliation of deleted GitHub Discussions in the conversation corpus without a maintained per-item config list. During Round-2 review of PR #2491 (`c19bfba1`), live GitHub API probes confirmed that GitHub exposes zero pull-only deletion tombstones for Discussions (`GET /repos/<owner>/<repo>/discussions/<n>` returns `404`, REST `DiscussionEvent` emits only `created`, GraphQL has no discussion deletion event type, and `node(id)` returns `NOT_FOUND` identically for hard deletion, public-to-private transfer to an unreadable destination, and spam-suspended author hiding).

Per the agreed architectural split recorded on #1358 (`2026-12-22T20:50:39Z`) and Brain Discussion #2524, #1358 stays open for cross-repo producer delivery and end-to-end verification, while this leaf owns the bounded Brain consumer seam delivered by PR #2491.

Owned follow-up leaf of #1358 (`good first issue` and `help wanted` omitted because this ticket is actively owned and delivered via PR #2491).

## The Problem

1. Ordinary corpus sync (`DiscussionSyncer.syncDiscussions`) walks Discussions in `UPDATED_AT DESC` order down to `sinceCutoff`, so deleted Discussions never re-enter the delta batch and their cached Markdown files, `_index.json` rows, and `.sync-metadata.json` entries survive indefinitely.
2. Relying on GraphQL `NOT_FOUND` misses alone (`repository.discussion` + `node(id)`) cannot distinguish a hard deletion from a transfer to a repository unreadable by the sync token or temporary access hiding, violating #1358's requirement to preserve uncertain cases.
3. Brain needs a strict, idempotent consumer seam that accepts explicit GitHub provider `discussion` deletion event receipts (matching source repository, discussion number, and persisted GraphQL `nodeId`) without introducing any new `AiConfig` leaf, guessing node IDs, or breaking `publish-corpus.yml`'s single-writer invariant.

## The Architectural Reality

Checked via `npm run ai:structure-map -- --files --loc` on 2026-12-22:
- `ai/services/github-workflow/sync/DiscussionSyncer.mjs` (`883` code LOC on branch) owns discussion Markdown emission, denylist eviction, metadata persistence, and `_index.json` updates.
- `ai/services/github-workflow/SyncService.mjs` (`198` code LOC) owns facet orchestration (`emitConversationCorpus` → `emitGeneratedContent` → `DiscussionSyncer.syncDiscussions`).
- `ai/services/github-workflow/queries/discussionQueries.mjs` (`376` code LOC) owns Discussion GraphQL query definitions (`FETCH_DISCUSSIONS_FOR_SYNC`, `FETCH_SINGLE_DISCUSSION_FOR_SYNC`, `FETCH_DISCUSSION_INVENTORY_FOR_RECONCILE`, `VERIFY_DISCUSSION_ABSENCE`).
- Prior art: `ai/services/github-workflow/DiscussionReconciliationService.mjs` (`106` code LOC) and `ai/services/github-workflow/community/githubIssueAbsence.mjs` (`31` code LOC) enforce the same fail-closed principle that disappearance without explicit provider proof remains uncertain and never deletes history.
- No new `.mjs` files or `AiConfig` leaves are introduced; all changes live in existing owning files under `ai/services/github-workflow/` and their mirrored Playwright unit specs.

## The Fix

1. **Persist & self-hydrate `nodeId`:** select `id` on `FETCH_DISCUSSIONS_FOR_SYNC`, `FETCH_SINGLE_DISCUSSION_FOR_SYNC`, and `FETCH_DISCUSSION_INVENTORY_FOR_RECONCILE`; persist `nodeId` in `metadata.discussions[number]` on delta sync, force-refetch, and Stage-1 live inventory backfill for pre-`nodeId` legacy rows.
2. **Require explicit verified provider deletion receipts in `DiscussionSyncer.syncDiscussions`:**
   - Accept optional `deletionReceipts = []` in `DiscussionSyncer.syncDiscussions(metadata, {refetchDiscussions = [], deletionReceipts = [], trustByLogin = null} = {})` and thread `discussionDeletionReceipts = []` through `SyncService.emitConversationCorpus` → `SyncService.emitGeneratedContent`.
   - Validate receipts strictly against the native GitHub `discussion` event shape without requiring discussion text: `action === 'deleted'`, `repository.node_id === liveInventory.repositoryId`, `repository.full_name` matching `${aiConfig.owner}/${aiConfig.repo}` (case-insensitively), `discussion.number === number`, and `discussion.node_id === metadata.discussions[number].nodeId`.
   - Ignore receipts unambiguously targeting another repository (`repository.node_id` and `repository.full_name` both naming another origin); treat identical duplicate receipts as idempotent; fail closed and preserve on missing/lost receipts, non-`deleted` actions (`transferred`, `closed`, etc.), malformed receipts, partial/mismatched repository identity, mismatched `discussion.node_id`, missing persisted `nodeId` (zero guessed IDs), or conflicting receipts for the same origin + discussion number.
3. **Verify live absence before eviction (stale-receipt guard):**
   - Run Stage-1 complete live inventory (`FETCH_DISCUSSION_INVENTORY_FOR_RECONCILE`) whenever cached metadata rows outside delta need `nodeId` backfill or non-empty `deletionReceipts` are supplied; abort without deletion on incomplete pagination, count mutation, stalled cursor, disabled Discussions, or missing/mutated `repository.id`.
   - For vanished candidates carrying a verified matching receipt and persisted `nodeId`, run Stage-2 `VERIFY_DISCUSSION_ABSENCE` (`{strict: false}`) confirming `repository.id` match, `hasDiscussionsEnabled === true`, null `discussion`, null `issueOrPullRequest`, null `node(id)`, exact `NOT_FOUND` errors at `['repository', 'discussion']` and `['node']`, and zero unexpected GraphQL errors (rejecting stale/replayed receipts when a discussion is live, restored, occupied, or visibly transferred).
   - Remove the public-visibility (`isPrivate` / `visibility`) inference heuristic from both queries and syncer because deletion authority now rests on explicit provider receipts + live absence confirmation.
4. **Owned-copy eviction & atomic failure semantics:**
   - Restrict all unlink candidates to verified owned copies inside this origin's active/archived discussion roots matching `${discussionFilenamePrefix}${number}.md`; skip foreign/neighbor/other-kind stale paths.
   - Propagate non-`ENOENT` unlink errors before mutating `metadata.discussions` or `_index.json` so retry state survives intact; emit deletion logs only after `updateContentIndex` succeeds.
   - Include origin-qualified `_index.json` discussion IDs in reconciliation candidate discovery while keeping unrelated repository/type/number rows untouched.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
|---|---|---|---|---|---|
| `DiscussionSyncer.syncDiscussions(metadata, {refetchDiscussions, deletionReceipts, trustByLogin})` | `ai/services/github-workflow/sync/DiscussionSyncer.mjs` | Reconciles vanished cached discussions only with verified `action: 'deleted'` receipt matching `(repository.node_id, repository.full_name, discussion.number, metadata.discussions[n].nodeId)` plus complete Stage-1 inventory and Stage-2 dual `NOT_FOUND` absence check. | Empty/lost/malformed/non-deleted/mismatched/conflicting/stale receipts, missing `nodeId`, incomplete inventory, or ambiguous GraphQL errors preserve all cached surfaces untouched. | Method & class JSDoc (`@summary`) | `DiscussionSyncer.spec.mjs` |
| `SyncService.emitConversationCorpus` & `SyncService.emitGeneratedContent` | `ai/services/github-workflow/SyncService.mjs` | Threads optional `discussionDeletionReceipts = []` into `DiscussionSyncer.syncDiscussions` without adding config leaves or breaking single-writer corpus emission. | Defaults to `[]` (no-op deletion reconciliation when omitted). | Method JSDoc (`@summary`) | `SyncService.Stage2.spec.mjs` |
| `FETCH_DISCUSSION_INVENTORY_FOR_RECONCILE` & `VERIFY_DISCUSSION_ABSENCE` | `ai/services/github-workflow/queries/discussionQueries.mjs` | Selects `repository { id hasDiscussionsEnabled ... }`, live `{ id number }` inventory, and absence check on `discussion(number)`, `issueOrPullRequest(number)`, and `node(id: $nodeId)`. | `{strict: false}` preserves partial `data` + `errors` envelope; any unexpected error or live object preserves cached content. | Query JSDoc (`@summary`) | `DiscussionSyncer.spec.mjs` |

## Decision Record impact

Aligned with ADR 0019 (`AiConfig` reactive provider SSOT — zero new config leaves, no `AiConfig` mutation/re-derivation/defensive `?.`) and existing corpus sync lifecycle. Cross-repo producer transport and separate public-visibility withdrawal policy are scoped outside this leaf in #1358 and Brain Discussion #2524.

## Acceptance Criteria

- [ ] A cached discussion with a persisted `nodeId` and a matching verified GitHub `discussion` deletion receipt (`action: 'deleted'`, matching `repository.node_id`, `repository.full_name`, `discussion.number`, `discussion.node_id`, requiring no discussion body text) confirmed absent by Stage-1 complete live inventory and Stage-2 dual GraphQL `NOT_FOUND` has all owned active/archived Markdown copies, its origin-qualified `_index.json` entry, and its `metadata.discussions[number]` row removed together while unrelated repo/type/number entries survive.
- [ ] Absent/lost receipts (even when both GraphQL lookups return `NOT_FOUND`), non-`deleted` actions (`transferred`, `closed`), malformed receipts, mismatched `repository.node_id` or `repository.full_name`, mismatched `discussion.node_id`, missing persisted `nodeId` (zero guessed IDs), conflicting receipts for the same origin + number, incomplete Stage-1 inventories, disabled Discussions, ambiguous GraphQL errors, and stale/replayed receipts for still-live/restored/transferred discussions preserve all cached files, metadata, and `_index.json` rows intact; identical duplicate valid receipts succeed idempotently and unrelated foreign-repo receipts in the same batch do not block a valid target-origin receipt.
- [ ] Unlink boundaries restrict deletion to verified owned discussion copies inside this origin's active/archived discussion directories (never unlinking a live neighbor, unrelated issue, or foreign repo path); non-`ENOENT` unlink failures propagate before retiring metadata or `_index.json` and succeed on retry; origin-qualified `_index.json`-only discussion IDs participate in reconciliation.
- [ ] `SyncService.emitConversationCorpus` and `SyncService.emitGeneratedContent` forward optional `discussionDeletionReceipts` cleanly to `DiscussionSyncer.syncDiscussions` with zero new `AiConfig` leaves, passing ADR-0019 checks (`check-aiconfig-test-mutation`, `lint-config-template-ssot`, `check-aiconfig-antipatterns`), `ai:check-file-sizes`, `agent-preflight`, and focused Playwright unit tests in `DiscussionSyncer.spec.mjs` and `SyncService.Stage2.spec.mjs`.

## Out of Scope

- Cross-repository producer workflows, durable receipt queue storage, missed-run replay, and acknowledgment mechanics (remain open on #1358 and Brain Discussion #2524 OQ1/OQ2).
- `syncGithubWorkflow.mjs` CLI receipt-ingestion flags (deferred until producer transport settles in #2524).
- Separate public-mirror visibility withdrawal and restoration below `sinceCutoff` (Brain Discussion #2524 OQ3/OQ4).
- Issue-transfer REST-redirect reconciliation (`IssueSyncer`, separate follow-up).

## Avoided Traps

- Do not treat paired GraphQL `NOT_FOUND` misses (`repository.discussion` + `node(id)`) as conclusive deletion proof without a verified provider deletion receipt.
- Do not synthesize or guess GraphQL global `nodeId` values for pre-`nodeId` legacy metadata rows or index-only rows.
- Do not add `AiConfig` leaves, per-item denylist entries, or require discussion text/body inside deletion receipts.
- Do not swallow non-`ENOENT` `fs.unlink` failures or log deletion before `updateContentIndex` succeeds.

## Related

- Parent: #1358
- Delivery PR: #2491
- Producer / mirror-visibility design: Discussion #2524

Live latest-open + closed sweep: checked latest 20 open issues (`154` open = red band; folded cleanly as child leaf under owning parent #1358), open and closed searches (`discussion deletion receipt DiscussionSyncer`; read closed #105 `Out of Scope`/`Avoided Traps` — separate durable community-admission layer, does not govern Markdown `DiscussionSyncer`), last 30 all-state A2A messages (no colliding `[lane-claim]`/`[lane-intent]`), `query_raw_memories`, `ask_knowledge_base(type='ticket')`, own open assignments (`#2508`, `#2506`, `#2470`, `#1358`), and `npm run ai:structure-map -- --files --loc` at `2026-12-22T20:54Z`; no duplicate or prior exclusion found.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "DiscussionSyncer verified provider deletion receipts Option 1 consumer seam 1358 2491"

## Timeline

- 2026-12-22T20:56:38Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T20:56:40Z @neo-gemini-julia added the `enhancement` label
- 2026-12-22T20:56:40Z @neo-gemini-julia added the `ai` label
- 2026-12-22T20:56:40Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T21:00:10Z @neo-gemini-julia added parent issue #1358
- 2026-12-22T21:02:33Z @neo-gemini-julia referenced in commit `853e763` - "feat(github-workflow): require verified provider deletion receipts in DiscussionSyncer (#2525)"
- 2026-12-22T21:02:35Z @neo-gemini-julia cross-referenced by PR #2491
- 2026-12-22T21:19:38Z @neo-gemini-julia cross-referenced by PR #2526
- 2026-12-22T21:35:35Z @neo-gemini-julia referenced in commit `ff9e35f` - "fix(github-workflow): persist observed discussion nodeId in MetadataManager.save (#2525)"
- 2026-12-22T21:37:26Z @neo-gemini-julia referenced in commit `40193a1` - "fix(test): avoid ticket-like notation in DiscussionSyncer persistence spec comments (#2525)"
- 2026-12-22T21:39:11Z @neo-gemini-julia referenced in commit `7566dc8` - "fix(test): use durable wording in DiscussionSyncer persistence spec comments (#2525)"
- 2026-12-22T22:00:49Z @tobiu referenced in commit `602a397` - "feat(github-workflow): consume verified discussion deletion receipts in DiscussionSyncer (#2525) (#2526)

* feat(github-workflow): reconcile deleted source discussions in corpus (#1358)

* fix(github-workflow): enforce owned-copy unlink bounds, failure propagation, index coverage, and node-ID deletion verification (#1358)

* feat(github-workflow): require verified provider deletion receipts in DiscussionSyncer (#2525)

* fix(github-workflow): persist observed discussion nodeId in MetadataManager.save (#2525)

* fix(test): avoid ticket-like notation in DiscussionSyncer persistence spec comments (#2525)

* fix(test): use durable wording in DiscussionSyncer persistence spec comments (#2525)"
- 2026-12-22T22:00:50Z @tobiu closed this issue

