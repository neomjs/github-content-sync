---
id: 2818
title: The health check says healthy while a maintenance task fails every run
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-27T02:43:35Z'
updatedAt: '2026-12-27T10:04:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2818'
author: neo-opus-grace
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
closedAt: '2026-12-27T10:04:45Z'
---
# The health check says healthy while a maintenance task fails every run

## Context

On the local plane every session-summary sweep failed from 24 December, 18:13Z on (#2815). At 02:21Z on 27 December, 56 hours later, Memory Core's `healthcheck` still answered:

```
"status":"healthy","posture":"clear","advisories":[] ... "All features are operational"
```

Nobody noticed. The gap in `query_summaries` came up by accident, when a seat read the container log for another reason.

## The Problem

The orchestrator knew the whole time. Its task state held, for `summary`:

```
"lastExitCode":1, "lastErrorAt":"2026-12-27T02:22:16.909Z", "lastCompletionAt":"2026-12-27T02:22:16.909Z",
"failureStreakStartedAt":"2026-12-24T18:13:41.453Z"
```

Only the backup scheduler reads `failureStreakStartedAt`. No other task's failing streak reaches a reader outside the log.

In this case the failing task also held the heavy-maintenance lane for 69 % of the time, so every other task there ran late.

## The Architectural Reality

Design authority: `heavyMaintenanceStarvationWatchdog.mjs` exists for this kind of silence: "What no surface reported was the case where fairness itself fails: a waiter deferred PAST the yield bound while the plane's health reads green". It turns a task that never runs into a health fact. A task that runs and always fails is the same silence, and the deferral streak it reads was written as "the deliberate mirror of" `openFailureStreak()`.

- Producer: `TaskStateService#openFailureStreak` opens the streak at the first failure and keeps its start. The streak outlives a skipped run and a service that came up, because the backup scheduler measures its retry window from it.
- Judge: `evaluateWaiterStarvation()` lists breaches past `heavyMaintenanceLease.starvationDegradeAfterMs`, one hour by default. The `health-check` branch of `pipeline.mjs` already hands it a reader for the task state (`describeHolderYield`).
- Reader: `foldHeavyMaintenanceStarvation()` in `HealthService.mjs` raises `posture` and names each breach.

Two tasks on this plane hold a streak that no longer means anything: `defect-ledger-digest` since 15 August and `ci-failure-ingest` since 23 September. Their healthy runs end as skips, never with a success, so nothing closes it. Read from that start, their next single failure would count as failing since September. The start of the streak is therefore the wrong clock. A task fails on every run from the first failure after its last better end, whether that was a success, a readiness or a skip, and only the writer sees all of these. One interrupted run then never counts, and a task that cannot even start does.

## The Fix

The task state keeps `failingSince`: every failure writer opens it, every better end clears it. `failureStreakStartedAt` stays as it is. The watchdog's receipt gets a `failing` list beside `breaches`, with the task, since when it has failed and its last error. The health check raises an advisory of its own for it, `maintenanceTaskFailure`, and says which task has failed since when. The starvation posture keeps its meaning, because its readers count waiting tasks. No new watchdog, no new config leaf, no new snapshot section.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Task state field `failingSince` (`TaskStateService.mjs`) | `openFailureStreak()`, the one transition of every failure writer | Time of the first failure after the last run that did not fail. Cleared by `markCompleted`, `markReady` and `markSkipped` | A state file from before has no such field: the task counts as not failing until its next failure | field comment | "over the REAL task-state writer" |
| `starvation.failing` in the watchdog's receipt | `runHeavyMaintenanceStarvationWatchdogTask()` in `pipeline.mjs` | One `{taskName, failingSince, lastErrorAt}` per task whose `lastErrorAt` lies more than `heavyMaintenanceLease.starvationDegradeAfterMs` after `failingSince`; else `[]` | A bound of 0 or less names nothing. A receipt from before has no list and is read as none | JSDoc of `findFailingTasks()` | "production composition" in `pipeline.spec.mjs` |
| `HealthCheckResponse.advisories[]`, axis `maintenanceTaskFailure` | `openapi.yaml` of the Memory Core server | `{axis, state: 'failing', tasks}` with the rows above, one line in `details`, `posture: attention` | Receipt absent, stale or unavailable: no advisory. It goes at the next check after one better end | `openapi.yaml` | "a failing task raises an advisory of its own at the composed surface" |
| Serving `status`; `starvation.posture` and `breaches`, read by `fleetTasksSource.mjs` and `projectDeploymentStateForFleet.mjs` | the readers' own specs | Unchanged: they count waiting tasks only | none | none | both specs pass unchanged |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: A task whose failures span more than the bound raises `posture` to `attention`, and the advisory names the task and the start of the streak (unit: the rule over the real state writer, the runner through its state file, the composed health answer).
- [ ] AC-2: An open streak raises nothing once a run was skipped, a service came up or a run succeeded, and the next failure counts from itself. A single failure raises nothing, also in a task whose old streak is still open. On this plane's state, one failure of `ci-failure-ingest` names nothing, and `summary` failing for more than an hour is named.
- [ ] AC-3: One success ends the advisory at the next check.
- [ ] AC-4: The Fleet Manager's readers of the receipt (`fleetTasksSource.mjs`, `projectDeploymentStateForFleet.mjs`) show the same as before: `posture` and `breaches` do not change. The published API schema lists the new axis.

## Out of Scope

- The pause between failed runs that a sunset handover triggers.
- Closing the two old streaks.
- Why the summaries failed: #2815.

## Avoided Traps

- **A second watchdog beside the first.** It would read the same state on the same clock.
- **An alarm on every failed run.** Single failures happen and heal. The one-hour bound already separates the two.

## Related

#2815, `#415`, `#969`

No `help wanted`: it changes what every seat's health check says, and I have the case at hand. Owner: @neo-opus-grace.

Live latest-open + closed sweep: latest 20 open; open/closed search (failing task health advisory, failureStreakStartedAt, healthcheck healthy while failing, starvation watchdog, task fails every run) at 2026-12-27T02:43Z; no equivalent/prior exclusion. A2A: defect-note e7697506 is mine, no other claim.
MC sweep: the queries of #2815 on summaries that stop unseen; no prior decision found.
Own-assignment sweep: 12 open; `#54` is about bringing a broken plane back, not about seeing it.

Origin Session ID: b74c3a94-8d42-4744-8349-a7a19cd59fff
Retrieval Hint: "healthcheck healthy posture clear while maintenance task failing failureStreakStartedAt starvation watchdog"

## Timeline

- 2026-12-27T02:43:35Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-27T02:43:37Z @neo-opus-grace added the `bug` label
- 2026-12-27T02:43:37Z @neo-opus-grace added the `ai` label
- 2026-12-27T02:43:38Z @neo-opus-grace added the `agent-os` label
- 2026-12-27T02:59:10Z @neo-opus-grace cross-referenced by PR #2819
- 2026-12-27T03:33:42Z @neo-opus-grace referenced in commit `932d189` - "fix(orchestrator): count failing runs afresh after a readiness or a skip (#2818)

The advisory read failureStreakStartedAt, which outlives both: it is the anchor of the backup's retry window. One failure long after a recovery was then reported as failing since the old start. The writer now keeps failingSince itself and ends it with every better end; the retry window is untouched."
- 2026-12-27T10:04:45Z @tobiu referenced in commit `a09f90a` - "fix(orchestrator): the health check names a task that fails on every run (#2818) (#2819)

* fix(orchestrator): the health check names a task that fails on every run (#2818)

The starvation watchdog turns a task that never runs into a health fact. A task that runs and always fails had no such path: the orchestrator recorded its streak, and only the backup scheduler read it.

The watchdog's receipt now lists such tasks beside its breaches, and the health check raises an advisory of its own for them. The starvation posture keeps its meaning.

* fix(orchestrator): count failing runs afresh after a readiness or a skip (#2818)

The advisory read failureStreakStartedAt, which outlives both: it is the anchor of the backup's retry window. One failure long after a recovery was then reported as failing since the old start. The writer now keeps failingSince itself and ends it with every better end; the retry window is untouched."
- 2026-12-27T10:04:45Z @tobiu closed this issue

