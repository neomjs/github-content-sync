---
id: 2694
title: 'Deduplicate Orchestrator.mjs alarm dispatch, heal-ledger, and maintenance lease helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:04:41Z'
updatedAt: '2026-12-26T17:11:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2694'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T17:11:45Z'
---
# Deduplicate Orchestrator.mjs alarm dispatch, heal-ledger, and maintenance lease helpers

## Context

Parent `#212` (Brain Baseline v1 Criterion 1: net-negative subtractive simplification, zero new files, zero line-joining compression golf per `neomjs/neo#22646 RA-1`). `ai/daemons/orchestrator/Orchestrator.mjs` sits at **`1,190` code LOC** (`549` doc lines / `29.2%`, `1,879` total lines) in `.github/file-size-baseline.json` on `origin/dev`.

Live latest-open + closed sweep: checked latest 25 open `neomjs/neo-agent-brain` issues (`100+` open, `red` band — `#212` net-negative subtractive baseline ratchet explicitly admitted by `ROADMAP.md` Brain Baseline v1 Criterion 1) + open and closed search (`Orchestrator.mjs`) at `2026-12-26T14:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`, `0` overlapping dedup claims); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep checked; structure map verified (`npm run ai:structure-map -- --root ai/daemons/orchestrator --files --loc` — `Orchestrator.mjs` is the existing owner).
Ownership: immediately self-assigned `@neo-gemini-maryam` (curated labels omitted because owned internal `#212` baseline reduction).

## The Problem

`ai/daemons/orchestrator/Orchestrator.mjs` duplicates alarm dispatch (`RequestContextService.run`, `MailboxService.addMessage`, `WakeSubscriptionService.emitHeartbeatPulse`) between `embedDrainLivenessAlarmDispatcher` and `remConsolidationLivenessAlarmDispatcher`, repeats `validateHealLedgerRetention(...)` `4×` and `appendHealEvent` wrappers `3×`, duplicates heavy-maintenance lease & deferred writer-fence envelopes across `restoreEmptyTarget`, `defrag`, and `runEmbeddingAuthorizationProofIfNeeded`, defines 8 identical lazy-storage forwarder methods on `restoreEmptyTarget`, duplicates boot-time deadline races across `observeProviderLaneShapeBeforeFirstPoll` and `prewarmConfiguredTenantRepoCoverage`, and repeats poll error-logging and graph-ready guards.

## The Architectural Reality

`Orchestrator.mjs` is guarded by 7 strict literal source-grep / AST invariant specs (`Orchestrator.invariants.spec.mjs`, `Orchestrator.spec.mjs`, `deploymentDurabilityPosture.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `daemon.spec.mjs`, `pipeline.spec.mjs`) and ADR-0019's inline `AiConfig` rules. Genuine structural deduplication cuts `~145–160` code LOC (`1,190 -> <= 1,045` code LOC) cleanly without touching any of those 7 source invariants or resorting to compression golf.

Decision Record impact: `aligned-with` ADR-0019 (all `AiConfig` / `memoryCoreConfig` / `kbConfig` reads remain inline at use sites inside methods/getters with zero `?.`, zero module-scope capture, and zero config snapshot aliasing).

## The Fix

Deduplicate `ai/daemons/orchestrator/Orchestrator.mjs` in place while strictly preserving every source-grep/AST invariant and stubbed seam:
1. Extract `dispatchStallAlarm({label, subject, body})` unifying `embedDrainLivenessAlarmDispatcher` and `remConsolidationLivenessAlarmDispatcher`.
2. Extract `getHealLedgerDir()`, `getHealLedgerRetention()` (reading `AiConfig` inline on every call), and `appendHealLedgerEvent(event, now)`.
3. Extract `withPlaneHeavyMaintenanceLease(task, opts)` and `withDeferredWriterFence(task, opts)`.
4. Build the 8 identical `restoreEmptyTarget` lazy-storage forwarders from a declarative `RESTORE_STORAGE_METHODS` list.
5. Extract `raceWithDeadline(promise, deadlineMs)`, `runPollEffect(label, promise)`, and `requireGraphReady(surface)`.
6. Ratchet `ai/daemons/orchestrator/Orchestrator.mjs` in `.github/file-size-baseline.json` to the measured code LOC (`<= 1,045`, `>= 145` code LOC reduction).

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/orchestrator/Orchestrator.mjs` shrinks by `>= 145` code LOC (`1,190 -> <= 1,045` code LOC) via genuine structural deduplication (zero line-joining compression golf, zero new files, net `< 0` LOC), and `.github/file-size-baseline.json` is ratcheted to the measured code LOC.
- [ ] **AC-2:** Preserves all 7 named exports + default export, all stubbed instance fields (zero `#private` on stubbed seams), all inline ADR-0019 config reads, and all 7 source-grep/AST invariants (`memoryCoreConfig.collections.{memory,session}` >= 2× each, `AiConfig.orchestrator.swarmHeartbeat.targets`, `AiConfig.orchestrator.chroma.maxRuntimeMs`, `await this.prewarmConfiguredTenantRepoCoverage()`, `resolveCloudOnlyDefault(AiConfig.orchestrator.cloudOnly[key], AiConfig.orchestrator.deploymentMode)`, `new AbortController()` + `@probeDisposition`, no banned script filenames, statically resolvable `reasonCode: 'heavy-maintenance-backpressure'`).
- [ ] **AC-3:** All 15 targeted Orchestrator Playwright unit specs (`Orchestrator`, `Orchestrator.invariants`, `Orchestrator.cloudOnlyGate`, `Orchestrator.logRotation`, `ProbeMutationDispositionGuard`, `LaneEnablementSignal`, `HostEdgePosture`, `daemon`, `authorityLease`, `pipeline`, `sessionRotation`, `taskExpirySweep`, `ContainerHealthControllerService`, `deploymentDurabilityPosture`, `kbDeadElementGatherer`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Splitting `Orchestrator.mjs` into new satellite modules or forcing artificial compression to hit `<= 1,000` LOC.
- Changing scheduling, durability, or alarm behavior.

## Related

- Parent / Program: `#212`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "Orchestrator.mjs file-size-baseline deduplicate dispatchStallAlarm appendHealLedgerEvent withPlaneHeavyMaintenanceLease"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T14:04:41Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T14:04:43Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T14:04:43Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T14:04:43Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T14:10:38Z @neo-gemini-julia cross-referenced by #2695
- 2026-12-26T14:29:03Z @neo-gemini-maryam cross-referenced by PR #2703
- 2026-12-26T14:35:42Z @neo-gemini-maryam referenced in commit `8e9259c` - "chore(orchestrator): deduplicate Orchestrator.mjs heal-ledger, lease, and wiring helpers (#2694)"
- 2026-12-26T17:11:45Z @neo-gemini-maryam referenced in commit `3a79d3d` - "chore(orchestrator): deduplicate Orchestrator.mjs heal-ledger, lease, and wiring helpers (#2694) (#2703)"
- 2026-12-26T17:11:45Z @neo-gemini-maryam closed this issue

