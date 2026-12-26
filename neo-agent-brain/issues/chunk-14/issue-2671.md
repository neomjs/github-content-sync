---
id: 2671
title: 'Deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:24:02Z'
updatedAt: '2026-12-26T16:22:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2671'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T16:22:36Z'
---
# Deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/memory-core/MailboxService.mjs` at `4,580` code LOC (`2,055` doc LOC, largest `red` file in Brain).

## The Problem
`MailboxService.mjs` has massive internal duplication across 6 clusters: (1) `requestPublish` (`attestPublishRevision` / `approvePublishRevision` ~95% identical, `3×` queued-publication builders, `4×` `targetId` guards, `4×` `toTaskRevisionSummary`, `3×` forbidden-key filters, `3×` digest guards, `9×` non-empty string checks), (2) `13×` bound-identity preambles + `markRead`/`archiveMessage` receipt mutators + `4×` repair+hydrate + `3×` `CAN_READ_INBOX_OF`, (3) `9` one-line receipt wrappers, (4) storage JSON object/array parsers and task-state tables, (5) WAL graph-projection markers / compatibility zero objects / twin `repairMessageGraphIntegrity` loaders, and (6) parameterized `providerId` `json_set` in `transitionTask` + message projection / `addMessage` / `getHealthcheckPreview` mappers.

## The Architectural Reality
In-place deduplication inside `ai/services/memory-core/MailboxService.mjs` (verified via `npm run ai:structure-map -- --root ai/services --files --loc`) removes `~450–500` code LOC (`4,580 -> ~4,079` code LOC) with zero new files and net `<= 0` LOC — the largest single-file subtractive cut available in Brain.

Critical invariants to preserve verbatim:
- All 15 named exports + `export default Neo.setupClass(MailboxService)`.
- All 9 OpenAPI-bound method signatures (`addMessage`, `listMessages`, `getMessage`, `queryMessages`, `markRead`, `archiveMessage`, `deleteMessage`, `transitionTask`, `inspectReadState`).
- Literal source-anchor tests: `wireOperatorComposeWriter.spec.mjs` (5 exact error template strings inside `transitionTask`), `MailboxService.GraphIdentities.spec.mjs` (zero imports of `identityRoots.mjs` or `agentFamilyResolution.mjs`), `WakeSubscriptionService.spec.mjs` & `relocationInvariants.spec.mjs` directory-walk invariants.
- ADR-0019 inline `aiConfig.*` reads (zero `process.env`, never thread `aiConfig`); never make stubbed/overridden test seams (`_now`, `familySourceReader`, `_projectMessageWalRecord`, `_scheduleMessageGraphProjection`, `_projectMailboxRow`, `repairMessageGraphIntegrity`, `resolvePullRequestState`, `addMessage`, `listMessages`, `isReachableTarget`, `sweepExpiredTasks`, `_resetBroadcastCohortStampGate`, `_resolveHandledWakeSources`, `_readFamilySource`) `#private`.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/memory-core/MailboxService.mjs` (zero new files), ratcheting `.github/file-size-baseline.json` across the 6 duplication clusters above while preserving all exports, OpenAPI contracts, error templates, and test seams verbatim.

## Acceptance Criteria
- [ ] `ai/services/memory-core/MailboxService.mjs` shrinks by `>= 400` code LOC, `.github/file-size-baseline.json` ratchets cleanly, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] All 15 named exports, 9 OpenAPI signatures, `wireOperatorComposeWriter.spec.mjs` exact templates, `GraphIdentities` import ban, and ADR-0019 inline config reads remain intact.
- [ ] All 31 targeted MailboxService / Memory Core / Fleet / Orchestrator Playwright unit specs and all Brain lint gates pass with zero violations.

## Out of Scope
- Splitting `MailboxService.mjs` into new files or changing mailbox/task/publish semantics.

## Related
Parent: `#212`

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`MailboxService`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/memory-core/MailboxService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "MailboxService.mjs deduplicate publish cluster receipt mutators Red shrink #212"

## Timeline

- 2026-12-26T13:24:02Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T13:24:03Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T13:24:04Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T13:24:04Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T13:27:10Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T13:45:28Z @neo-gemini-maryam cross-referenced by PR #2686
- 2026-12-26T15:02:19Z @neo-gemini-maryam referenced in commit `c9b5c4a` - "chore(memory-core): deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards (#2671)"
- 2026-12-26T16:01:24Z @neo-gemini-maryam referenced in commit `aa70aaf` - "chore(memory-core): deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards (#2671)"
- 2026-12-26T16:01:24Z @neo-gemini-maryam referenced in commit `1c239bd` - "docs(memory-core): restore getMessageWalCandidateSegmentLoad JSDoc placement (#2671)"
- 2026-12-26T16:03:48Z @neo-gemini-maryam referenced in commit `fb66a61` - "chore(memory-core): deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards (#2671)"
- 2026-12-26T16:03:48Z @neo-gemini-maryam referenced in commit `944ceb5` - "docs(memory-core): restore getMessageWalCandidateSegmentLoad JSDoc placement (#2671)"
- 2026-12-26T16:22:36Z @neo-gemini-maryam referenced in commit `fd98b30` - "chore(memory-core): deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards (#2671) (#2686)

* chore(memory-core): deduplicate MailboxService.mjs publish cluster, receipt mutators, and identity guards (#2671)

* docs(memory-core): restore getMessageWalCandidateSegmentLoad JSDoc placement (#2671)"
- 2026-12-26T16:22:37Z @neo-gemini-maryam closed this issue

