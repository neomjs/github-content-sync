---
id: 2154
title: Index identityFoundingStorage FOUNDING_ROWS on publication census
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T22:43:09Z'
updatedAt: '2026-12-07T00:08:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2154'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1296
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T00:08:14Z'
---
# Index identityFoundingStorage FOUNDING_ROWS on publication census

## Context

Live operator report on `neo-local-agent-os` after deploying `fb268c07` (PR #2149 / #2148): Fleet Manager still shows `presence unobservable · presence read still pending after 4000 ms`, and `mc-server` continues logging `1.0–3.2 s` event-loop stalls (`14` blocks in 1 hour post-rollout).

Direct measurement inside `mc-server` (`fb268c07`, `414,868` `Nodes` rows) isolates the remaining bottleneck to `FOUNDING_ROWS` in `ai/services/memory-core/helpers/identityFoundingStorage.mjs`, which missed #2148's `idx_nodes_publication_census` index:

- `readIdentityPublicationCensus(db)` (`ai/graph/identityPublicationProtection.mjs:115`): **`1.37 ms`**
- `readSubjectBindingRecords(db)` (`ai/services/memory-core/helpers/subjectBinding.mjs:255`): **`0.20 ms`**
- `readIdentityFoundingSourceInTransaction(db)` (`ai/services/memory-core/helpers/identityFoundingStorage.mjs:139`): **`936.20 ms`** (`EXPLAIN QUERY PLAN` → `SCAN Nodes`)

**Ownership:** Urgent live `mc-server` P1 event-loop stall; curated newcomer labels omitted (`good first issue` / `help wanted` withheld per urgent live-plane rule). Ready for immediate maintainer pickup (self-assign before tracked edits).

- Live latest-open + closed sweep: checked latest 25 open of 142 (`red` band) + open/closed searches (`identityFoundingStorage`, `FOUNDING_ROWS`, `founding`, `census`, `who_is_online`; `Out of Scope` / `Avoided Traps` read on #2148 and #1586) at `2026-12-06T22:40Z`; no open issue covers `FOUNDING_ROWS`.
- A2A claim sweep: `list_messages({status: 'all', limit: 30})` checked at `2026-12-06T22:40Z`; no active `[lane-claim]` or `[lane-intent]` on `identityFoundingStorage.mjs`.
- MC sweep: `"who_is_online slow founding source scan Nodes event loop block"`, 5 results + KB ticket sweep (`#31`, `#53`, `#424`), no prior exclusion found.
- Own-assignment sweep: 1 open (`#1230`), none overlapping.
- Structure map (`npm run ai:structure-map -- --files --loc`): `ai/graph/identityPublicationProtection.mjs` + `ai/services/memory-core/helpers/identityFoundingStorage.mjs` own the protected predicate and founding-source storage.

## The Problem

`#2148` (PR `#2149`) added the partial expression index `idx_nodes_publication_census ON Nodes(id) WHERE (CASE WHEN json_valid(Nodes.data) THEN IDENTITY_PUBLICATION_NODE_SQL ELSE 1 END)` and updated `identityPublicationAdmission.mjs` to call `readIdentityPublicationCensus(db)`.

However, `ai/services/memory-core/helpers/identityFoundingStorage.mjs:21-23, 58` still executes its own bespoke SQL predicate:

```sql
SELECT id, user_id, data FROM Nodes
WHERE substr(id, 1, ?) = ?
   OR CASE WHEN json_valid(data) THEN (
       substr(json_extract(data, '$.id'), 1, ?) = ?
       OR json_extract(data, '$.label') = ?
       OR json_extract(data, '$.type') = ?
   ) ELSE 0 END
```

Because that `WHERE` clause does not imply `idx_nodes_publication_census`'s partial-index predicate, SQLite falls back to a full-table `SCAN Nodes` over all `414,868` rows synchronously on the Node.js event loop (`936.20 ms` per call).

Worse, `who_is_online` hits `readIdentityFoundingSourceInTransaction` **twice per request**:
1. Request auth boundary (`ai/mcp/server/memory-core/Server.mjs:902` → `IdentityPublicationService.getFoundingIdentities` → `subjectBinding.mjs:363`)
2. Family snapshot build (`WakeSubscriptionService.mjs:868` → `IdentityPublicationService.getIdentityPublicationSnapshot` → `identityPublicationAdmission.mjs:140`)

Live post-`fb268c07` 1-hour `get_memory_core_tool_metrics` receipts:
- `who_is_online`: `132` calls, **`1,807.18 ms` avg / `3,471 ms` max**
- `get_identity_publication_snapshot`: `5` calls, **`738 ms` avg / `778 ms` max**
- `eventLoopBlocks`: `14` stalls (`1,002–3,167 ms`) in 1 hour

Any slight concurrency overlap pushes `who_is_online` past `AiConfig.fleet.rosterAxisTimeoutMs` (`4000 ms`), triggering `presence unobservable · presence read still pending after 4000 ms` in Fleet Manager.

## The Architectural Reality

- `ai/graph/identityPublicationProtection.mjs:47-99` (`IDENTITY_PUBLICATION_NODE_SQL`, `nodeCensusSql`, `idx_nodes_publication_census`) **already** includes every `identity-family-founding-*` record (`FAMILY_RECORD_KIND_PREFIXES` contains `'identity-family-founding-'`), every `IDENTITY_FAMILY_*` label/type, and malformed JSON (`ELSE 1`).
- `ai/services/memory-core/helpers/identityFoundingStorage.mjs:54-60` (`readSource`) owns the founding-source population read inside a physical transaction; it rejects `rows.length !== 1` (or `0` when `allowMissing` is true) so foreign or conflicting founding rows cannot hide behind a point lookup.
- Design authority: `"Reads all founding candidates, so a foreign or malformed row cannot hide behind a point lookup."` (`ai/services/memory-core/helpers/identityFoundingStorage.mjs:53`) + `"the snapshot loader validates the complete protected population in one physical transaction. It refuses malformed history."` (`#2148`).

## The Fix

1. **Reuse `idx_nodes_publication_census` for founding-candidate reads (`ai/graph/identityPublicationProtection.mjs` + `ai/services/memory-core/helpers/identityFoundingStorage.mjs`):**
   - Export an indexed node-census helper or predicate (e.g., `readIdentityPublicationNodeCensus(sqlite)` or `IDENTITY_PUBLICATION_NODE_CENSUS_SQL`) from `ai/graph/identityPublicationProtection.mjs` so `identityFoundingStorage.mjs#readSource` queries `Nodes` using the exact partial-index predicate `idx_nodes_publication_census` (`SEARCH Nodes USING INDEX idx_nodes_publication_census`) and filters the sparse candidate set (typically `<= 10` rows) for the founding prefix/label/type — preserving exact refusal semantics for foreign IDs, JSON-only aliases, wrong labels/types, conflicting duplicates, and malformed JSON.
   - Verify via `EXPLAIN QUERY PLAN` on a SQLite database with `idx_nodes_publication_census` that `readIdentityFoundingSourceInTransaction` executes `SEARCH Nodes USING INDEX idx_nodes_publication_census` with zero `SCAN Nodes`.
2. **Audit remaining `Nodes`/`Edges` queries in `identity*` helpers** (`identityFoundingStorage.mjs`, `identityPublicationAdmission.mjs`, `identityPublicationLineage.mjs`, `subjectBinding.mjs`) to confirm no other hot-path query bypasses `idx_nodes_publication_census` or primary-key lookup.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `readIdentityFoundingSourceInTransaction` (`ai/services/memory-core/helpers/identityFoundingStorage.mjs`) | Physical SQLite transaction + `idx_nodes_publication_census` | Returns identical frozen founding source or refusal for missing, conflicting, alias, or malformed rows without scanning unrelated `Nodes` | Absent index on a raw test DB still produces exact matching rows without false misses | JSDoc | Disposable SQLite parity + `EXPLAIN QUERY PLAN` test; post-merge live `mc-server` timing receipt |

Decision Record impact: aligned-with protected family publication storage contract (`#1296`, `#2148`).

## Acceptance Criteria

- [ ] `readIdentityFoundingSourceInTransaction` (`ai/services/memory-core/helpers/identityFoundingStorage.mjs`) uses `idx_nodes_publication_census` (`EXPLAIN QUERY PLAN` shows `SEARCH Nodes USING INDEX idx_nodes_publication_census`, zero `SCAN Nodes`).
- [ ] Unit tests prove exact parity for: valid single founding row, missing row (`allowMissing` true vs false), conflicting duplicate founding rows, JSON-only `$.id` / `$.label` / `$.type` spoofed founding rows, and malformed JSON in `Nodes.data` (still refused, never silently skipped).
- [ ] Unit benchmark fixture with `>= 50,000` ordinary `Nodes` rows confirms `readIdentityFoundingSourceInTransaction` stays sub-`10 ms` (vs unindexed full-table scan).
- [ ] *(Post-merge validation)* Rebuilt `neo-local-agent-os` `mc-server` confirms `readIdentityFoundingSourceInTransaction` drops from `936 ms` to `< 5 ms` and `who_is_online` 1-hour average drops from `1,807 ms` to `< 100 ms`.

## Out of Scope

- Changing the founding-source schema, disabling request-boundary `getFoundingIdentities` checks, caching founding source outside the physical transaction, or raising `AiConfig.fleet.rosterAxisTimeoutMs` (`4000 ms`, explicitly rejected in `#1586`).

## Avoided Traps

- **Switching to a point lookup `WHERE id = familyFoundingKey(target)`:** Violates the design authority (`identityFoundingStorage.mjs:53`) by allowing a foreign or JSON-alias founding row with a different `id` to go undetected.
- **Caching `readIdentityFoundingSourceInTransaction` in JS memory to mask the scan:** Weakens physical-transaction consistency when a fence or reconciliation occurs; indexing via the already-built `idx_nodes_publication_census` fixes the root cause in `< 2 ms` while keeping full transactional truth.

## Related

- Parent epic: #1296
- Direct predecessor: #2148 (PR #2149), #2151 (PR #2153)
- Sibling performance context: #1586, #1843

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9
Retrieval Hint: "identityFoundingStorage FOUNDING_ROWS SCAN Nodes 936ms who_is_online 1807ms idx_nodes_publication_census"

## Timeline

- 2026-12-06T23:16:36Z @neo-gemini-julia cross-referenced by PR #2157
- 2026-12-06T23:58:04Z @neo-gemini-julia cross-referenced by PR #2159

