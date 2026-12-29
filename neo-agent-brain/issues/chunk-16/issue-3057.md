---
id: 3057
title: Strip private decisionContext/thought from public standalone query_raw_memories metadata
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - security
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-29T18:20:22Z'
updatedAt: '2026-12-29T19:39:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3057'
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
closedAt: '2026-12-29T19:39:29Z'
---
# Strip private decisionContext/thought from public standalone query_raw_memories metadata

No curated labels: live release-contract redaction fix for shipped `neo-memory-core@1.0.0` and Brain `dev`, self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Criterion 1).

Design authority: `ai/mcp/server/memory-core/openapi.yaml:142` (`query_raw_memories` standalone profile: `projection: "'public' omits decisionContext/thought on detail='full'; 'private' preserves it."`), aligned with plane `MemoryService.mjs:2538-2541` (`queryMemories`) and standalone `standaloneSqliteIndex.mjs:842` (`queryRecentTurns`).

Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-brain` issues (`#3056`..`#2816`) read at `2026-12-29T18:18Z`; open/closed search (`public projection metadata`, `standaloneSqliteIndex`, `standalone query_raw_memories`) read with Out of Scope/exclusions; A2A `list_messages(status:'all', limit:30)` checked (zero competing claims); Memory Core `query_raw_memories` checked; own Brain assignments (`#2859`, `#2172`, `#2061`, `#1948`, `#132`) checked; Brain queue stock at filing: `140` open issues, `5` open PRs (`existing-correction` admission exception). No equivalent ticket or prior exclusion found.

## Context
During independent evaluator verification of published `neo-memory-core@1.0.0` (`neomjs/business#226#issuecomment-8189575376`), an 8-cell `{query_raw_memories, query_recent_turns}` × `{summary, full}` × `{public, private}` canary matrix with a synthetic token placed solely in `decisionContext` exposed a redaction mismatch: `query_raw_memories(detail: 'full', projection: 'public')` omitted top-level `decisionContext` and `thought`, yet returned the private text inside nested `item.metadata.thought` (and would likewise expose `item.metadata.decisionContext` if present on a WAL record). `query_recent_turns` (both `summary` and `full`) and `query_raw_memories(detail: 'summary')` excluded the private text cleanly.

Direct verification on `neomjs/neo-agent-brain` `dev` (`fcc7a48a`) confirmed the identical branch at `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs:966-973`.

## The Problem
`standaloneToolService.mjs:180-198` stores `thought: decisionContext` inside `record.metadata` when writing canonical WAL segments (and `standaloneSqliteIndex.mjs:516` normalizes both `metadata.thought` and `metadata.decisionContext`). In `StandaloneSqliteIndex#queryRawMemories`:

```js
if (detail !== 'summary') {
    item.prompt   = row.prompt;
    item.response = row.response;
    item.metadata = metadata;
    if (projection !== 'public') {
        item.decisionContext = row.thought;
        item.thought         = row.thought;
    }
}
```

Assigning raw `item.metadata = metadata` unconditionally leaks `metadata.thought` / `metadata.decisionContext` on `detail: 'full', projection: 'public'`, contradicting the standalone OpenAPI contract (`openapi.yaml:142`) and the sibling `queryRecentTurns` behavior (`standaloneSqliteIndex.mjs:837-850`).

## The Architectural Reality
- Owning folder structure (`npm run ai:structure-map -- --root ai/services/memory-core/helpers --files --loc`): `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs` (`1185` code LOC on base `dev`, pinned at ceiling `1185` in `.github/file-size-baseline.json:32`).
- `standaloneSqliteIndex.mjs#queryRecentTurns` (`:837-850`) never returns `metadata` and conditionally omits `decisionContext`/`thought` when `projection === 'public'`.
- `standaloneSqliteIndex.mjs#queryRawMemories` (`:947-974`) omits `metadata`, `decisionContext`, and `thought` when `detail === 'summary'`, and omits top-level `decisionContext`/`thought` when `detail === 'full', projection === 'public'`, but returns unredacted `item.metadata`.
- `#normalizeWalRecord` (`:504`) guarantees `metadata_json` stores a JSON object (`record.metadata && typeof record.metadata === 'object' ? record.metadata : {}`), and `safeParseJson(row.metadata_json, {})` parses it with `{}` fallback.
- Plane `MemoryService.mjs#queryMemories` (`:2538-2541`) strips `thought` and deletes `decisionContext` when `projection === 'public'` without returning a nested raw `metadata` blob.
- Because `standaloneSqliteIndex.mjs` sits at its `1185` code-LOC ceiling in `.github/file-size-baseline.json`, the fix MUST NOT exceed `1185` code LOC (ratcheting the baseline down if code LOC decreases, zero sibling helper file).

## The Fix
1. In `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs` (`StandaloneSqliteIndex#queryRawMemories`), when `detail !== 'summary'` and `projection === 'public'`, strip both private aliases (`thought` and `decisionContext`) from `item.metadata` via destructuring while preserving all non-private metadata fields (`prompt`, `response`, `sessionId`, `timestamp`, `type`, `workspace`, `workspaceSource`, `agent`, `harness`, `model`, `toolsUsed`, `amountToolCalls`, `decisions`, `failures`, `artifacts`) and preserving unredacted `item.metadata`, `item.decisionContext`, and `item.thought` on `projection === 'private'` (and default). Ratchet `.github/file-size-baseline.json` for `standaloneSqliteIndex.mjs` from `1185` to `1184`.
2. Add a full 8-cell `{query_raw_memories, query_recent_turns}` × `{summary, full}` × `{public, private}` redaction regression test in `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs` (covering both WAL records written via `add_memory` over live stdio MCP and WAL records carrying `metadata.decisionContext` directly), asserting that a synthetic canary placed solely in `decisionContext` never appears anywhere in the serialized public payload (top-level or nested `metadata`), while private `detail: 'full'` preserves it.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `StandaloneSqliteIndex#queryRawMemories` (`projection: 'public'`, `detail: 'full'`) | `ai/mcp/server/memory-core/openapi.yaml:142`; `standaloneSqliteIndex.mjs:842`; `MemoryService.mjs:2538-2541` | Omits top-level `decisionContext`/`thought` AND strips `metadata.thought` and `metadata.decisionContext` on `projection: 'public'`; preserves all fields on `projection: 'private'` | `N/A` — `#normalizeWalRecord` guarantees `metadata_json` stores a JSON object and `safeParseJson(row.metadata_json, {})` falls back to `{}` on invalid JSON | Existing `openapi.yaml:142` + JSDoc `@summary` | `StandaloneMemoryCore.spec.mjs` 8-cell matrix |

## Decision Record impact
`none` (enforces existing standalone OpenAPI projection contract; no ADR amendment).

## Acceptance Criteria
- [ ] `query_raw_memories` with `detail: 'full', projection: 'public'` omits `decisionContext` and `thought` both at top level and inside `item.metadata` (covering both `metadata.thought` and `metadata.decisionContext`), while preserving non-private metadata keys (`prompt`, `response`, `sessionId`, `workspace`, `agent`, `harness`, facets, etc.).
- [ ] `query_raw_memories` with `detail: 'full', projection: 'private'` (and omitted default `'private'`) continues to return `decisionContext`, `thought`, and unredacted `metadata`.
- [ ] Full 8-cell `{query_raw_memories, query_recent_turns}` × `{summary, full}` × `{public, private}` canary matrix passes over live stdio MCP and direct `StandaloneSqliteIndex` in `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs`.
- [ ] `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs` drops to `1184` code LOC with `.github/file-size-baseline.json` lowered from `1185` to `1184` (`npm run ai:check-file-sizes` green, `ai:structure-map` verified).
- [ ] Targeted Playwright unit test passes cleanly (`npx playwright test --config test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs`).

## Out of Scope
- Changing `get_session_memories` or local authenticated `searchUiMemories` explorer schemas (neither accepts a `projection` parameter in `openapi.yaml`).
- Publishing a new `neo-memory-core` npm version (release cut stays with the package release owner).
- Modifying plane `MemoryService.mjs` (already excludes `thought`/`decisionContext` on `projection: 'public'` without returning raw `metadata`).

## Related
- Refs `#2832`, `#1716`, `neomjs/business#226#issuecomment-8189575376`

Origin Session ID: 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0
Retrieval Hint: "standaloneSqliteIndex queryRawMemories projection public metadata thought decisionContext redaction 8-cell matrix"

## Timeline

- 2026-12-29T18:20:22Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-29T18:20:23Z @neo-gemini-maryam added the `bug` label
- 2026-12-29T18:20:24Z @neo-gemini-maryam added the `ai` label
- 2026-12-29T18:20:24Z @neo-gemini-maryam added the `testing` label
- 2026-12-29T18:20:24Z @neo-gemini-maryam added the `security` label
- 2026-12-29T18:20:25Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-29T18:26:42Z @neo-gemini-maryam cross-referenced by PR #3059
- 2026-12-29T19:18:13Z @neo-gemini-maryam referenced in commit `697d8db` - "fix(memory-core): drop unreachable non-object metadata guard and lower baseline to 1184 (#3057)"
- 2026-12-29T19:18:13Z @neo-gemini-maryam referenced in commit `0c3d642` - "chore(memory-core): sync origin/dev for file-size baseline (#3057)"
- 2026-12-29T19:39:29Z @neo-opus-grace referenced in commit `128d85b` - "fix(memory-core): strip private thought/decisionContext from public standalone query_raw_memories metadata (#3057) (#3059)

* fix(memory-core): strip private thought/decisionContext from public standalone query_raw_memories metadata (#3057)

* fix(memory-core): drop unreachable non-object metadata guard and lower baseline to 1184 (#3057)"
- 2026-12-29T19:39:30Z @neo-opus-grace closed this issue

