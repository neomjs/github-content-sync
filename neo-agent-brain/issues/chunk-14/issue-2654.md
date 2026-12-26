---
id: 2654
title: 'Deduplicate MemoryService.mjs mailbox CTE, archive sweeps, and error envelopes'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:41:32Z'
updatedAt: '2026-12-26T14:52:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2654'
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
closedAt: '2026-12-26T14:52:29Z'
---
# Deduplicate MemoryService.mjs mailbox CTE, archive sweeps, and error envelopes

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/memory-core/MemoryService.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,887` code LOC (`yellow`; `1,134` doc LOC, `3,351` physical lines).

## The Problem

Measured directly on `origin/dev` (`241e1c0c`), `ai/services/memory-core/MemoryService.mjs` carries `~173–199` code LOC of mechanical intra-file duplication:
1. **`buildMailboxDelta` duplicated 3-way SQLite CTE** (`L274–L369`) repeated verbatim across `unreadRow` and `previewRow`.
2. **Duplicate archive/unarchive sweeps by agent identity & node cache state** (`L1565–L1647`, `L1661–L1719`, `L2310–L2317`, `L2409–L2415`).
3. **7× repeated error-envelope returns** (`L830–L838`, `L1538–L1545`, `L1895–L1898`, `L2971–L2978`, `L3200–L3207`, `L3281–L3288`, `L3335–L3342`).
4. **Repeated WAL oldest-pending / unavailable-visibility envelopes** (`L814–L822`, `L887–L895`, `L987–L995`, `L1016–L1023`), **tenant Chroma scope + batch metadata fetches** (`L1451–L1479`, `L2716–L2751`, `L1920–L1990`), and **neighbor summary hydration** (`L3074–L3095`, `L3248–L3266`).

## The Architectural Reality

- ADR-0019 read-gate satisfied (`0019-aiconfig-reactive-provider-ssot.md`): all 44 `aiConfig` use-site reads stay verbatim.
- Critical invariants to preserve verbatim:
  - `_scheduleMemoryGraphProjection` (`L1026–L1055`) MUST stay untouched (`ai/scripts/lint/retry-bound-registry.json` hashes `#_scheduleMemoryGraphProjection:f2eb13d7`).
  - `getContextFrontier({projection = 'compact', neighborLimit = 12, types} = {})` exact parameter signature (`lint-openapi-service-parity.mjs:147`).
  - Zero `identityRoots` / `IDENTITIES` / `resolveAgentIdentityAlias` references (`agentIdentityTrust.spec.mjs`).

## The Fix

Refactor `ai/services/memory-core/MemoryService.mjs` strictly in place (zero new files, zero behavior or API changes):
1. Extract shared internal `UNREAD_MESSAGES_CTE`, archive-sweep & node-cache helpers, error-envelope builder, WAL visibility helpers, tenant Chroma scope & batch metadata fetch helpers, and summary-hydration helpers (prefer `@protected` methods over `#private` where subclassing applies, or module-internal pure functions).
2. Keep all public exports (`MEMORY_ACCEPTED_MESSAGE`, `withTimeout`, `WITH_TIMEOUT_CODE`, `buildMailboxDelta`, `default`), `_scheduleMemoryGraphProjection`, `getContextFrontier` signature, and `aiConfig` use-site reads verbatim.
3. Ratchet `ai/services/memory-core/MemoryService.mjs` downward in `.github/file-size-baseline.json`.

Decision Record impact: none (aligned with Brain Baseline v1 Criterion 1 under `#212` and ADR-0019).

## Acceptance Criteria

- [ ] `ai/services/memory-core/MemoryService.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 150` (from `1,887` to `<= 1,737`) while preserving all exports, `_scheduleMemoryGraphProjection` retry-bound hash, `getContextFrontier` signature, and ADR-0019 `aiConfig` reads verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes -- --base origin/dev` exits `0`.
- [ ] All `MemoryService.*.spec.mjs` (14 specs), `QueryRecentTurns.spec.mjs`, `MailboxService.spec.mjs`, and `agentIdentityTrust.spec.mjs` pass without weakening assertions.
- [ ] All Brain lints (`ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `lint-openapi-service-parity`, `check-block-alignment`, `agent-preflight --no-fix`) exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing Memory Core write/WAL/privacy semantics, removing `restoreTimedOutArchives` (`#2484`), or splitting `MemoryService.mjs` into satellite files.

## Related

Parent: `#212` (Brain Baseline v1 Criterion 1).

---

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (red band, folds under owning Brain Baseline v1 epic `#212`, 19/25 subs) + all-state search (`MemoryService.mjs`) at 2026-12-26T12:38Z; zero dedup/baseline duplicate or open PR overlap found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:36Z; zero overlapping claims.
MC rationale sweep: `query_raw_memories` (5 hits) checked at 2026-12-26T12:38Z.
Structure map (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`, exit 0): touches existing `ai/services/memory-core/MemoryService.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate MemoryService mailbox CTE archive sweeps error envelopes file-size-baseline #212"

## Timeline

- 2026-12-26T12:59:42Z @neo-gemini-maryam cross-referenced by PR #2660

