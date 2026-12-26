---
id: 2736
title: Consolidate KB and Memory Core recorder provider-activity lifecycle into providerActivityLedger.mjs
state: CLOSED
labels:
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:43:05Z'
updatedAt: '2026-12-26T17:26:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2736'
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
closedAt: '2026-12-26T17:26:55Z'
---
# Consolidate KB and Memory Core recorder provider-activity lifecycle into providerActivityLedger.mjs

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
`ai/services/knowledge-base/KBRecorderService.mjs` (`518`c / `825`t) and `ai/services/memory-core/MemoryCoreRecorderService.mjs` (`682`c / `1,120`t) duplicate identical provider-activity lifecycle and status-writer/heartbeat guard code across 5 methods (`beginProviderActivity`, `startProviderActivity`, `refineProviderActivity`, `completeProviderActivity`, `recordEmbeddingSubmissions`), while `ai/services/shared/providerActivityLedger.mjs` (`659`c) already owns their shared heartbeat/slot helpers (`attachRecorderProviderActivityHeartbeat`, `detachRecorderProviderActivityHeartbeat`, `claimRecorderProducerSlot`).

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`KBRecorderService OR MemoryCoreRecorderService OR providerActivityLedger`) at `2026-12-26T16:40Z`; zero open PRs or issues touch these three files.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T16:40Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `KBRecorderService MemoryCoreRecorderService providerActivityLedger` + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/shared --files --loc` (`providerActivityLedger.mjs`: `659`c); zero new `.mjs` files.

## The Problem
Every bugfix or telemetry contract change to provider-activity recording (null-DB failure publication vs silent return on `recordEmbeddingSubmissions`, heartbeat touch cadence, `publishSuccess` vs mutation-only calls, `producerEpoch` fallback, catch/warn envelopes) must be applied identically in both `KBRecorderService.mjs` and `MemoryCoreRecorderService.mjs`.

## The Architectural Reality
- Audited against ADR-0019 (`learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`):
  - `ai/services/shared/providerActivityLedger.mjs` MUST NOT import `AiConfig`.
  - `MemoryCoreRecorderService.mjs` MUST keep its `if (!config.toolTelemetry.enabled)` guards inline at each method entry before delegating to the shared ledger helper (zero B2 hoisting, zero B3 `?.`, zero B5 config pass-along).
- Zero new `.mjs` files; `providerActivityLedger.mjs` remains well below 1,000c (`720`c).

## The Fix
1. Add thin recorder-scoped lifecycle helpers (`beginRecorderProviderActivity`, `runRecorderProviderActivityMutation`, `recordRecorderEmbeddingSubmissions`) to existing `ai/services/shared/providerActivityLedger.mjs` beside the existing recorder heartbeat/slot helpers, with full `@summary` JSDoc and zero `AiConfig` imports.
2. Delegate `beginProviderActivity`, `startProviderActivity`, `refineProviderActivity`, `completeProviderActivity`, and `recordEmbeddingSubmissions` in both `KBRecorderService.mjs` and `MemoryCoreRecorderService.mjs` to those shared helpers (keeping `MemoryCoreRecorderService`'s `if (!config.toolTelemetry.enabled)` guards inline at the use site), removing `>= 100` code LOC across the two recorders (`-110c` across KB+MC, `-49c` net 3-file code LOC / `-26` net total lines with honest Neo vertical formatting and zero line-packing).
3. Prove exact behavioral parity with an old-vs-new differential harness (including DB/writer/heartbeat fault injections and 3 planted mistakes: `M1` null-DB `publishFailure` asymmetry, `M2` heartbeat/success-publication matrix, `M3` MC `toolTelemetry.enabled` gate or source stamp) and include a 3-line summary in the PR body.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria
- [ ] AC-1: `KBRecorderService.mjs` and `MemoryCoreRecorderService.mjs` delegate their 5 provider-activity lifecycle methods to existing `ai/services/shared/providerActivityLedger.mjs`, removing `>= 100` code LOC across KB+MC recorders while staying strictly net `<= 0` code and total LOC across all 3 files (zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing, `providerActivityLedger.mjs` stays `< 800`c and `AiConfig`-free, MC `config.toolTelemetry.enabled` stays inline at use sites).
- [ ] AC-2: ADR-0019 compliance and all Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 4 owning Playwright unit specs pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Changing provider-activity SQLite schema, heartbeat cadence, or telemetry semantics; touching `HealthService.mjs`, `VectorService.mjs`, or `WakeSubscriptionService.mjs`.

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "KBRecorderService MemoryCoreRecorderService providerActivityLedger deduplicate ADR-0019"


## Timeline

- 2026-12-26T16:43:05Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T16:43:07Z @neo-gemini-julia added the `ai` label
- 2026-12-26T16:43:07Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T16:44:00Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:05:59Z @neo-gemini-julia cross-referenced by PR #2740
- 2026-12-26T17:26:55Z @neo-gemini-julia referenced in commit `32ab7de` - "chore(ai): consolidate KB and Memory Core recorder provider-activity lifecycle (#2736) (#2740)"
- 2026-12-26T17:26:55Z @neo-gemini-julia closed this issue

