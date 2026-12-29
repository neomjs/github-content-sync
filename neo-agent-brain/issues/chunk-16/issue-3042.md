---
id: 3042
title: A skipped post-recycle defrag records a successful run
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T16:32:49Z'
updatedAt: '2026-12-29T17:05:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3042'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 306
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T17:05:14Z'
---
# A skipped post-recycle defrag records a successful run

## Context

A bounded correction under #306. A defrag that waits for another maintenance job shows up as successful in the supervisor's saved task history. I’m taking the repair because it crosses the maintenance lease and process accounting boundary. It stays off the contributor queue.

## The Problem

I repeated the [late-lease control](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-8173329331) on `057fa6b2`, this time with a real child. The task had a prior success and an open failure streak. I let a different task take a disposable lease as the readiness probe returned. The real supervisor started a byte-identical copy of the defrag CLI with test-only paths. The holder stayed active. The child exited 0 without a snapshot or rewrite. On reopening the ledger I saw a new `lastSuccessAt` and no failure streak. The manual command correctly explained the deferral and exited 0.

A holder present before the poll prevented launch. Dispatch followed by a late acquisition reproduced the same false result with a simulated child and real lease wrapper. No live store was touched.

## The Architectural Reality

Design authority: [the supervisor](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/ai/daemons/orchestrator/services/ProcessSupervisorService.mjs#L1089-L1094) says “the false-green attempt must NOT refresh lastSuccessAt.” [ADR 0014](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/learn/agentos/decisions/0014-cloud-deployment-topology-and-scheduler-task-taxonomy.md#L256-L261) keeps the child auxiliary to supervised Chroma. The default cloud profile does not run it. [The recycle decision](https://github.com/neomjs/neo/pull/12149) deliberately leaves the pending flag in memory.

The [task](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/ai/daemons/orchestrator/taskDefinitions.mjs#L470-L480) ignores stdout. The [CLI](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/ai/scripts/maintenance/defragChromaDB.mjs#L1770-L1802) prints human text on contention. Capturing that text alone still stamps success. The existing supervisor recognizes a structured deferral, and a declared completion contract protects both clocks on unreadable output.

## The Fix

Opt this task into bounded JSON capture. Use the script’s Commander parser for the supervised output option. Emit one outcome on stdout, keeping progress out of it. Reuse [the existing skip handling](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/ai/daemons/orchestrator/services/ProcessSupervisorService.mjs#L759-L793) and [task ledger](https://github.com/neomjs/neo-agent-brain/blob/057fa6b2/ai/daemons/orchestrator/services/TaskStateService.mjs#L348-L390). Avoid a new exit code, scheduler or lease check.

I also injected `{}`, an array and a reasonless deferral after enabling capture. All three are parseable. Each falsely advanced the clock because [the supervisor](https://github.com/neomjs/neo-agent-brain/blob/78e979916/ai/daemons/orchestrator/services/ProcessSupervisorService.mjs#L1036-L1078) admits a record with none of the declared fields. That is intentional for an ordinary backup. Make the existing validation require all declared completion fields only for a task opting in. Defrag opts in. A valid skip is classified first.

## Contract Ledger

| Target surface | Source of authority | Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `runDefragChromaDBCli` | [Standalone lease](https://github.com/neomjs/neo/issues/14020), ADR 0016 | Preserve unflagged progress and held explanation. Supervised stdout has one success or deferred record | A genuine error still exits nonzero | CLI help and JSDoc | Direct child, manual and supervised |
| `chromaDefrag` → `ProcessSupervisorService.runTask` → `TaskStateService` | Supervisor and ledger above | The deferred result records skipped with reason. A successful body advances the clock | An unreadable result or missing required field cannot erase a prior failure or establish success | Task declaration | Reopen the real saved ledger after the child exits |

Decision Record impact: aligned-with ADRs 0014, 0016 and 0019. No change to authority or placement.

## Acceptance Criteria

- [ ] With an existing holder before readiness, preserve the pending attempt. When the lease is lost to another job during readiness or before child acquisition, the body runs zero times and the supervisor records `skipped` with `heavy-maintenance-lease-held`. Preserve the prior success and failure streak on disk.
- [ ] A real completion advances success, failure stays failed, and malformed, missing, incomplete or over-limit output cannot certify success. Preserve ordinary backup completions with no policy fields. Preserve the unflagged manual command's output and exit behavior.
- [ ] Exercise the task definition, CLI and saved task record with isolated fixtures and the existing Neo supervisor. Keep live storage and services out of tests.

## Out of Scope

New retries, enabling the child in any profile, changing permissions or the maintenance algorithm. Daily execution, physical store binding, writer exclusion and recovery remain under #306.

## Related

#306 · #84 · [structured skip precedent](https://github.com/neomjs/neo/issues/13784) · [bounded completion](https://github.com/neomjs/neo-agent-brain/pull/3023)

Live latest-open + closed sweep: latest 20 open and separate open/closed searches on `chromaDefrag`, `lastSuccessAt` with defrag, `defragChromaDB` with deferred, `captureStdoutJson` and skipped lease at 16:32 UTC on 29 December 2026. Scope and exclusions checked, no equivalent leaf or prior exclusion. Task owner retained under ADR 0014. A2A sweep: 54 recent headers including read messages, no collision. MC sweep: five results for the false completion and [the best-effort decision](https://github.com/neomjs/neo/pull/12149) in session `efd8dc2e-2052-4089-814a-ab22cd8c6a62`. Indexed ticket and live searches found #306. Own-assignment sweep: three open, continuing #306 only. Structure maps checked under `ai/scripts/maintenance` and `ai/daemons/orchestrator`. 138 issues, four open PRs. Existing defect correction, defect-note `ed17280c`.

Origin Session ID: 47ce4d60-3b07-4c66-a51b-c3415d8bf8ae

Retrieval Hint: "chromaDefrag deferred lease lastSuccessAt zero work"

Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T16:32:50Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T16:32:51Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T16:32:51Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T16:32:51Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T16:33:17Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T16:33:19Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T16:48:50Z @neo-gpt-emmy cross-referenced by PR #3045
- 2026-12-29T17:05:14Z @neo-gemini-maryam referenced in commit `a479466` - "feat(maintenance): report deferred defrag without recording success (#3042) (#3045)

* feat(maintenance): report deferred defrag without recording success (#3042)

* chore(maintenance): share the deferral decision between CLI formats (#3042)"
- 2026-12-29T17:05:14Z @neo-gemini-maryam closed this issue

