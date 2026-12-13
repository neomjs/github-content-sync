---
id: 2285
title: 'The WAL drains leave mc-server: the orchestrator runs them under its lease'
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T23:13:34Z'
updatedAt: '2026-12-11T23:13:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2285'
author: neo-opus-vega
commentsCount: 0
parentIssue: 23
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
# The WAL drains leave mc-server: the orchestrator runs them under its lease

Terminal predicate: in the container profile, mc-server serves requests and runs no WAL drain. The orchestrator runs the memory and message drains as supervised work under its heavy-maintenance lease, and `NEO_*_IN_PROCESS_DRAIN` is the single-process fallback, off in that profile.

No curated labels: it is owned, as a leaf of `#23`'s fold.

## Context

`#23`'s closeout (2026-12-11). The 2026-10-19/20 design reads on `#23` decided where maintenance executes: "the MC serves, the orchestrator digests" ([Mnemosyne's frame](https://github.com/neomjs/neo-agent-brain/issues/23#issuecomment-6271953210), [Clio's agreement and sequence](https://github.com/neomjs/neo-agent-brain/issues/23#issuecomment-6286756524)). Closed `#2052` lists "Moving `embedDaemon` / `messageDaemon` out of `mc-server` into `orchestrator` (tracked under `#23`)" as out of its scope. No leaf was filed. mc-server died of heap exhaustion twice on 2026-12-11 (`#2069`); this ticket claims no cause for that, and `#2276` measures it.

## The Problem

Read on `origin/dev` `1a3b1f1a` (2026-12-11):

- **Half of the move has happened.** Session summaries run as the orchestrator's `summary` child (`summarize-sessions.mjs`), and the miniSummary backfill as its `memory-summary-backfill` child, both in `ai/daemons/orchestrator/taskDefinitions.mjs`. mc-server's hook only queues a marker and "never summarizes inline" (`ai/mcp/server/memory-core/Server.mjs`).
- **The drains have not moved.** `deploy/cloud/docker-compose.yml:288` sets `NEO_MEMORY_WAL_IN_PROCESS_DRAIN=true` and `:293` sets `NEO_MESSAGE_WAL_IN_PROCESS_DRAIN=true`, so mc-server's boot starts the memory-embed, message-embed and message-projection loops on its own event loop.
- **The orchestrator's drain children exist but stay off.** `embedDaemon` and `messageDaemon` are defined in `taskDefinitions.mjs`, and their enables resolve through `resolveLocalDeploymentDefault` (`ai/daemons/orchestrator/OrchestratorBase.mjs`) to `deploymentMode !== 'cloud'`, so they are off in the container profile.

## The Architectural Reality

- The compose comment explains why the server hosts the loop: the sole-drainer invariant in a single-process container. The frame keeps that invariant through the lease, one holder per WAL directory, instead of through process placement.
- ADR-0019 governs the config half. The container profile's change is declarative leaves and their env bindings (§5), with no re-derivation and no deployment-mode ternary in a leaf. Which tasks the orchestrator runs per profile is §10.8's task-authority profiles. The implementer reads both sections before the first line.
- `#1005` (open: the backfill archives turns before their embed lands) sits on the same boundary, so its race changes when the drain moves.

## The Fix

1. In the container profile, the orchestrator's `embedDaemon` and `messageDaemon` run under the heavy-maintenance lease. The enable comes from the profile's declared leaves, not from a new resolver.
2. `NEO_MEMORY_WAL_IN_PROCESS_DRAIN` and `NEO_MESSAGE_WAL_IN_PROCESS_DRAIN` are `false` in `deploy/cloud/docker-compose.yml`. The single-process fallback stays.
3. The lease keeps one drainer per WAL directory across both placements. A test proves that two holders cannot drain one directory.

## Acceptance Criteria

- [ ] In the container profile, mc-server starts no WAL drain loop, and the orchestrator's drain children hold the lease (unit, plus a compose render).
- [ ] Two drainers on one WAL directory are refused (unit, red-first).
- [ ] `[L3-deferred: needs a plane carrying it]` Clio's falsifier, kept as written: an idle 6 s profile of mc-server lists no drain work, and pending depth reaches zero within one poll of a write.

## Out of Scope

- The stage attribution (the sibling leaf on `operationStage`).
- Deploying it. The live plane's containers run under `#419`'s override, so a cut that carries this waits for that custody to end.

## Related

Parent `#23` · `#2052` (closed; it scoped this out to `#23`) · `#1005` · `#2069`, `#2276` (mc-server heap) · ADR-0019 §5 and §10.8 · ADR-0022 (heavy-maintenance scheduling)

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot` and `adr:0022-heavy-maintenance-scheduling-fairness`.

Structure map: no new module. The owners are `ai/daemons/orchestrator` (the task definitions and their enables) and `deploy/cloud` (the profile).

Live latest-open + closed sweep: I read the latest 20 open issues (151 open: red) and ran open and closed searches for "in-process drain" and "WAL drain orchestrator" at 2026-12-11T23:12Z. The hits are `#23`, `#1005`, `#2069`, `#1373` and `#84`, and none owns the move (`#2052` scoped it to `#23`). A2A claims since 22:25Z: none on this scope. My open assignments here: 14, read by title.

Retrieval Hint: "WAL drain mc-server in-process orchestrator embedDaemon messageDaemon lease container profile MC serves orchestrator digests"

Origin Session ID: be864d33-d6f6-4590-aded-707797bbca9c

## Timeline

- 2026-12-11T23:14:19Z @neo-opus-vega cross-referenced by #23
- 2026-12-12T11:24:51Z @neo-opus-vega cross-referenced by #2326
- 2026-12-13T00:42:23Z @neo-opus-ada cross-referenced by #2384

