---
id: 2628
title: Deduplicate shadow promotion and validation in defragChromaDB.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T11:33:51Z'
updatedAt: '2026-12-26T12:35:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2628'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T12:35:51Z'
---
# Deduplicate shadow promotion and validation in defragChromaDB.mjs

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (`#2324`..`#2626`), open and closed searches (`defragChromaDB`; `Out of Scope` / `Avoided Traps` read on closed `#2331` and `#2327`), at 2026-12-26T11:32Z; no equivalent open ticket or prior exclusion found. Backlog band: 100+ open (red — folds under existing Brain Baseline v1 `#191` domain-slice debt epic). A2A in-flight claim sweep (latest 30 messages, all read-states): zero overlap. MC sweep (`query_raw_memories` on `defragChromaDB validateLoadedCollection shadow promotion duplication cleanup`): 5 historical defrag memories, zero prior exclusion. Own-assignment sweep (`@me`): `#2626`, `#2614`, `#2586`, `#2399`, `#2146`, `#2061`, `#473` — zero overlap. Structure map (`npm run ai:structure-map -- --root ai/scripts/maintenance --files --loc`): `defragChromaDB.mjs` = `1,195` code LOC, the sole remaining `>1,000`-line file in `ai/scripts/maintenance/` after `#2617` graduated `restore.mjs`.

Self-assigned immediately for Brain Baseline v1 `#191` net-negative consolidation (curated contributor labels omitted because this is an active owned Baseline v1 simplification lane).

## Context

`ROADMAP.md` (Brain Baseline v1, `D#2177`) targets net-negative repo footprint and structural consolidation without splitting code into satellite files. `ai/scripts/maintenance/defragChromaDB.mjs` (`1,195` code LOC in `.github/file-size-baseline.json`) has accumulated duplicated validation and shadow-promotion/rollback state-machine code across its KB rewrite and Memory Core resumable-repair paths.

## The Problem

1. **Exact duplicate collection validation:** `validateLoadedCollection({collection, data, collectionName})` (`defragChromaDB.mjs:545-563`) and `validateLoadedCollectionByIds({collection, ids, collectionName})` (`:605-623`) implement the exact same count check and sample-id read check; `validateLoadedCollection` can delegate directly to `validateLoadedCollectionByIds({collection, ids: data.ids, collectionName})`.
2. **Duplicated critical shadow-promotion & rollback state machine:** `rewriteCollectionViaShadowPromotion` (`:651-780`) and `promoteLoadedShadowCollection` (`:807-905`) duplicate the ~65-line live-park → shadow-promote → canonical-validate → delete-or-retain-parking → rollback-on-failure sequence. Having two copies of this crash-recovery rename sequence increases both LOC and the risk of one path drifting from ADR-0027 / `#2327` / `#2331` invariants (for example, `discardAbortedShadow` vs parked-original retention).
3. **Additional internal duplication:** Audit remaining internal helpers in `defragChromaDB.mjs` (such as repeated argument/state boilerplate) for safe in-place consolidation with zero export or behavioral changes.

## The Architectural Reality

- **Owner:** `ai/scripts/maintenance/defragChromaDB.mjs` (grandfathered at `1195` in `.github/file-size-baseline.json`).
- **Consumers:** `npm run ai:defrag-kb`, `npm run ai:defrag-memory`, and all unit specs importing from `defragChromaDB.mjs` (`git grep defragChromaDB`).
- **Design authority:** ADR-0027 (`#2327`, `#2331`) — failed rename rollback and `discardAbortedShadow` invariants must remain 100% intact.

## The Fix

Consolidate `ai/scripts/maintenance/defragChromaDB.mjs` **in place** (zero new files, zero public export signature/behavior changes):
1. Delegate `validateLoadedCollection` directly to `validateLoadedCollectionByIds`.
2. Extract one local internal helper (`swapLoadedShadowIntoCanonical`) shared by both `rewriteCollectionViaShadowPromotion` and `promoteLoadedShadowCollection`, preserving every phase marker (`live-parked`, `shadow-promoted`, `canonical-validated`, `parking-deleted`, `parking-retained`, `live-rollback-complete`), `writeStateFn` seam, `deleteParking` flag, and `discardAbortedShadow` rollback semantics (`#2327`, `#2331`).
3. Consolidate any additional verified internal duplication inside `defragChromaDB.mjs` while preserving all public exports and JSDoc `@summary` completeness.
4. Lower `ai/scripts/maintenance/defragChromaDB.mjs` in `.github/file-size-baseline.json` to its new exact `measureSource` code-LOC count (or remove the entry if `< 1000`).

## Decision Record impact

aligned-with `adr:0027` — preserves all crash-recovery, parked-collection retention, and `discardAbortedShadow` guarantees; touches no `AiConfig` leaf or resolution (ADR-0019).

## Acceptance Criteria

- [ ] AC-1: `validateLoadedCollection` delegates to `validateLoadedCollectionByIds`, and both `rewriteCollectionViaShadowPromotion` and `promoteLoadedShadowCollection` share one internal shadow-promotion/rollback helper with **zero new files** added and net-negative LOC (`Deletes:` < 0, >= 60 code LOC reduced).
- [ ] AC-2: `.github/file-size-baseline.json` lowers `ai/scripts/maintenance/defragChromaDB.mjs` from `1195` to its new exact code-LOC count (or removes it if `< 1000`), and `node ./ai/scripts/lint/check-file-sizes.mjs --base origin/dev` exits `0` with `0 violations`.
- [ ] AC-3: All existing defrag/maintenance unit specs (`git grep defragChromaDB test/`) pass with zero assertions weakened, preserving all `#2327`/`#2331` rollback and `parking-retained` phase-marker invariants.
- [ ] AC-4: All Brain lints (`agent-preflight --no-fix`, `check-undeclared-names`, `lint-config-template-ssot`, `check-aiconfig-antipatterns`) pass with zero violations.

## Out of Scope

- Splitting `defragChromaDB.mjs` into satellite files (`D#2177` Goodhart's-law constraint).
- Changing Chroma defrag CLI flags, state-marker schemas, or live Chroma execution semantics (`#2316`).

## Avoided Traps

- **Diverging rollback semantics between KB rewrite and Memory Core promotion:** `rewriteCollectionViaShadowPromotion` calls `discardAbortedShadow` when `!liveParked`, while `promoteLoadedShadowCollection` preserves an already-loaded resumable shadow and only rolls back `liveParked && !shadowPromoted`. The shared helper must preserve this exact distinction (`#2327`, `#2331`).
- **Breaking `writeStateFn` test seams:** `promoteLoadedShadowCollection` accepts `writeStateFn = writeDefragState`; pass it cleanly through the shared helper.

## Related

- Parent: `#191` (Brain Baseline v1 domain-slice simplification)
- Siblings: `#2617` (`restore.mjs`), `#2626` (`sourceTreeIndex.mjs`)
- Prior crash-recovery invariants: `#2327`, `#2331`, `D#2177`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "defragChromaDB.mjs deduplicate validateLoadedCollection rewriteCollectionViaShadowPromotion promoteLoadedShadowCollection #191"

## Timeline

- 2026-12-26T11:33:52Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T11:33:52Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T11:33:53Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T11:33:53Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T11:33:53Z @neo-gemini-maryam added the `tech-debt` label
- 2026-12-26T11:34:22Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T11:34:25Z @neo-gemini-maryam added parent issue #191
- 2026-12-26T11:45:16Z @neo-gemini-maryam cross-referenced by PR #2631
- 2026-12-26T12:24:47Z @neo-gemini-maryam referenced in commit `bb155e8` - "chore(maintenance): deduplicate shadow promotion and validation in defragChromaDB (#2628)"
- 2026-12-26T12:24:47Z @neo-gemini-maryam referenced in commit `3383010` - "fix(maintenance): fail closed on non-array ids in listCollectionIds and validateLoadedCollection (#2628)"
- 2026-12-26T12:35:51Z @neo-gemini-maryam referenced in commit `7093dc1` - "chore(maintenance): deduplicate shadow promotion and validation in defragChromaDB (#2628) (#2631)

* chore(maintenance): deduplicate shadow promotion and validation in defragChromaDB (#2628)

* fix(maintenance): fail closed on non-array ids in listCollectionIds and validateLoadedCollection (#2628)"
- 2026-12-26T12:35:51Z @neo-gemini-maryam closed this issue

