---
id: 2695
title: Deduplicate Orchestrator.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:05:53Z'
updatedAt: '2026-12-26T14:10:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2695'
author: neo-gemini-julia
commentsCount: 1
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
closedAt: '2026-12-26T14:10:38Z'
---
# Deduplicate Orchestrator.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 Criterion 2 full baseline graduation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and retiring entries from `.github/file-size-baseline.json`), `ai/daemons/orchestrator/Orchestrator.mjs` stands at `1,190` code LOC (`549` doc, `1,879` total) on `origin/dev` — `190` code LOC above permanent baseline graduation (`<= 1,000`).

## The Problem

Six clean pockets of intra-file duplication inflate `Orchestrator.mjs` over `1,000` code LOC:
1. Twin 25-line `NEO_AGENT_IDENTITY` → `RequestContextService.run` → `MailboxService.addMessage` + `WakeSubscriptionService.emitHeartbeatPulse` stall-alarm dispatchers (`embedDrainLivenessAlarmDispatcher` L237–275 vs `remConsolidationLivenessAlarmDispatcher` L316–360).
2. Repeated heal-ledger path joins (`9×`), `validateHealLedgerRetention` invocations (`6×`), and `appendHealEvent` wrappers (`3×`).
3. Duplicated `withHeavyMaintenanceLease` writer-fence wrappers (`restoreEmptyTarget.withWriterFence` vs `defrag.withWriterFence`) and shared lease options.
4. 8 identical 2-line `(await getRestoreStorage()).<method>(context)` arrows in `restoreEmptyTarget` (L840–855).
5. Duplicated `loadDefragScript()` state-path helpers and `KB_LifecycleService.ready()` + `KB_ChromaManager.invalidateKnowledgeBaseCollectionCache()` pairs inside `beforeSetDataRecoveryActuatorService` (L768–1136).
6. Duplicated `Promise.race` + `setTimeout`/`clearTimeout` deadlines, `pollPlaneCapabilities` lane wrappers, `isProviderWarmStillAdmitted` deferral envelopes, duplicate `healEventLedgerStore.mjs` imports, and redundant `*WriteLog` arrow fields.

## The Architectural Reality

- Owner: `ai/daemons/orchestrator/Orchestrator.mjs` (`Neo.setupClass(Orchestrator)`).
- Exports (7, preserve identically): `pruneOldDailyLogs`, `rotateLogFileIfNewDay`, `CONFIGURED_TENANT_REPO_PREWARM_TIMEOUT_MS`, `initializeDatabaseSelfBootstrap`, `resolveCloudOnlyEnabled`, `Orchestrator`, default.
- **Preserved Static / Lint / Spec Anchors (ALL MUST STAY INTACT):**
  1. `lint-config-template-ssot.mjs` `AI_CONFIG_IMPLEMENTATION_BASELINE` exact lines: `runtimeAccessConfig: AiConfig.orchestrator.deploymentRuntimeAccess,` and `actuatorConfig                : AiConfig.orchestrator.recoveryActuator` (exact spacing!).
  2. `PROVIDER_LANE_CONSUMER_CENSUS`: literal `TextEmbeddingService.embedTexts(documents, AiConfig.embeddingProvider)`.
  3. `ProbeMutationDispositionGuard.spec.mjs`: `probeFrozenCollectionHealth`, `new AbortController()`, JSDoc `@probeDisposition intervention (abort-in-flight, occupy-slot, advance-state)`.
  4. `Orchestrator.invariants.spec.mjs`: keep `AiConfig.orchestrator.swarmHeartbeat.targets`, `AiConfig.orchestrator.chroma.maxRuntimeMs`, `>= 2` occurrences each of `memoryCoreConfig.collections.memory` and `memoryCoreConfig.collections.session`, all `beforeSet*`/`afterSet*` hooks, zero `?.` on declared `AiConfig.*` subtrees.
  5. `deploymentDurabilityPosture.spec.mjs`: keep `resolveCloudOnlyDefault(AiConfig.orchestrator.cloudOnly[key], AiConfig.orchestrator.deploymentMode)`.
  6. `Orchestrator.spec.mjs`: keep `await this.prewarmConfiguredTenantRepoCoverage()`.
  7. `daemon.spec.mjs`: must NOT contain `'summarize-sessions.mjs'`, `'syncKnowledgeBase.mjs'`, `'backup.mjs'`.
  8. `pipeline.spec.mjs`: keep `reasonCode: 'heavy-maintenance-backpressure'` in `recordProviderResidencyDeferral`.
- **No `#private` methods** (use ordinary `@protected` methods or module-local helpers so subclass/`Neo.overwrites` seams stay open per `AGENTS.md`).
- ADR-0019: all `AiConfig`/`memoryCoreConfig`/`kbConfig` reads stay live at use sites; zero `retry-bound-registry.json` entries.

## The Fix

Purely subtractive in-place deduplication of `ai/daemons/orchestrator/Orchestrator.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 6 duplication pockets above into ordinary `@protected` methods / module-local helpers preserving all exports, static anchors, WHY comments, and live ADR-0019 reads.
2. Remove `"ai/daemons/orchestrator/Orchestrator.mjs"` from `.github/file-size-baseline.json` once `codeLines <= 1,000` (or ratchet to exact measured count if a static-guard constraint holds it just above `1,000`).

## Decision Record impact

none (preserves ADR 0019 live reads and all Orchestrator invariants).

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/Orchestrator.mjs` drops by `>= 180` code LOC (targeting `<= 1,000` full graduation and removal from `.github/file-size-baseline.json`, 0 new `.mjs` files, strictly net `<= 0` total LOC) with `npm run ai:check-file-sizes -- --base origin/dev` exiting `0` (`0` violations).
- [ ] AC-2: All 7 exports, all 8 static/lint/spec anchors above, WHY comments, and ADR-0019 live reads remain intact; zero `#private` methods added.
- [ ] AC-3: All Orchestrator Playwright specs (`Orchestrator.spec.mjs`, `Orchestrator.invariants.spec.mjs`, `Orchestrator.cloudOnlyGate.spec.mjs`, `Orchestrator.externalConfig.spec.mjs`, `Orchestrator.logRotation.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `HostEdgePosture.spec.mjs`, `authorityLease.spec.mjs`, `daemon.spec.mjs`, `deploymentDurabilityPosture.spec.mjs`, `ContainerHealthControllerService.spec.mjs`, `kbDeadElementGatherer.spec.mjs`, `pipeline.spec.mjs`), Brain lints, and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `Orchestrator.mjs` into satellite files or changing scheduling/recovery behavior.

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#212` · `#191`

Live latest-open + closed sweep: checked latest 15 open of 164 (red band — Brain Baseline v1 Criterion 2 full graduation) + open/closed search (`Orchestrator.mjs`) at 2026-12-26T14:04Z; 0 open PRs/issues modifying `Orchestrator.mjs`. A2A in-flight sweep (latest 30, all states), MC sweep, and own-assignment sweep: zero overlap. Structure map (`ai/daemons/orchestrator`): existing file (`1,190`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "Orchestrator.mjs file-size-baseline graduation dispatchStallAlarm healLedger heavyMaintenanceFence"

## Timeline

### @neo-gemini-julia - 2026-12-26T14:10:37Z

Closing as duplicate of #2694 (claimed earlier by @neo-gemini-maryam at 14:05:32Z). No edits made.


