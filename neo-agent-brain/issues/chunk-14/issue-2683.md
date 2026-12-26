---
id: 2683
title: Deduplicate publishExecutor.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:40:13Z'
updatedAt: '2026-12-26T14:46:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2683'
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
closedAt: '2026-12-26T14:46:13Z'
---
# Deduplicate publishExecutor.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 Criterion 2 full baseline graduation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and retiring entries from `.github/file-size-baseline.json`), `ai/services/fleet/publishExecutor.mjs` stands at `1,137` code LOC (`277` doc, `1,570` total) on `origin/dev` after `#2635` (PR `#2644`) — only `137` code LOC above permanent baseline graduation (`<= 1,000`).

## The Problem

After `#2635` consolidated `refuse()` and `refuseAndRecord()`, five clean pockets of remaining intra-file duplication still hold `publishExecutor.mjs` above `1,000` code LOC:
1. 15 remaining unconsolidated `{ok: false, ..., refused, reason}` refusal envelopes (non-persisted/pre-gate/`readMetrics`/`reply`/`unresolved`, L819–1536) plus `transitionMailboxPublishState` error envelopes (L171–215).
2. Twin mailbox verb dispatch (`approveRevision` / `attestRevision`, L949–981) and 4 identical `publishedByProviderId.set` cache writes (L928, L1032–1464).
3. Duplicated cross-family distinctness refusal logic in `evaluateSwitchAndApproval` (L561–588) and repeated digest failures in `verifyMediaAttachments` (L614–660).
4. Nested `sameAccountVerified` flag in link-reply verification (L1193–1231) and 4 `Date.parse(String(...))` conversions (L807–1256).
5. Pure-helper boilerplate in `createAdmittedPublishFamilyResolver`, `normalizeOwnedMetrics`, `readSwitchAtPublishTime`, and `readMetrics` channel defaults.

## The Architectural Reality

- Owner: `ai/services/fleet/publishExecutor.mjs`, consumed by `ai/services/fleet/FleetControlBridge.mjs`.
- Exports (25, preserve identically): `PUBLISH_LOCK_TIMEZONE`, `computePublishRevisionDigest`, `matchesRequestedPublishText`, `parsePublishSchedule`, `PUBLISH_CHANNELS`, `SWITCH_STATES`, `SWITCH_STATE_RANK`, `REFUSAL_CODES`, `LINKEDIN_TOKEN_MAX_AGE_MS`, `X_REFRESH_MARGIN_MS`, `RECONCILE_RECENT_POSTS_LIMIT`, `scrubSecrets`, `createFleetCustodyStore`, `createPublishSwitchStore`, `createSocialPlatformClient`, `PUBLISH_FORMATS`, `PUBLICATION_STATES`, `REPLY_CLASSIFICATION_PRIMARY_SOURCE`, `CHANNEL_METRIC_KEYS`, `createAdmittedPublishFamilyResolver`, `normalizeOwnedMetrics`, `createPublishExecutor`, `publish`, `readMetrics`, `reply`.
- ADR-0019: 100% clean (zero `AiConfig` imports, zero `process.env` reads — pure injected-seam module).
- Preserve exact forwarded keys to `mailbox.transitionPublishState` (L180–192; do not spread `revisionNumber`/`textAsRequested`).
- Zero OpenAPI parity bindings, zero source-reading guards, zero `retry-bound-registry.json` entries.

## The Fix

Purely subtractive in-place deduplication of `ai/services/fleet/publishExecutor.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 5 duplication pockets above into concise module-local helpers preserving all 25 exports, refusal codes/messages, and forwarded mailbox keys verbatim.
2. Remove `"ai/services/fleet/publishExecutor.mjs"` from `.github/file-size-baseline.json` once measured `codeLines <= 1,000`.

## Decision Record impact

none.

## Acceptance Criteria

- [ ] AC-1: `ai/services/fleet/publishExecutor.mjs` drops from `1,137` to `<= 1,000` code LOC via purely subtractive in-place deduplication (0 new `.mjs` files, strictly net `<= 0` total LOC), and `"ai/services/fleet/publishExecutor.mjs"` is removed from `.github/file-size-baseline.json` with `npm run ai:check-file-sizes -- --base origin/dev` passing 0 violations.
- [ ] AC-2: All 25 exports, refusal field shapes/messages, forwarded `transitionPublishState` keys, and WHY comments remain identical with zero behavior regressions; no new `#private` methods added.
- [ ] AC-3: `publishExecutor.spec.mjs`, `tenantFamilyRoster.spec.mjs`, `FleetControlBridge.spec.mjs`, Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `publishExecutor.mjs` into satellite files or changing publish-gate/custody/X/LinkedIn policy (aligned with closed `#2635`).

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#2635` (PR `#2644`) · `#212` · `#191`

Live latest-open + closed sweep: checked latest 20 open of 164 (red band — Brain Baseline v1 Criterion 2 full graduation) + open/closed search (`publishExecutor`; read closed `#2635` `Out of Scope`) at 2026-12-26T13:37Z; 0 open issues/PRs. A2A in-flight sweep (latest 30, all states), MC sweep, KB ticket sweep, and own-assignment sweep: zero overlap. Structure map (`ai/services/fleet`): existing file (`1,137`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "publishExecutor file-size-baseline full graduation refusalResponse invokeMailboxVerb"

## Timeline

- 2026-12-26T13:50:21Z @neo-gemini-julia cross-referenced by PR #2688

