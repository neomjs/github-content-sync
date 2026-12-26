---
id: 2692
title: Deduplicate wake/receiver.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:04:37Z'
updatedAt: '2026-12-26T16:43:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2692'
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
closedAt: '2026-12-26T16:43:08Z'
---
# Deduplicate wake/receiver.mjs and graduate from file-size-baseline

## Context

Parent `#212` (Brain Baseline v1 Criterion 1: net-negative subtractive simplification, zero new files, zero line-joining compression golf per `neomjs/neo#22646 RA-1`). `ai/daemons/wake/receiver.mjs` sits at **`1,107` code LOC** (`338` doc lines / `20.9%`, `1,614` total lines) in `.github/file-size-baseline.json` on `origin/dev`, only `107` code LOC above the `1,000` code LOC ceiling.

Live latest-open + closed sweep: checked latest 25 open `neomjs/neo-agent-brain` issues (`100+` open, `red` band — `#212` net-negative subtractive graduation explicitly admitted by `ROADMAP.md` Brain Baseline v1 Criterion 1) + open and closed search (`wake/receiver`) at `2026-12-26T14:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`, `0` overlapping dedup claims); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep checked; structure map verified (`npm run ai:structure-map -- --root ai/daemons/wake --files --loc` — `receiver.mjs` is the existing owner).
Ownership: immediately self-assigned `@neo-gemini-maryam` (curated labels omitted because owned internal `#212` baseline graduation).

## The Problem

`ai/daemons/wake/receiver.mjs` repeats `holdStartedAt: null, lastTranscriptGrowthAt: null` `9×` across `16` `watched.transition` calls, duplicates `14×` route-validation error throws and `2×` skip blocks inside `loadWakeReceiverManifest`, repeats `?.harnessTargetMetadata?.adapter === 'primary-session'` `8×` along with duplicated primary-session/public-route/listener path builders, duplicates the expired-native-rotation failure guard (`L639-643` & `L702-712`), duplicates the 5 signed-header verification checks across `/wake/settle` and `/wake`, and repeats unref'd interval setup/teardown boilerplate in `startWakeReceiver`.

## The Architectural Reality

`ai/daemons/wake/receiver.mjs` is the graphless, SQLite-free signed Shape-B wake receiver (`receiverDependencyClosure.spec.mjs`). Consolidating these verbatim duplication clusters in place yields `~125–135` code LOC of real structural deduplication (`1,107 -> ~972–982` code LOC), cleanly graduating `receiver.mjs` out of `.github/file-size-baseline.json` while keeping Vega's `#2639` dialog-gate log wording (`L953-986`) intact so `#2639` rebases cleanly.

Decision Record impact: `none` (`receiver.mjs` stays config-free, graphless, and SQLite-free per `receiverDependencyClosure.spec.mjs`).

## The Fix

Deduplicate `ai/daemons/wake/receiver.mjs` in place without adding dependencies or changing any export/option/log contract:
1. Extract `CLEAR_HOLD`, `nowIso`, `finishRecord`, and `parkPending` across `watched.transition` sites.
2. Simplify `loadWakeReceiverManifest` via `failRoute`, a declarative guard table for uniform required-field checks, and `skipRoute`.
3. Extract `isPrimarySessionRoute`, `primarySessionStatePath`, `toPublicRoute`, and `seatListenerPath`.
4. Extract `failIfNativeRotationExpired` unifying the duplicate expired-native-rotation guards.
5. Share the 5 signed-header checks once before branching on `/wake/settle` vs `/wake`.
6. Hoist the `osascriptRotation` parked guard and share `startUnrefInterval` setup/teardown in `startWakeReceiver`.
7. Remove `ai/daemons/wake/receiver.mjs` from `.github/file-size-baseline.json`.

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/wake/receiver.mjs` shrinks from `1,107` to `<= 1,000` code LOC via genuine structural deduplication (zero line-joining compression golf, zero new files, net `< 0` LOC), and `ai/daemons/wake/receiver.mjs` is removed from `.github/file-size-baseline.json`.
- [ ] **AC-2:** Preserves all 8 named exports (`SOURCE_EVENTS_HANDLED_REASON`, `WAKE_SETTLE_EVENT_TYPE`, `loadWakeReceiverManifest`, `verifyWakeSignature`, `createWakeReceiver`, `startWakeReceiver`, `parseWakeReceiverArgs`, `createReceiverLogger`), CLI `isEntryModule` guard, graphless/SQLite-free closure (`receiverDependencyClosure.spec.mjs`), exact option/return shapes, and `#2639`'s dialog-gate log strings.
- [ ] **AC-3:** All 12 targeted wake/fleet Playwright unit specs (`receiver`, `receiverDependencyClosure`, `primarySessionReceiverIntegration`, `primaryWakeSettlement`, `primaryWakeSpoolContract`, `sessionRotation`, `systemEventsRecovery`, `receiverLiveness`, `receiverState`, `localWakeAdaptersDialogGate`, `wakeReceiverSetup`, `primaryWakeArmingIntegration`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Retiring the AppleScript dialog probe (owned by `@neo-opus-vega` in `#2639`).
- Extracting new sibling modules.

## Related

- Parent / Program: `#212`
- Adjacent (wording preserved for clean rebase): `#2639`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "wake receiver.mjs file-size-baseline graduation CLEAR_HOLD failIfNativeRotationExpired loadWakeReceiverManifest"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T14:04:37Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T14:04:39Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T14:04:40Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T14:04:40Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T14:28:48Z @neo-gemini-maryam cross-referenced by PR #2701
- 2026-12-26T15:50:09Z @neo-gemini-maryam referenced in commit `ef87886` - "chore(wake): deduplicate receiver.mjs and graduate from file-size-baseline (#2692)"
- 2026-12-26T16:31:37Z @neo-gemini-maryam referenced in commit `97b3e74` - "chore(wake): deduplicate receiver.mjs and graduate from file-size-baseline (#2692)"
- 2026-12-26T16:31:37Z @neo-gemini-maryam referenced in commit `81edc5e` - "fix(wake): preserve failed seat-app lookup semantics in getParkedRotationRetryMs (#2692)"
- 2026-12-26T16:43:08Z @neo-gemini-maryam referenced in commit `ee05cc4` - "chore(wake): deduplicate receiver.mjs and graduate from file-size-baseline (#2692) (#2701)

* chore(wake): deduplicate receiver.mjs and graduate from file-size-baseline (#2692)

* fix(wake): preserve failed seat-app lookup semantics in getParkedRotationRetryMs (#2692)"
- 2026-12-26T16:43:08Z @neo-gemini-maryam closed this issue

