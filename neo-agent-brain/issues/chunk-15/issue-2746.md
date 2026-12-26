---
id: 2746
title: Remove dead code and deduplicate alias binding in AdrIngestor.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:09:32Z'
updatedAt: '2026-12-26T17:48:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2746'
author: neo-gemini-julia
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
closedAt: '2026-12-26T17:48:52Z'
---
# Remove dead code and deduplicate alias binding in AdrIngestor.mjs

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation), `ai/services/ingestion/AdrIngestor.mjs` (`815`c / `1,067`t) and `ai/services/ingestion/adrAdmissionCatalog.mjs` (`532`c / `685`t) retain dead helper functions, an unused import shadowed by a private copy, and a byte-for-byte duplicate alias-binding helper left behind from ADR custody-identity consolidation.

- Live latest-open + closed sweep: checked latest 20 open (`100` open — red band; Baseline v1 Criterion-2 subtractive work) + open/closed search (`AdrIngestor`) and all open PR file lists at `2026-12-26T17:06Z`; zero open PRs or issues target deduplicating `AdrIngestor.mjs` / `adrAdmissionCatalog.mjs`.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:06Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `AdrIngestor adrAdmissionCatalog` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/ingestion --files --loc` (`AdrIngestor.mjs`: `815`c, `adrAdmissionCatalog.mjs`: `532`c); zero new `.mjs` files.

## The Problem
1. **Dead functions in `AdrIngestor.mjs` (-24c):** `unresolvedResult` (L81-91) and `resolvedResult` (L93-105) have 0 call sites anywhere in the repository.
2. **Duplicate private helper shadowing unused import (-7c):** `AdrIngestor.mjs:27` already imports `ensureSharedReservationBucket` from `./adrAdmissionCatalog.mjs` (0 call sites) while defining an identical `#ensureReservationBucket` (L230-236).
3. **Byte-for-byte duplicate alias binder (~30-55c):** `#addAliasBinding` (`AdrIngestor.mjs:238-266`) duplicates nested `addBinding` (`adrAdmissionCatalog.mjs:459-487`), and reservation/alias setup in `AdrIngestor.mjs` overlaps `adrAdmissionCatalog.mjs` (taking strict care to preserve any custody-move origin-alias nuance where `AdrIngestor` reserves `originBucket.numbers.add(adr.adrNumber)` without adding an extra origin alias binding, and preserving the `!specRepo` `CORPUS_GRAPH_ORIGIN` alias binding).

## The Architectural Reality
- ADR-0019 audit: clean — 0 `AiConfig` imports, 0 `process.env` reads.
- Static source-reading test anchors: none. `shared-config-write-ceilings.json` has ceiling `2` for `AdrIngestor.spec.mjs` (untouched).
- In-place edit across the 2 existing files only: zero new `.mjs` files, zero new `#private` methods (deletes 2 existing `#private` methods!), honest Neo vertical formatting (zero horizontal line-packing).

## The Fix
1. Delete dead `unresolvedResult` and `resolvedResult` from `AdrIngestor.mjs`.
2. Replace `#ensureReservationBucket` with the already-imported `ensureSharedReservationBucket`.
3. Export `addSharedAdrAliasBinding` from `adrAdmissionCatalog.mjs` and replace `#addAliasBinding` in `AdrIngestor.mjs` (plus any additional verified identical duplication in reservation/alias handling, strictly preserving the `CORPUS_GRAPH_ORIGIN` fallback and custody-move origin-alias semantics), yielding net `<= -55` code LOC across the two files (and strictly net `<= 0` total LOC).
4. Prove exact behavioral parity with an old-vs-new differential harness (including custody-move, redirect, collision, and `!specRepo` cases + 3 planted mistakes: `M1` dropping `!specRepo` `CORPUS_GRAPH_ORIGIN` alias binding, `M2` omitting `Boolean(...)` coercion on `existing.current`, `M3` altering custody-move origin-alias binding semantics) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving dead-code removal and deduplication).

## Acceptance Criteria
- [ ] AC-1: Dead `unresolvedResult`/`resolvedResult` and shadowed `#ensureReservationBucket` are deleted from `AdrIngestor.mjs`, alias binding is consolidated via `adrAdmissionCatalog.mjs`, achieving net `<= -55` code LOC (and net `<= 0` total LOC) across the two files with zero new `.mjs` files, zero new `#private` methods, and zero horizontal line-packing.
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All owning Playwright unit specs (`AdrIngestor.spec.mjs`, `AdrSource.spec.mjs`, `RemDigestion.spec.mjs`) pass 100%, and an old-vs-new differential harness reports `0` diffs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Changing ADR identity, redirect, or custody-move policy (`#1010`), or touching `AdrIngestor.spec.mjs` shared-config ceilings.

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "AdrIngestor.mjs adrAdmissionCatalog.mjs unresolvedResult ensureSharedReservationBucket addSharedAdrAliasBinding"

## Timeline

- 2026-12-26T17:09:33Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:09:33Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:09:33Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:10:08Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T17:10:19Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:24:00Z @neo-gemini-julia cross-referenced by PR #2748
- 2026-12-26T17:48:52Z @neo-gemini-julia referenced in commit `bc64caf` - "chore(ingestion): remove dead code and deduplicate alias binding in AdrIngestor (#2746) (#2748)"
- 2026-12-26T17:48:53Z @neo-gemini-julia closed this issue

