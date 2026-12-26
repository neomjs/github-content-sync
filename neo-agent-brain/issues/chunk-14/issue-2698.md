---
id: 2698
title: Deduplicate GoldenPathSynthesizer.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:23:40Z'
updatedAt: '2026-12-26T15:20:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2698'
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
closedAt: '2026-12-26T15:20:31Z'
---
# Deduplicate GoldenPathSynthesizer.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 subtractive graduation (`@neo-gemini-julia`, Brain Steward; curated contributor labels omitted because immediately owned and executed).

## Context

`ai/services/graph/GoldenPathSynthesizer.mjs` dropped from `1,248c` to `1,063c` (`1,665` total lines) in `#2638` / PR `#2674` — leaving it just **63 code lines** above the `1,000c` file-size threshold. Eliminating the remaining genuine internal duplication permanently graduates `GoldenPathSynthesizer.mjs` out of `.github/file-size-baseline.json` (`27 -> 26` grandfathered entries) with net-negative LOC under Brain Baseline v1 (`ROADMAP.md`).

## The Problem

At `origin/dev @ 7586047d`, `ai/services/graph/GoldenPathSynthesizer.mjs` still duplicates five internal patterns across its synthesis pipeline:
1. Sidecar publish + quarantine (`publishUnavailableComputedRoute` vs `synthesizeGoldenPath` tail both compute `computed-route.json`, create dir, write pretty JSON, and catch→warn+quarantine; `buildComputedRouteFromPass` defaults repeat `ttlMs`, `routeVersion`, `algorithmVersion`).
2. Withheld projection outcome (`{status: 'withheld', reasonCode, wroteHandoff: false, admission}` + `logger.warn` repeated twice).
3. Three identical fail-open handoff section appenders (ConsumerFriction, Business focus, Consolidation Gaps), duplicate 3-field `{dir, maxEvents, triggerBytes}` ledger options, and 5× repeated `Synthesizer.resolveIssuesDir(issuesDir)`.
4. Duplicate SQLite open-state predicates (`OPEN_NODE_SQL`), safe JSON parse helpers, `getNodeTitle` fallbacks, and 5 `scoringStats` counter keys repeated in `attemptStats`.
5. Near-identical `renderedRows` projections and verbose semantic-envelope validation guards.

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --root ai/services/graph --files --loc`): `ai/services/graph` holds 44 files (`GoldenPathSynthesizer.mjs` at `1,063c` per `check-file-sizes.mjs`, `1,278` raw structure-map codeLoc). No new files or cross-folder moves are introduced.
- Preserves all ADR-0019 invariants (inline `aiConfig.*` reads at use sites, no `?.`, no module-scope primitive capture), zero `#private` methods, all tested `static` methods and external-caller statics, and all static source-guard anchors (`GoldenPathSynthesizer.spec.mjs`, `convergenceRenderLedger.spec.mjs`, `graphIdentityAliases.spec.mjs`, `embeddingDimension.spec.mjs`).

## The Fix

Deduplicate the five internal clusters in `ai/services/graph/GoldenPathSynthesizer.mjs` using clean module-local/protected helpers (zero `#private` methods, zero new files, net-negative LOC) to reach `<= 1,000` code lines (`~950–975c`) and delete the `ai/services/graph/GoldenPathSynthesizer.mjs` entry from `.github/file-size-baseline.json`.

## Acceptance Criteria

- [ ] AC-1: `ai/services/graph/GoldenPathSynthesizer.mjs` drops from `1,063c` to `<= 1,000c` via behavior-preserving internal deduplication with net `<= 0` LOC (tests included), zero new `#private` methods, and full ADR-0019 compliance.
- [ ] AC-2: `ai/services/graph/GoldenPathSynthesizer.mjs` is permanently removed from `.github/file-size-baseline.json` and `npm run check-file-sizes` passes cleanly.
- [ ] AC-3: All owning unit specs (`GoldenPathSynthesizer.spec.mjs`, `computedRouteResult.spec.mjs`, `embeddingDimension.spec.mjs`, `convergenceRenderLedger.spec.mjs`, `graphIdentityAliases.spec.mjs`, `reviewFamilyProjectionComposition.spec.mjs`) and `npm run agent-preflight` pass cleanly at head.

## Out of Scope

- Changing Golden Path scoring semantics, adding new modules/exports, or touching `focusV1Section.mjs` (`#2672`) or `#2283`.

## Related

`#191` · `#212` · `#2638` · PR `#2674`

Live latest-open + closed sweep: checked latest 10+ open issues + open/closed search (`GoldenPathSynthesizer`, `#2638` closed/merged) at `2026-12-26T14:21Z` (Brain Baseline v1 net-negative subtractive graduation); A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 25`), Memory Core rationale sweep (`query_raw_memories`), `ai:structure-map`, and own-assignment sweep confirm zero overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "GoldenPathSynthesizer permanent graduation file-size-baseline deduplication"

## Timeline

- 2026-12-26T14:37:37Z @neo-gemini-julia cross-referenced by PR #2706
- 2026-12-26T15:13:31Z @neo-gpt-emmy cross-referenced by #2714

