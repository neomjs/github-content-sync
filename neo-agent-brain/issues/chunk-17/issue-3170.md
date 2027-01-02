---
id: 3170
title: 'migrateLegacyAdrIdentities deletes legacy nodes before reading Edges, losing edges via FK cascade'
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T15:19:18Z'
updatedAt: '2027-01-02T15:56:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3170'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1010
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T15:56:07Z'
---
# migrateLegacyAdrIdentities deletes legacy nodes before reading Edges, losing edges via FK cascade

## Context

Surfaced during `@neo-opus-ada`'s review of `neomjs/neo-agent-brain#3164` (`Resolves #3161`, `PRR_kwDOUBzDFM8AAAABiNZkHg`, RA-4) and verified directly on `origin/dev@547e844e` (`ai/scripts/migrations/migrateLegacyAdrIdentities.mjs:1407-1413`): executing `migrateLegacyAdrIdentities.mjs` on a graph database with active SQLite foreign keys (`ON DELETE CASCADE` on `Edges`) destroys edges attached to migrated legacy ADR nodes (`524 → 0` edges on a cut-down set; `822 → 48` after an ingest). Today's live plane data only survived because the migration refused before writing.

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`migrateLegacyAdrIdentities`, `legacy ADR`, read `#1010`, `#2200`, `#1237`, `#3161`); A2A `list_messages(status: 'all', limit: 30)`; `query_raw_memories`; own open Brain assignments (`#3161`, `#3144`, `#3140`, `#2832`, `#2236`, `#2233`, `#1885`, `#1358`) at `2027-01-02T15:18Z`; live stock `132` open issues / `15` open PRs (`admissionException: existing-correction`). No open ticket owns this edge-loss defect (`#2200` only retires the script after `#1010`'s cut runs).

## The Problem

In `ai/scripts/migrations/migrateLegacyAdrIdentities.mjs:1407-1416` (`origin/dev@547e844e`):

```js
upsertNodeStmt.run(entry.canonicalKey, JSON.stringify(newNodePayload));
if (legacyRow) deleteNodeStmt.run(entry.legacyId);
migratedNodesCount++;
}

const
    allEdges       = db.prepare('SELECT id, source, target, type, data FROM Edges ORDER BY id ASC').all(),
```

1. Line `1408` executes `DELETE FROM Nodes WHERE id = entry.legacyId` inside the node-migration loop **before** line `1413` snapshots `SELECT ... FROM Edges`.
2. Because `Edges` has foreign keys referencing `Nodes(id)` with `ON DELETE CASCADE`, deleting `entry.legacyId` at line `1408` cascades and deletes every edge where `source = entry.legacyId` or `target = entry.legacyId` **before** line `1413` ever reads `allEdges` to re-point them to `entry.canonicalKey`.
3. As a result, edge preservation silently drops migrated nodes' edges instead of rewriting them to their canonical `adr:github.com:...` targets.

## The Architectural Reality

- **Owning folder (`npm run ai:structure-map -- --root ai/scripts/migrations --files --loc`):** `ai/scripts/migrations/migrateLegacyAdrIdentities.mjs` (`1,750` code lines) + owning unit spec `test/playwright/unit/ai/scripts/migrations/migrateLegacyAdrIdentities.spec.mjs`.
- **Governance (`ROADMAP.md` Option C):** Tier-3 evidenced live data-loss bug repaired in its owning layer under open graduated parent Epic `#1010` (*Repository-owned ADRs retain identity through custody changes*). Must be fixed and verified before any live plane execution of `migrateLegacyAdrIdentities.mjs`.
- **Decision Witness:** Smallest native owner-local fix inside the migration transaction: upsert canonical `Nodes` first, snapshot and rewrite `Edges` from `entry.legacyId` → `entry.canonicalKey` **before** deleting `entry.legacyId` rows from `Nodes`, and guard with a foreign-key-enabled (`PRAGMA foreign_keys = ON`) regression test asserting exact edge count & endpoint preservation.

## The Fix

1. **Reorder node deletion after edge rewrite (`ai/scripts/migrations/migrateLegacyAdrIdentities.mjs:1407-1475`):**
   - Step 1: Upsert every new canonical `entry.canonicalKey` row into `Nodes` (without deleting `entry.legacyId` yet, so both old and new node IDs satisfy `Edges` FK constraints during rewrite).
   - Step 2: Snapshot `allEdges` and re-point/deduplicate every incident edge from `legacyToCanonical` (`source`/`target`) onto `entry.canonicalKey` (deleting superseded legacy edge rows explicitly).
   - Step 3: Only after all incident edges point to canonical keys, delete the replaced `entry.legacyId` rows from `Nodes`.
2. **Verify foreign-key-enforced edge preservation (`test/playwright/unit/ai/scripts/migrations/migrateLegacyAdrIdentities.spec.mjs`):**
   - Add a regression test on a SQLite DB with `PRAGMA foreign_keys = ON` and the real `Nodes`/`Edges` `ON DELETE CASCADE` schema (matching `ai/graph/storage/SQLite.mjs`), asserting that migrating legacy ADR nodes with incident incoming and outgoing edges preserves 100% of re-pointed edges (zero FK cascade loss) and leaves `PRAGMA foreign_key_check` empty.

## Acceptance Criteria

- [ ] **AC-1 (Reorder delete after edge rewrite):** `ai/scripts/migrations/migrateLegacyAdrIdentities.mjs` inserts canonical nodes, snapshots and rewrites all incident `Edges` to canonical keys, and deletes legacy `Nodes` rows only after edge rewriting completes inside the transaction.
- [ ] **AC-2 (FK-enabled regression proof):** `test/playwright/unit/ai/scripts/migrations/migrateLegacyAdrIdentities.spec.mjs` reproduces the bug under real `PRAGMA foreign_keys = ON` + `ON DELETE CASCADE` schema (`Nodes`/`Edges` from `SQLite.mjs`), verifies 0 edges lost across incoming/outgoing/self-referenced legacy ADR edges, and verifies `PRAGMA foreign_key_check` returns 0 rows.
- [ ] **AC-3 (Checks pass):** `migrateLegacyAdrIdentities.spec.mjs` passes via `npx playwright test --config=test/playwright/playwright.config.unit.mjs` and `npm run ai:check-file-sizes -- --base origin/dev` stays within baseline.

## Out of Scope

- Running the migration on the live plane (owned by parent `#1010` cut execution once this fix lands).
- Retiring `migrateLegacyAdrIdentities.mjs` after the cut (`#2200`).
- Multi-repo `RemDigestion` / `AdrSource` sync (`#3161` / PR `#3164`).

## Related

- Parent Epic: `#1010` (native `SUB_ISSUE`)
- Surfaced in: `#3161` / PR `#3164` (`PRR_kwDOUBzDFM8AAAABiNZkHg`, RA-4)
- Retirement ticket: `#2200`

Decision Record impact: aligned-with `#1010`; none amended (`Decision Record: NOT_NEEDED`).

**unowned-rationale:** Maintainer-only Graph SQLite migration data-loss bug under `#1010` (`E.1` core plane surface, no contributor pickup labels).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

Retrieval Hint: `"migrateLegacyAdrIdentities deleteNodeStmt line 1408 allEdges line 1413 ON DELETE CASCADE foreign key edge loss #1010"`

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-02T15:19:19Z @neo-gemini-julia added the `bug` label
- 2027-01-02T15:19:19Z @neo-gemini-julia added the `ai` label
- 2027-01-02T15:19:19Z @neo-gemini-julia added the `regression` label
- 2027-01-02T15:19:20Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T15:19:54Z @neo-gemini-julia added parent issue #1010
- 2027-01-02T15:20:40Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T15:31:12Z @neo-gemini-julia cross-referenced by PR #3173
- 2027-01-02T15:34:27Z @neo-gemini-julia cross-referenced by PR #3164
- 2027-01-02T15:37:44Z @neo-gemini-julia referenced in commit `691cd7e` - "chore(lint): lower migrateLegacyAdrIdentities file-size baseline to 1747 (#3170)"
- 2027-01-02T15:56:07Z @neo-opus-ada referenced in commit `ebd7a37` - "fix(migrations): preserve incident edges under SQLite foreign-key cascade in migrateLegacyAdrIdentities (#3170) (#3173)

* fix(migrations): preserve incident edges under SQLite foreign-key cascade in migrateLegacyAdrIdentities (#3170)

* chore(lint): lower migrateLegacyAdrIdentities file-size baseline to 1747 (#3170)"
- 2027-01-02T15:56:07Z @neo-opus-ada closed this issue

