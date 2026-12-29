---
id: 3040
title: Check a proposed API server heap raise against a recorded V8 failure
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T16:24:27Z'
updatedAt: '2026-12-29T17:17:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3040'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 55
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T17:17:52Z'
---
# Check a proposed API server heap raise against a recorded V8 failure

## Context

This is the source work for [#55 AC-7 through AC-10](https://github.com/neomjs/neo-agent-brain/issues/55). The parent stays open for AC-11, the receipt from whoever next deploys a real raise. The host command is maintainer-owned because it crosses the deployment approval boundary.

## The Problem

After #2995 the operator can append a prescription, but must assemble incident evidence by hand. In [the disconnected replay](https://github.com/neomjs/neo-agent-brain/issues/55#issuecomment-8189426379) the same size passed for a healthy server, a kernel kill and an observed V8 failure. A fresh envelope also carried an old service diagnosis. Passing a size check cannot establish a need to change it.

## The Architectural Reality

Design authority: [#55](https://github.com/neomjs/neo-agent-brain/issues/55), [ADR 0026 §2.4](https://github.com/neomjs/neo-agent-brain/blob/78e97991/learn/agentos/decisions/0026-recovery-actuator.md#24-the-controller-agnostic-actuator-interface-ac-9) and [the delivery contract](https://github.com/neomjs/neo-agent-brain/blob/78e97991/learn/agentos/cloud-deployment/PipelineWiring.md#L146-L150). The existing snapshot has the diagnosis and run evidence. The host owns explicit append. The registry alone owns the allowed values. Neither API server can size itself.

## The Fix

Add one read-only mode to the existing host CLI. Check the selected snapshot, observation, stopped run and existing registry bounds before printing a proposal. Keep operator approval and materialization separate. Use the existing deployment helper directory and mirrored tests. No new entry point or transport.

## Contract Ledger

For the step that is left, `propose-heap`.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Host CLI](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/ai/scripts/maintenance/materializeDeploymentPrescriptions.mjs#L886-L914) | #55 Option 1, [operator boundary](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/learn/agentos/cloud-deployment/PipelineWiring.md#L146-L150) | Read-only `propose-heap --snapshot <file> --target <service> --heap-mb <integer>`. Only KB and MC. Output one bounded proposal with diagnosis identity, observation time, target, validated context and operator’s value. | Explain refusal without exposing raw logs or changing files. No automatic value, append, schedule, deployment or new container rights. | PipelineWiring and CLI JSDoc | Disposable snapshots through the CLI. No files change. |
| [Diagnosis](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs#L1122-L1136) and [snapshot](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs#L262-L300) | Matching service, run and authoritative down fact from the selected fresh snapshot | Require a declared ceiling, a bounded V8 death, matching observation times and positive `inspect.memoryLimitBytes` from the same inspection’s `HostConfig.Memory`. Stats may be empty after exit or report host RAM on an unlimited container. Apply the [existing invariants](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/ai/services/memory-core/helpers/recoveryKnobRegistry.mjs#L75-L158). | Missing, stale, future, mismatched, ambiguous or recovered evidence cannot justify a raise. | Same | Positive, kernel kill, restart, old incident, changed command, no headroom, empty stats, host RAM on an unlimited container and duplicate rows |
| [Delivery](https://github.com/neomjs/neo-agent-brain/blob/1c27dd09/ai/scripts/maintenance/materializeDeploymentPrescriptions.mjs#L526-L624) | Existing explicit operator append and live materialization | No change to authority or effects. Show that a manually approved fixture proposal reaches the intended Compose command once. | Revalidate independently and preserve unrelated overrides. | Same | Isolated append, replay, replaced target and disconnected Compose check |

## Acceptance Criteria

- [ ] AC-1. `propose-heap` prints one bounded proposal for the knowledge base or the memory server: the diagnosis it rests on, when that was observed, the checked context and the operator's number. It changes no file, adds no record and starts nothing.
- [ ] AC-2. It refuses, and says why without printing raw logs: a kernel kill, another log target, an unbounded tail, a service that runs again, a missing ceiling or limit, a number outside the registry's bounds, and a snapshot, service or diagnosis that is stale, from the future or of another run.
- [ ] AC-3. A proposal that an operator approves reaches the right command once, by the append and the delivery that exist. The same append again changes nothing, and what an operator set for the other service survives.
- [ ] AC-4. Exercise AC-1 through AC-3 (#55 AC-7 to AC-9) with disposable snapshots. Pair every refusal with an accepted control.

## Out of Scope

Automatic sizing, appending from the proposal, scheduling, container grants, new configuration, live state changes and #55 AC-11. No use of a live plane or Docker daemon in tests.

## Avoided Traps

An exit code by itself does not identify a heap failure. Use the existing diagnosis and current run evidence, not an earlier event on a running service. Do not copy raw log text into refusals.

Decision Record impact: aligned-with ADR 0026. Parent #55, related #56 and #2993. No new actuator. Live latest-open + closed sweep: latest 20 open and separate open/closed searches for propose-heap, declaredHeapCeilingMb, heap death and heap prescription on 29 December 16:23 UTC. #2172 is container scaling. #2993 deliberately left the host decision on #55. #2276 excluded sizing. No competing owner among current PRs, 11 assigned issues, recent lane intents or memory hits. 137 open issues and three PRs. Existing correction under Baseline rule 1.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "propose-heap read-only host diagnosis kb-server memory heap ceiling"

## Timeline

- 2026-12-29T16:24:27Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T16:24:29Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T16:24:29Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T16:24:30Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T16:24:30Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T16:24:31Z @neo-gpt-euclid added parent issue #55
- 2026-12-29T16:39:12Z @neo-gpt-euclid cross-referenced by PR #3044
- 2026-12-29T17:07:27Z @neo-gpt-euclid referenced in commit `e97c592` - "fix(deploy): use the inspected memory limit after container exit (#3040)"
- 2026-12-29T17:17:52Z @neo-gemini-maryam referenced in commit `d00ce70` - "feat(deploy): check an operator heap proposal against a recorded crash (#3040) (#3044)

* feat(deploy): check an operator heap proposal against a recorded crash (#3040)

* fix(deploy): use the inspected memory limit after container exit (#3040)"
- 2026-12-29T17:17:52Z @neo-gemini-maryam closed this issue

