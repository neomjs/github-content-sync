---
id: 2682
title: Deduplicate SessionService.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:40:12Z'
updatedAt: '2026-12-26T14:20:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2682'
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
closedAt: '2026-12-26T14:20:44Z'
---
# Deduplicate SessionService.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 Criterion 2 full baseline graduation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and retiring entries from `.github/file-size-baseline.json`), `ai/services/memory-core/SessionService.mjs` stands at `1,142` code LOC (`491` doc, `1,840` total) on `origin/dev` — `142` code LOC above the `1,000`-line graduation bar.

## The Problem

Seven pockets of pure intra-file duplication inflate `SessionService.mjs` above `1,000` code LOC:
1. Duplicated Chroma metadata pagination loops (`memoryCollection.get` vs `sessionsCollection.get` in `findSessionsToSummarize`, L469–569) and twin Case A/B candidate pushes.
2. Duplicated regex repo/issue-ref loops in `extractSessionDiscussedIssueIds` (L84–146).
3. Duplicated claim → summarize → complete/fail loops across single-session and drift-batch arms in `summarizeSessions` (L1656–1743).
4. Three near-identical SQL `UPDATE` blocks in `claimSummarizationJob` (L1501–1572).
5. Duplicated tool-name parsing (`L717–743`) and provenance property maps (`L913–958`) in `summarizeSession`.
6. Duplicated Chroma collection `get` + `delete` in `purgeSession` (L1795–1811) and repeated SQLite `GraphService.db` guards across job methods.
7. Repeated `normalizeUserId(RequestContextService.getUserId())` and boilerplate in `validateSessionForResume`, `resolveSummarySourceProvenance`, `resolveGraphTimestampMs`, and thin receipt wrappers.

## The Architectural Reality

- Owner: `ai/services/memory-core/SessionService.mjs` (`Neo.setupClass(SessionService)`).
- Exports (2, preserve identically): `extractSessionDiscussedIssueIds`, default export. Preserve all public/static class members and method signatures.
- **Preserved Static / OpenAPI Anchors:**
  - `lint-openapi-service-parity.mjs`: keep `purgeSession({ sessionId })`, `setSessionId({ sessionId })`, and `validateSessionForResume({sessionId, chromaTimeoutMs = CHROMA_SESSION_READ_TIMEOUT_MS} = {})` exact.
  - `PROVIDER_LANE_CONSUMER_CENSUS` (`ai/scripts/diagnostics/providerLaneComposition.mjs:143`): keep exact substring `this.model = buildChatModel({`.
  - `agentIdentityTrust.spec.mjs`: do NOT import `identityRoots` or reference `IDENTITIES`.
  - `LaneEnablementSignal.spec.mjs`: keep `[SessionService]` log formats intact.
- ADR-0019: clean — all 24 `aiConfig` reads stay live at use sites; evaluate only the active `aiConfig.modelProvider` branch in `construct`. Zero `process.env` reads; zero `retry-bound-registry.json` entries.

## The Fix

Purely subtractive in-place deduplication of `ai/services/memory-core/SessionService.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 7 duplication pockets above into concise helpers while preserving all exports, OpenAPI signatures, `PROVIDER_LANE_CONSUMER_CENSUS` anchor, WHY comments, and ADR-0019 live reads.
2. Remove `"ai/services/memory-core/SessionService.mjs"` from `.github/file-size-baseline.json` once measured `codeLines <= 1,000`.

## Decision Record impact

none (preserves ADR 0019 live `aiConfig` reads and OpenAPI parity).

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/SessionService.mjs` drops from `1,142` to `<= 1,000` code LOC via purely subtractive in-place deduplication (0 new `.mjs` files, strictly net `<= 0` total LOC), and `"ai/services/memory-core/SessionService.mjs"` is removed from `.github/file-size-baseline.json` with `npm run ai:check-file-sizes -- --base origin/dev` passing 0 violations.
- [ ] AC-2: All exports, OpenAPI signatures (`purgeSession`, `setSessionId`, `validateSessionForResume` incl. `chromaTimeoutMs`), `this.model = buildChatModel({` census anchor, `[SessionService]` log strings, WHY comments, and ADR-0019 live reads stay intact; no new `#private` methods added.
- [ ] AC-3: All `SessionService` + consumer Playwright unit specs, Brain lints (`ai:check-file-sizes`, `lint-openapi-service-parity`, `check-aiconfig-antipatterns`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `SessionService.mjs` into satellite files or changing session summarization/lease semantics (`#1885`).

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#212` · `#191`

Live latest-open + closed sweep: checked latest 20 open of 164 (red band — Brain Baseline v1 Criterion 2 full graduation) + open/closed search (`SessionService`) at 2026-12-26T13:37Z; 0 open PRs (`#1885` idle since Dec 5, different feature scope). A2A in-flight sweep (latest 30, all states), MC sweep, KB ticket sweep, and own-assignment sweep: zero overlap. Structure map (`ai/services/memory-core`): existing file (`1,142`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "SessionService file-size-baseline full graduation deduplicate Chroma scan claimSummarizationJob"

## Timeline

- 2026-12-26T13:56:20Z @neo-gemini-julia cross-referenced by PR #2690

