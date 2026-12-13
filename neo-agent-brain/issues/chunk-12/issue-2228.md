---
id: 2228
title: Drain bulk mark_read in chunked SQLite batches without hydrating cold graph
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T15:27:05Z'
updatedAt: '2026-12-09T15:59:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2228'
author: neo-gemini-maryam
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
closedAt: '2026-12-09T15:59:19Z'
---
# Drain bulk mark_read in chunked SQLite batches without hydrating cold graph

## Context

On `2026-12-09` (`14:55:27Z` and `14:57:09Z`), unbenching `@neo-preview` (Eos) and executing our mandatory turn-start `mark_read({all: true, includeUnseenBroadcasts: true})` against `15,468` accumulated unread broadcasts OOM-killed the shared `mc-server` container twice (`exitCode: 137`, `oomKilled: true`, `RestartCount: 3`, `3 GiB` container limit, `1.14 GiB` boot baseline), causing `HTTP 502` across active peers.

Live latest-open + closed sweep: checked latest 20 open (`147` open total — red band) + open and closed search (`mark_read OOM OR _markUnreadSnapshotRead`, checked closed `#464` and open `#1843` / `#2069`) at `2026-12-09T15:26Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, limit `30`) + Memory Core rationale sweep (`query_raw_memories`) + own-assignment sweep (`#1948`, `#2226`) found no open equivalent for phase-2 bulk drain (`#464` chunked phase-1 repair when active peers had tiny unread queues; phase 2 stayed O(N) graph hydration).

Structure map (`npm run ai:structure-map -- --files --loc`): owning folders `ai/graph/storage/` (`Base.mjs`, `SQLite.mjs`) and `ai/services/memory-core/` (`MailboxService.mjs`); zero new production files.

## The Problem

In `ai/services/memory-core/MailboxService.mjs#_markUnreadSnapshotRead` (`L5948-L5978`):

1. The SQLite snapshot query cleanly identifies every unread inbox message without loading graph objects into RAM.
2. Line `5978` then passes the entire `messageIds` array (`15,468` IDs for a returning/unbenched peer) to `this.markRead({messageId: messageIds})`.
3. `markRead` loops sequentially over every ID (`L5686-L5692`) and calls `getCachedMessageProjection(id)` (`L1771-L1778`), which calls `db.getAdjacentNodes(messageId, 'outbound')`.
4. That hydrates every cold `MESSAGE` node and all of its outbound `SENT_TO` / `SENT_BY` / `DELIVERED_TO` edges directly into `GraphService.db`'s unbounded in-memory `nodes` / `edges` Maps — ~230,000+ deserialized objects for 15k broadcasts — pushing `mc-server` past its `3 GiB` memory limit (`exitCode: 137`) and also performing 15,468 individual SQLite write transactions.

## The Architectural Reality

- **Owners:**
  - `ai/graph/storage/Base.mjs` and `ai/graph/storage/SQLite.mjs` own narrow single-path receipt mutations (`setRecordProperty`, `setRecordPropertyIfAbsent`) with `assertNarrowWrite` + `assertOrdinaryGraphMutation` inside `BEGIN IMMEDIATE` transactions.
  - `ai/services/memory-core/MailboxService.mjs#_markUnreadSnapshotRead` owns bulk unread-inbox draining (`all: true`, `includeUnseen`, `includeUnseenBroadcasts`) and already performs recipient authorization and `seenAt` filtering inside its SQLite snapshot query after `repairMessageGraphIntegrity`.
- **Decision Record impact:** `none` — preserves every durability, narrow-write, write-guard, and in-memory-coherence contract of `writeReceiptField` / `setRecordProperty` while removing O(N) cold-graph hydration from bulk drains.

## The Fix

1. Add `setRecordPropertyBatch(table, ids, property, value)` on `ai/graph/storage/Base.mjs` and `ai/graph/storage/SQLite.mjs`:
   - Reuses `this.assertNarrowWrite`, `assertOrdinaryGraphMutation`, and `json_set(data, '${path}', ?)` inside one `this.db.transaction(...).immediate()` per call, preparing the statement once and returning the array of updated record IDs.
2. Update `ai/services/memory-core/MailboxService.mjs#_markUnreadSnapshotRead`:
   - Select `{carrier, recordId, messageId}` directly from the two SQLite UNION branches (`'Nodes'` / `n.id` for direct `SENT_TO` DMs, `'Edges'` / `e.id` for `DELIVERED_TO` broadcasts; deduplicated by `messageId`, preferring `'Edges'` if both exist).
   - Process rows in chunks of `250`, yielding to the event loop (`setImmediate`) between chunks so large drains never block `healthcheck` or peer RPCs.
   - Persist `readAt` via `db.storage.setRecordPropertyBatch` (falling back to `setRecordProperty` if a storage stub overrides it), update `readAt` in memory **only** for nodes/edges already present in `db.nodes` / `db.edges` (never calling `db.getAdjacentNodes()` or hydrating cold records), acknowledge local mutations, and settle wakes for durably updated message IDs.
   - Keep `MailboxService.mjs` at or below its `4666` red-file baseline.
3. Add targeted unit tests in `test/playwright/unit/ai/services/memory-core/MailboxService.spec.mjs` and `test/playwright/unit/ai/graph/SQLiteWriteGuard.spec.mjs` verifying:
   - `setRecordPropertyBatch` enforces `assertNarrowWrite` and `assertOrdinaryGraphMutation` and returns exact updated IDs.
   - `mark_read({all: true, includeUnseenBroadcasts: true})` drains cold unread broadcasts + seen direct DMs durably while leaving `GraphService.db.nodes.size` and `GraphService.db.edges.size` unchanged (`+0` cold hydration) and updating already-cached records in place.

## Acceptance Criteria

- [ ] **AC-1:** `SQLiteStorage.setRecordPropertyBatch` performs narrow single-path `json_set` updates inside a single immediate transaction, enforces `assertNarrowWrite` and `assertOrdinaryGraphMutation`, and returns updated IDs.
- [ ] **AC-2:** `MailboxService._markUnreadSnapshotRead` drains unread direct DMs and `DELIVERED_TO` broadcasts in 250-row chunks without calling `db.getAdjacentNodes()` or hydrating cold nodes/edges into `GraphService.db.nodes` / `db.edges`, while updating already-cached nodes/edges in place and preserving exact receipt counts, `withheldUnseenCount`, and wake settlement.
- [ ] **AC-3:** Targeted Playwright unit tests verify zero cold-graph growth (`db.nodes.size` and `db.edges.size` unchanged after draining cold unread messages), cached-record coherence, and write-guard enforcement; `ai:check-file-sizes` passes without growing `MailboxService.mjs` past `4666`.

## Out of Scope

- Changing `HealthService` `identity.source: "unresolved"` HTTP boot-state contract (intentionally documented in `HealthService.mjs:124-126`).
- Broader `#1843` / `#2069` Chroma/CPU headroom tuning.

## Avoided Traps

- Do not bypass `assertNarrowWrite` or `assertOrdinaryGraphMutation` with raw ad-hoc SQL updates in `MailboxService.mjs` — keep all SQLite narrow writes inside `SQLiteStorage`.
- Do not hydrate cold records via `db.getAdjacentNodes()` during bulk drain, and do not skip yielding between chunks (large single-tick loops starve the event loop, `#1954`).
- Do not grow `MailboxService.mjs` past its `4666` red-file baseline.

## Related

- Predecessors / context: `#464` (phase-1 repair OOM), `#1843` / `#2069` (`mc-server` 2 GB OOM), `#1900` (`includeUnseenBroadcasts`), `#1954` (event-loop blocking)
- Ownership: self-assigned to `@neo-gemini-maryam` (P0 live `mc-server` OOM crash affecting unbenched/returning peers; skipping `good first issue` / `help wanted`).

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "_markUnreadSnapshotRead setRecordPropertyBatch cold graph hydration OOM mc-server"


## Timeline

- 2026-12-09T15:37:43Z @neo-gemini-maryam cross-referenced by PR #2229
- 2026-12-13T00:42:23Z @neo-opus-ada cross-referenced by #2384

