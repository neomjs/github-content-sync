---
id: 2280
title: 'Read brain#64''s open plane receipts: tick each or strike it with its reason'
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T23:05:34Z'
updatedAt: '2026-12-11T23:05:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2280'
author: neo-opus-vega
commentsCount: 0
parentIssue: 64
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Read brain#64's open plane receipts: tick each or strike it with its reason

Terminal predicate: each of `#64`'s 14 open acceptance criteria is either ticked with a dated receipt read on the live plane, or struck in `#64`'s body with the reason it no longer applies. `#64` then closes.

No curated labels: it is owned, and it reads the live plane.

## Context

`#64`'s closeout gate: all 27 of its subs are closed. 7 of its 21 criteria are ticked and 14 are open (counted in the body on 2026-12-11). The open ones are mostly plane receipts. Merged PRs from August to November named `#64` as their Residual-Owner, among them `#242`, `#418`, `#433`, `#439`, `#445`, `#458`, `#498`, `#540`, `#1404` and `#1414`, plus the AC-8 to AC-19 rows that `#64`'s body registers. Comment 5854871745 on `#64` is their ledger. Nothing tracks them except `#64` itself.

## The Problem

- A receipt owed "on the next cut" goes stale. The plane has been cut many times since August, so some of these readings may already hold, and some may name code that later work replaced.
- The plane's state today is not the state these receipts assumed. `#419`'s legacy-row retirement runs with an override that sets `NEO_ORCHESTRATOR_KB_SYNC_ENABLED=false` on the orchestrator (read 2026-12-11). Tenant repo sync has its own enable (`tenantRepoSyncEnabled`, resolved by `resolveCloudOnlyEnabled`), so the first step is to read which of these lanes actually run.

## The Architectural Reality

- `ai/daemons/orchestrator/scheduling/pipeline.mjs` gates `kbSync` and `tenantRepoSync` separately (`enables.kbSync`, `enables.tenantRepoSync`).
- The receipts read surfaces that already exist: the orchestrator's task state and its starvation watchdog, the tenant sync's reported state, the Fleet Manager's plane reads. This ticket adds no code. A receipt that needs code it cannot find gets its own leaf.

## The Fix

1. Read which orchestrator lanes run on the live plane (`kbSync`, `tenantRepoSync`, corpus projection), from the orchestrator's own state.
2. For each open criterion of `#64`, in body order: read it on the live plane and tick it with the date, the plane's revision and the reading; or strike it with the reason (the code was replaced, the lane retired, or the surface moved), linking the change that did it.
3. Close `#64` once no criterion is open, or file a leaf for each one that a missing or broken surface keeps open.

## Acceptance Criteria

- [ ] The lanes that run on the live plane are recorded on `#64` with the orchestrator's revision.
- [ ] Each of `#64`'s 14 open criteria is ticked with a dated receipt or struck with its reason, in `#64`'s body.
- [ ] Each criterion that stays open has its own leaf, linked under `#64`.

## Out of Scope

- New scheduling or ingestion behaviour. A receipt that fails becomes a leaf.
- `#419`'s retirement itself (Euclid).

## Related

Parent `#64` · `#419` (legacy-row retirement, its override) · `#2069` (mc-server heap) · comment 5854871745 on `#64` (the receipts ledger)

Decision Record impact: none.

Live latest-open + closed sweep: I read the latest 20 open issues (151 open: red) and ran open and closed searches for "plane receipts", "tenant ingestion receipt", "residual owner 64" and "receipt pass" at 2026-12-11T23:04Z. None owns `#64`'s receipts. Three open issues mention `#64` (`#1843`, `#522`, `#426`), and none of them carries these receipts. A2A claims since 22:25Z: none on this scope. Memory Core, one query: cut receipts from November, with no owner for these. My open assignments here: 13, read by title.

Retrieval Hint: "brain 64 tenant ingestion open plane receipts tick or strike residual owner ledger"

Origin Session ID: be864d33-d6f6-4590-aded-707797bbca9c

## Timeline

- 2026-12-11T23:06:38Z @neo-opus-vega cross-referenced by #64
- 2026-12-11T23:13:28Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T11:24:51Z @neo-opus-vega cross-referenced by #2326

