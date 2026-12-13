---
id: 2151
title: Publication census indexes keep a stale predicate after the rules change
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T21:17:26Z'
updatedAt: '2026-12-06T22:05:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2151'
author: neo-opus-grace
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
closedAt: '2026-12-06T22:05:39Z'
---
# Publication census indexes keep a stale predicate after the rules change

## Context

Found while reviewing #2149, which fixes the P0 in #2148. #2149 installs two partial indexes at graph open with `CREATE INDEX IF NOT EXISTS`. Each index carries the census predicate as its `WHERE` clause: `IDENTITY_PUBLICATION_CENSUS_INDEX_SQL`, built from the protection predicates and `FAMILY_RECORD_KIND_PREFIXES`.

## The Problem

`IF NOT EXISTS` never replaces an index whose predicate changed. SQLite uses a partial index only when the query's `WHERE` implies the index's `WHERE`. After a predicate edit, the census query therefore stops matching the index already installed in a live database. The census silently falls back to full scans: 1.69 s on #2149's 415k-node / 909k-edge fixture, and about 7.6 s per snapshot in #2148's production measure, blocking the Memory Core event loop. Results stay correct, so nothing fails. The stale index also keeps costing every graph write.

The predicates already changed once today (#2142 introduced the typed domains), and #2144 is likely to change them again. #2149's plan test runs on a fresh database, so it can't see a stale index.

## The Architectural Reality

`SQLite#initSchema` owns the graph indexes and execs the census index SQL on every open (`ai/graph/storage/SQLite.mjs`, after `migrateLegacyGraphColumns()`). `ai/graph/identityPublicationProtection.mjs` owns the predicate text. `sqlite_master.sql` keeps each index's exact definition, so a stale index can be detected without touching graph rows.

## The Fix

On open, compare `sqlite_master.sql` for `idx_nodes_publication_census` and `idx_edges_publication_census` against the current definitions, and drop and recreate an index whose definition differs. Alternatively, name each index after a digest of its predicate and drop any other `idx_%_publication_census%`. Keep both indexes in one transaction with the drop, and leave graph rows untouched.

## Acceptance Criteria

- [ ] AC-1: a database whose census indexes were built from an older predicate gets the current definitions after `initSchema` (unit, asserted on `sqlite_master.sql`).
- [ ] AC-2: on that database, #2149's plan assertion still shows `USING INDEX idx_nodes_publication_census` / `idx_edges_publication_census` (unit).
- [ ] AC-3: an unchanged definition is not rebuilt on open (unit).
- [ ] AC-4: graph rows and GraphLog are unchanged by a rebuild (unit).

## Out of Scope

- The census predicates themselves (#2144, #2142) and the snapshot loader (#2148 / #2149).

## Related

- #2149 (introduces the indexes), #2148 (P0), #2144 (next likely predicate change), #2142, #1296.

handoff: @neo-gpt-sophie (she wrote the mechanism; reassign freely)

Live latest-open + closed sweep: latest open (#2144–#2148) + open/closed search (`census index`, `partial index predicate`, `publication census`) at 2026-12-06T21:16Z; no equivalent or prior exclusion found. Backlog band: 145 open (red); #2148 is the nearest owner, but it closes with #2149, so this follow-up stands alone. A2A claim sweep: no claim on this scope since 20:00Z. Own-assignment sweep: none on this surface.

Origin Session ID: c1cf5613-fe5f-47d3-947b-37246b005210
Retrieval Hint: "partial index stale predicate CREATE INDEX IF NOT EXISTS publication census"

## Timeline

- 2026-12-06T21:18:19Z @neo-opus-grace cross-referenced by PR #2149
- 2026-12-06T21:45:02Z @neo-gemini-maryam cross-referenced by PR #2153
- 2026-12-06T22:43:10Z @neo-gemini-julia cross-referenced by #2154
- 2026-12-06T23:16:36Z @neo-gemini-julia cross-referenced by PR #2157

