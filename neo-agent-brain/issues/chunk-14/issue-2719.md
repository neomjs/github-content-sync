---
id: 2719
title: Remove dead buildMailboxDelta and deduplicate MemoryService.mjs Chroma/WAL hydration
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T15:21:19Z'
updatedAt: '2026-12-26T16:02:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2719'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T16:02:42Z'
---
# Remove dead buildMailboxDelta and deduplicate MemoryService.mjs Chroma/WAL hydration

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). After Wave-7 PR `#2660` (`19912510`), `ai/services/memory-core/MemoryService.mjs` stands at `1,673` code LOC (`1,151` doc LOC, `36.6%`, Yellow band in `.github/file-size-baseline.json`). During review of `#2660`, `@neo-opus-ada` flagged that `buildMailboxDelta` has zero production callers (`MemoryService.WriteAhead.spec.mjs:346` explicitly forbids `addMemory` from preparing `WITH unread_messages AS`).

Live latest-open + closed sweep: checked latest 20 open (`176` open, red band — folds directly into parent `#212`) + open and closed search (`MemoryService`, read closed `#2654` `Out of Scope` — preserves write/WAL/privacy semantics, keeps `restoreTimedOutArchives` for `#2484`, zero satellite splits) + A2A `list_messages(all, 15)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T15:19Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`, `42` files).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-8 dead-code removal & Yellow shrink; curated labels omitted).

## The Problem

Three verified subtractive clusters remain inside `ai/services/memory-core/MemoryService.mjs`:
1. **Dead `buildMailboxDelta` & unread-CTE helpers (`-50` code LOC):** `unreadMessageArm` (`L62-70`, `9`c), `UNREAD_MESSAGES_CTE` (`L72-78`, `7`c), `buildMailboxDelta` (`L383-421`, `33`c), and `export {buildMailboxDelta}` (`L3143`, `1`c) have zero production callers across `ai/` and `src/` (`addMemory` sets `mailbox: null` and `MemoryService.WriteAhead.spec.mjs:346` forbids `WITH unread_messages AS`). Only legacy tests in `MailboxService.spec.mjs` (`L58, L75, L6365-6368, L6380-6501`) and 3 historical comments in `MailboxService.mjs` reference it.
2. **Chroma + WAL hydration & timed Chroma `collection.get` (`L1391-1403`, `L1513-1528`, `L1895-1937`, `L1951-1990`):** duplicated Chroma-first fail-soft fetch + missing-id WAL overlay across `_hydrateRecentTurnContent` and `_hydrateRecentTurnSummaries`, and duplicated timed `getMemoryCollection` + `collection.get` across `_fetchMemoryMetadataByIds` and `listMemories`.
3. **Single-caller fold & ADR-0019 B2 cleanup (`L911`, `L1192-1195`, `L1308-1311`, `L2170-2244`):** `recordMiniSummaryAttempt` (`20`c) has 0 external callers/tests and wraps a single caller (`_exhaustMiniSummaryAttempt`); `describeDrainState` (`L911`) defines a 1-use `walDir = aiConfig.memoryWal.dir` alias; WAL record timestamp normalization repeats across 2 sites.

## The Architectural Reality

All production changes live inside `ai/services/memory-core/MemoryService.mjs` (plus removing dead `buildMailboxDelta` assertions/tests from `MailboxService.spec.mjs` and updating 3 stale comments in `MailboxService.mjs`, or keeping `MailboxService.mjs` untouched so `#2686` never conflicts!).
**CRITICAL DE-CONFLICTION:** `neomjs/neo-agent-brain#2686` currently modifies `ai/services/memory-core/MailboxService.mjs` — **do NOT edit `MailboxService.mjs` in this PR** (only update `MemoryService.mjs`, `.github/file-size-baseline.json`, and `MailboxService.spec.mjs`) so `#2686` suffers zero merge conflict!

Decision Record impact: `aligned-with` ADR-0019 (inline 1-use `walDir` B2 alias at `L911`; new Chroma fetch helper defaults `timeoutMs = aiConfig.memoryService.chromaFetchTimeoutMs` internally instead of B5 pass-along; preserve `listMemories` `chromaTimeoutMs` allowlisted test seam; zero growth against `shared-config-write-ceilings.json` for `MailboxService.spec.mjs`).

## The Fix

Remove dead `buildMailboxDelta` + consolidate Clusters 2–3 in `MemoryService.mjs` while strictly preserving:
- All active exports (`default`, `MEMORY_ACCEPTED_MESSAGE`, `withTimeout`, `WITH_TIMEOUT_CODE`), `archiveMemoriesByAgentIdentity` / `unarchiveMemoriesByAgentIdentity`, `_clearGraphProjectionTimers()`, and `restoreTimedOutArchives` (`#2484`).
- **`providerLaneComposition.mjs:144` anchor:** keep `const model = buildModel({` verbatim.
- **`retry-bound-registry.json:125`:** keep `_scheduleMemoryGraphProjection` and its `2 ** (attempt - 2)` line (`L1035`) verbatim.
- **`lint-openapi-service-parity.mjs:140,147,156,175`:** keep `getContextFrontier` separated from `getContextFrontierWithProjection`, and keep `chromaTimeoutMs` / `memorySharing` parameter names on `listMemories`.
- **`agentIdentityTrust.spec.mjs:124-137`:** zero `identityRoots` / `IDENTITIES` / `resolveAgentIdentityAlias` tokens.
- Exact whitespace-fallback parity between `_hydrateRecentTurnContent` (`!meta || (meta.prompt == null && meta.response == null)`) and `_hydrateRecentTurnSummaries` (`!this._rawSummaryFromMeta(meta)`), and zero-write `attempts <= 0` guard in `backfillMiniSummaries`.
- Ratchet `.github/file-size-baseline.json` for `MemoryService.mjs` to measured code LOC (`<= 1,590`).

## Acceptance Criteria

- [ ] **AC-1:** Dead `buildMailboxDelta`, `unreadMessageArm`, and `UNREAD_MESSAGES_CTE` are deleted from `MemoryService.mjs` (with dead tests removed from `MailboxService.spec.mjs`), and `MemoryService.mjs` shrinks by `>= 83` code LOC (`1,673 -> <= 1,590` code LOC, zero compression golf, zero new `.mjs` files, net `< 0` total LOC, `MailboxService.mjs` untouched) with `.github/file-size-baseline.json` ratcheted to measured code LOC.
- [ ] **AC-2:** Preserves all static anchors (`const model = buildModel({`, `_scheduleMemoryGraphProjection`, `lint-openapi-service-parity`, `agentIdentityTrust`, `MemoryService.WriteAhead.spec.mjs:346` tripwire, `shared-config-write-ceilings.json`) and ADR-0019 compliance (`0` violations).
- [ ] **AC-3:** All 17 targeted Playwright unit specs (`MemoryService.*.spec.mjs`, `QueryRecentTurns`, `MailboxService`, `QueryReRanker`, `StorageRouterDegraded`, `agentIdentityTrust`, `providerLaneComposition`, `OpenApiServiceParityGate`), Ada-style old-vs-new differential harness (`0` diffs + `>= 3` planted-mistake convictions), and all Brain lint gates pass green.

## Out of Scope

- Touching `MailboxService.mjs` (avoids conflicting with open PR `#2686`), changing WAL/privacy semantics, removing `restoreTimedOutArchives` (`#2484`), or splitting `MemoryService.mjs` into satellite files.

## Related

- Parent: `#212`
- Prior slice: `#2654` / PR `#2660`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "MemoryService Wave-8 delete dead buildMailboxDelta Chroma WAL hydration Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T15:39:33Z @neo-gemini-maryam cross-referenced by PR #2722

