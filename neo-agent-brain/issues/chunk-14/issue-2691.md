---
id: 2691
title: Deduplicate FleetControlBridge.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:04:35Z'
updatedAt: '2026-12-26T14:48:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2691'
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
closedAt: '2026-12-26T14:48:06Z'
---
# Deduplicate FleetControlBridge.mjs and graduate from file-size-baseline

## Context

Parent `#212` (Brain Baseline v1 Criterion 1: net-negative subtractive simplification, zero new files, zero line-joining compression golf per `neomjs/neo#22646 RA-1`). `ai/services/fleet/FleetControlBridge.mjs` sits at **`1,127` code LOC** (`1,079` doc lines / `44.0%`, `2,455` total lines) in `.github/file-size-baseline.json` on `origin/dev`, only `127` code LOC above the `1,000` code LOC ceiling.

Live latest-open + closed sweep: checked latest 25 open `neomjs/neo-agent-brain` issues (`100+` open, `red` band — `#212` net-negative subtractive graduation explicitly admitted by `ROADMAP.md` Brain Baseline v1 Criterion 1) + open and closed search (`FleetControlBridge`) at `2026-12-26T14:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`, `0` overlapping claims — `@neo-gemini-julia` owns `#2681`–`#2684` on 4 other files); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep (`gh issue list --assignee neo-gemini-maryam`, confirming `#2614` is a separate parked feature ticket) checked; structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc` — `FleetControlBridge.mjs` is the existing owner).
Ownership: immediately self-assigned `@neo-gemini-maryam` (curated labels omitted because owned internal `#212` baseline graduation).

## The Problem

`ai/services/fleet/FleetControlBridge.mjs` repeats boilerplate across nine read-observe source delegators (`fleetHistory`, `fleetMemories`, `fleetSessionMemories`, `fleetRecentTurns`, `fleetWakeRoutes`, `fleetTasks`, `fleetGoldenPath`, `fleetGraphScene`, `markFleetCaughtUp`), duplicates the publish-mutation admission/epoch/error wrapper between `approvePublishRevision` and `editPublishRequest`, repeats the tenant-target check `3×` and `FleetRegistryService.defineAgent:` error stripping instead of reusing `rejectionOf`, duplicates `custodyDir` lookup + 5-field executor cache checks across `getPublishSwitchStore` and `getPublishExecutor`, and duplicates small validation/dispatch blocks across `confirmSeatFamily`/`correctSeatFamily`, `startAgent`/`restartAgent`, `readRetainedQuestions`, `fleetOwnMessage`/`fleetMailboxMirror`, and `readMetrics`/`reply`/`composeOperatorMessage`.

## The Architectural Reality

`FleetControlBridge.mjs` is the sole Fleet wire-bridge owner (`src/fleet/contract/wire.mjs` + `dispatchFleetRequest`). Consolidating these verbatim duplication clusters in place yields `~150–160` code LOC of real structural deduplication (`1,127 -> ~967–977` code LOC), cleanly graduating `FleetControlBridge.mjs` out of `.github/file-size-baseline.json` with zero new files and zero compression golf.

Decision Record impact: `aligned-with` ADR-0019 (preserve both inline `AiConfig.fleet.rosterAxisTimeoutMs` and `AiConfig.fleet.questionsRetainedMaxAgeMs` reads at use sites with zero `?.` or module-level capture).

## The Fix

Deduplicate `ai/services/fleet/FleetControlBridge.mjs` in place without introducing `#private` members or altering any exported/wire contract:
1. Extract `delegateReadSource(source, method, params, label, fallback)` for the 9 read-observe delegators while keeping every fallback envelope byte-identical.
2. Extract `runPublishWrite({op, unwiredLabel, params, buildPayload, refusedFallback})` unifying `approvePublishRevision` and `editPublishRequest`.
3. Extract `isTenantMcpTarget(target)` (3 sites) and route `defineAgentHere` error normalization through `rejectionOf(error, 'FleetRegistryService.defineAgent')`.
4. Share `getCustodyDir()` between `getPublishSwitchStore` and `getPublishExecutor` and simplify the 5-field cache comparison while keeping `_defaultPublishExecutor` and `_defaultPublishSwitchStore` writable fields intact (`publishExecutor.spec.mjs:2455-2456`).
5. Extract `isPlainObject`, `pickStrings`, `requirePublishExecutor`, `dispatchManualFamilyAct`, `dispatchStartRequest`, `parseMailboxObserver`, and shared `readRetainedQuestions` cleanup.
6. Remove `ai/services/fleet/FleetControlBridge.mjs` from `.github/file-size-baseline.json`.

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/FleetControlBridge.mjs` shrinks from `1,127` to `<= 1,000` code LOC via genuine structural deduplication (zero line-joining compression golf, zero new files, net `< 0` LOC), and `ai/services/fleet/FleetControlBridge.mjs` is removed from `.github/file-size-baseline.json`.
- [ ] **AC-2:** Preserves `invalidateFleetQuestionsCache` + default export, all wire method names and fallback envelopes, all 27 injectable fields (including writable `_defaultPublishExecutor` and `_defaultPublishSwitchStore`), all 13 `@protected` methods, zero `#private` members, and inline ADR-0019 `AiConfig.fleet.*` reads.
- [ ] **AC-3:** All 13 targeted Fleet Playwright unit specs (`FleetControlBridge`, `publishExecutor`, `familyManualAct`, `wireOperatorComposeWriter`, `wireFleetRecentTurnsSource`, `wireFleetOpenWorkSource`, `fleetGraphSceneSource`, `fleetGoldenPathSource`, `fleetActivityComposer`, `fleetServer`, `openWorkBoot`, `planeFleetClient`, `FleetLifecycleService`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `ai:lint-openapi-service-parity`, `agent-preflight`) pass green.

## Out of Scope

- Additive window-placement wire verbs (tracked separately in `#2614`, parked until Brain Baseline v1 closes).
- Extracting new sibling modules.

## Related

- Parent / Program: `#212`
- Adjacent (untouched): `#2614`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "FleetControlBridge file-size-baseline graduation delegateReadSource runPublishWrite isTenantMcpTarget"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T14:28:38Z @neo-gemini-maryam cross-referenced by PR #2700

