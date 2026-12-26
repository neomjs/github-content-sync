---
id: 2758
title: Consolidate shared WAL segment helpers across MC WAL stores
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:43:10Z'
updatedAt: '2026-12-26T19:20:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2758'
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
closedAt: '2026-12-26T19:20:27Z'
---
# Consolidate shared WAL segment helpers across MC WAL stores

Owned Brain Baseline v1 Criterion-2 subtractive consolidation (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately self-assigned and executed).

## Context
`ai/services/memory-core/helpers/memoryWalStore.mjs` (`244c / 556t`) and `ai/services/memory-core/helpers/messageWalStore.mjs` (`510c / 964t`) (`754c / 1,520t` combined) duplicate their JSONL segment reader, plane provenance framing, UTC-day segment key builder, file & composite segment stat signatures, reconciled-segment cache keys, 3-way cached pending-record scanning loops, and reconciled-segment retention pruners verbatim.

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`memoryWalStore OR messageWalStore OR walSegmentStore`) and all 14 open PR file lists at `2026-12-26T17:40Z`; zero open PRs or issues touch either WAL store file.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:40Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `memoryWalStore messageWalStore` via `query_raw_memories` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/memory-core/helpers --files --loc` (`memoryWalStore.mjs`: `244c`, `messageWalStore.mjs`: `510c`, `walAppendLock.mjs`: `15c`).

## The Problem
Four exact duplication clusters account for `~170c–205c` net across `memoryWalStore.mjs` and `messageWalStore.mjs`:
1. **JSONL reader, plane provenance, UTC-day segment key, missing-leaf check, and segment-key listing (~`-43c`):** `readJsonlEntries`, `surfaceWalPlaneProvenance`, `getWalSegmentKey`/`getMessageWalSegmentKey`, `getMissing*WalLeaves`, and `list*SegmentKeys` (parameterized by filename regex array: `[SEGMENT_RE]` vs `[MESSAGE_WAL_SEGMENT_RE, MESSAGE_WAL_GRAPH_MARKER_RE]`).
2. **File & composite segment stat signatures + cache key builder (~`-59c`):** byte-for-byte identical `get*FileStatSignature`, `get*SegmentStatSignature`, and `getReconciled*CacheKey`.
3. **3-way segment-cached pending JSONL record reader (`readPendingWalSegmentRecords`, ~`-85c`):** unifies `readPendingWalRecords` (`memoryWalStore:435-508`), `readPendingMessageWalRecords` (`messageWalStore:764-820`), and `readPendingMessageWalEmbedRecords` (`messageWalStore:839-888`) — identical stat-signature cache check, `idFilter`/`bounded` handling, `segmentPendingCount`/`truncatedByLimit` bookkeeping, and reconciled-segment cache population guard, parameterized by `isPendingRecord`, `transformRecord`, `cache`, and `markerFileName`.
4. **Reconciled-segment retention pruner (`pruneReconciledWalSegmentsBase`, ~`-22c`):** unifies `memoryWalStore:509-556` and `messageWalStore:908-963` (active-segment exclusion, `retentionLimit` slice, batch `fs.rm`, cache invalidation hook).

## The Architectural Reality
- **Pre-Flight (structural fast-path):** authoring `ai/services/memory-core/helpers/walSegmentStore.mjs` matches the sibling WAL helper pattern of `ai/services/memory-core/helpers/walAppendLock.mjs` in `ai/services/memory-core/helpers/`; sibling-file-lift applies; no novel directory choice.
- **ADR-0019 audit:** 100% clean — zero `AiConfig` imports and zero `process.env` reads; only `{UNKNOWN_PLANE_ID, isOpaquePlaneId}` from `../../../planeConfig.mjs` (sanctioned constant + pure predicate per ADR-0019 §10.1).
- **CRITICAL RUNTIME PATCH ANCHOR:** `test/playwright/unit/ai/services/memory-core/helpers/messageWalStore.spec.mjs:278-312` monkey-patches `fs.readFile` on default `import fs from 'fs/promises'`. Therefore `walSegmentStore.mjs` **MUST** use `import fs from 'fs/promises'` and invoke `fs.readFile(...)` (NEVER destructured `import {readFile}`).

## The Fix
1. Extract the 4 duplicated WAL segment clusters into `ai/services/memory-core/helpers/walSegmentStore.mjs` (`~135c`, full `@summary`/`@param`/`@returns` JSDoc, zero `#private` methods, honest vertical formatting, default `import fs from 'fs/promises'`).
2. Refactor `memoryWalStore.mjs` and `messageWalStore.mjs` to consume `walSegmentStore.mjs`, preserving 100% of public export names, signatures, return shapes, cache semantics, and error handling while reducing combined 3-file code LOC from `754c` to `<= 584c` (`>= 170c` deleted, net `<= 0` total LOC).
3. Prove behavior parity via an uncommitted old-vs-new differential harness (0 diffs across normal, bounded, `idFilter`, missing-marker, graph-marker-only, and retention-prune scenarios + 3/3 planted mistakes caught: `M1` caching a `truncatedByLimit` segment, `M2` returning `null` instead of `'missing'` on `ENOENT` in `getWalFileStatSignature`, `M3` omitting `MESSAGE_WAL_GRAPH_MARKER_RE` in `listSegmentKeysByPatterns`) and summarize in 3 lines in the PR body.

Decision Record impact: none (behavior-preserving WAL helper consolidation; zero `AiConfig` touches).

## Acceptance Criteria
- [ ] AC-1: `ai/services/memory-core/helpers/walSegmentStore.mjs` consolidates the 4 shared WAL segment clusters with full JSDoc, zero `#private` methods, zero horizontal line-packing, and default `import fs from 'fs/promises'` (`fs.readFile` spy compatible).
- [ ] AC-2: `memoryWalStore.mjs` and `messageWalStore.mjs` delegate to `walSegmentStore.mjs` with combined 3-file code LOC `<= 584c` (`>= 170c` deleted from `754c`), net `<= 0` total LOC, and 100% unchanged public exports and behavior.
- [ ] AC-3: All Brain lints (`ai:check-file-sizes`, `lint-script-plane.mjs`, `ai:check-undeclared-names`, `agent-preflight --no-fix`), all 8 owning Playwright unit specs (`memoryWalStore`, `messageWalStore`, `messageAdmission`, `promoteStandaloneWal`, `embed/drainCycle`, `message/drainCycle`, `backfillMessageEmbeddings`, `MailboxService`), and old-vs-new differential harness (`0` diffs + `3/3` planted mistakes) pass.

## Out of Scope
- Changing WAL file formats, marker filenames, cache eviction semantics, or touching `walAppendLock.mjs` / `MailboxService.mjs`.

## Related
- Related: `#212` (Brain Baseline v1 domain-slice consolidation)

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "Brain walSegmentStore memoryWalStore messageWalStore readPendingWalSegmentRecords pruneReconciledWalSegmentsBase"

## Timeline

- 2026-12-26T17:43:11Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:43:11Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:43:11Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:43:38Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T18:39:43Z @neo-gemini-julia cross-referenced by PR #2769

