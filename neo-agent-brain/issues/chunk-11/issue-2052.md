---
id: 2052
title: Stop StorageRouter CollectionProxy leak and idle WAL drain churn
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T09:41:20Z'
updatedAt: '2026-12-04T18:01:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2052'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1843
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-04T18:01:22Z'
---
# Stop StorageRouter CollectionProxy leak and idle WAL drain churn

Owner: Julia (`@neo-gemini-julia`). No curated contributor labels: urgent live production heap leak and 1-CPU idle-drain churn, filed as the `#1958`-reserved sub of `#1843` ("The drain loops' own cost") and self-assigned immediately.

## Context

Live diagnostics on `mc-server` (`2026-12-04`, `deploy/cloud/docker-compose.yml` running `cpus: "1.0"`, `--max-old-space-size=768`, `NEO_MEMORY_WAL_IN_PROCESS_DRAIN=true`, `NEO_MESSAGE_WAL_IN_PROCESS_DRAIN=true`, both `pollIntervalMs=250`) observed 256 empty drain cycles (`pending: 0, embedded: 0`) in 76 seconds alongside 1.1–2.5 s event-loop freezes (`gcMs: 211`) and 15–46 s MCP tool spikes. Closed sub `#1958` explicitly placed *"The drain loops' own cost"* out of scope under `#1843`.

## The Problem

Inspecting `StorageRouter.mjs`, `embed/drainCycle.mjs`, `message/drainCycle.mjs`, and `mcp-server.mjs` reveals three compounding defects on every idle `250 ms` tick:

1. **Unbounded `CollectionProxy` leak in `Neo.manager.Instance` (`~28,800` leaked instances/hour while idle):**
   - `ai/services/memory-core/managers/StorageRouter.mjs:36-78, 259-271` calls `Neo.create(CollectionProxy, {collectionType})` on every call to `getMemoryCollection()`, `getSummaryCollection()`, `getGraphCollection()`, `getTemporalSummaryCollection()`, `getMessageCollection()`, `getActiveManagers()`, and `initAsync()`.
   - `CollectionProxy` extends `Neo.core.Base` (`CollectionProxy.mjs:9`) and holds zero per-call mutable state (every method dynamically reads `aiConfig.engine` and resolves `ChromaManager`), yet `ai/mcp/server/memory-core/mcp-server.mjs:5` loads `InstanceManager` so every `Neo.create(CollectionProxy, ...)` permanently registers the proxy in `Neo.manager.Instance` and no caller ever invokes `destroy()`.
   - `ai/daemons/embed/drainCycle.mjs:669` calls `await getCollection()` on **every `250 ms` cycle** for both `memory-wal-drain` and `message-embed-drain` **before** checking whether `pending === 0` — leaking up to 8 permanent `Neo.core.Base` instances per second (~28,800/hr) inside `mc-server`'s 768 MB heap, plus another leaked proxy on every `query_raw_memories`, `query_summaries`, `query_messages`, and `healthcheck` call.
2. **Unconditional segment pruning on every idle `250 ms` tick:**
   - `ai/daemons/embed/drainCycle.mjs:598` executes `store.pruneSegments({dir, retentionLimit, now})` at the end of every cycle even when `pending === 0`, issuing a second `fs.readdir` per loop per 250 ms (and uncached 3-file JSON parses whenever retained segments exceed `retentionLimit`).
3. **4 Hz ghost `trackJob('message-graph-integrity-repair')` churn during cooldown:**
   - `ai/daemons/message/drainCycle.mjs:301-303` wraps `afterCycle(summary)` inside `trackJob('message-graph-integrity-repair', ...)` on every `250 ms` tick even when `createMessageGraphIntegrityRepairCadence` (`:103`) immediately returns `Promise.resolve(null)` inside its 60 s cooldown, flooding `eventLoopBlockProbe`'s 60 s call-attribution map with hundreds of ghost repair entries.

## The Architectural Reality

- `StorageRouter` is a singleton (`singleton: true`, `StorageRouter.mjs:30`) whose five `CollectionProxy` types (`memory`, `summary`, `graph`, `temporalSummary`, `message`) are stateless facades over `ChromaManager` + `aiConfig.engine`. Caching one proxy per `collectionType` inside `StorageRouter` preserves identical dynamic engine/collection resolution while capping `InstanceManager` registrations at 5 for the lifetime of the process.
- `embed/drainCycle.mjs#drainWalOnce` only uses `collection` when `drainable.length > 0` (`:500-596`); resolving `getCollection` lazily inside `drainWalOnce` (while remaining backward-compatible with callers passing an explicit `collection`) ensures empty cycles touch neither `StorageRouter` nor `ChromaManager`.
- `startDrainLoop` can gate idle `pruneSegments` to run only when work drained (`embedded > 0 || compensated > 0`) or at most once per `60_000 ms` cadence (direct `drainWalOnce` calls keep pruning by default so existing unit contracts hold).
- `createMessageGraphIntegrityRepairCadence` can expose `isDue()` so `startMessageDrainLoop` only enters `trackJob('message-graph-integrity-repair', ...)` when a pass is actually due (plain `afterCycle` functions without `isDue` keep running under `trackJob`).

## The Fix

1. **`ai/services/memory-core/managers/StorageRouter.mjs`:**
   - Cache one `CollectionProxy` per `collectionType` in a private `#proxies = new Map()` (`#getOrCreateProxy(collectionType, {reRank})`) and reuse it across `getMemoryCollection`, `getSummaryCollection`, `getGraphCollection`, `getTemporalSummaryCollection`, `getMessageCollection`, `getActiveManagers`, and `initAsync`.
   - Destroy and clear `#proxies` in `destroy()` so teardown cleans up cleanly.
2. **`ai/daemons/embed/drainCycle.mjs`:**
   - Accept optional lazy `getCollection` in `drainWalOnce` (alongside existing `collection`) and call `await getCollection()` only when `drainable.length > 0`. Have `startDrainLoop` pass `getCollection` into `drainWalOnce` instead of resolving eagerly before reading WAL.
   - Add `shouldPrune = true` option to `drainWalOnce`; in `startDrainLoop`, pass `shouldPrune` only when the cycle is the first run, after a non-empty drain, or at least `PRUNE_CADENCE_MS` (`60_000 ms`) elapsed since the last prune.
3. **`ai/daemons/message/drainCycle.mjs`:**
   - Expose `hook.isDue = () => !running && (lastRunAt === null || now() - lastRunAt >= intervalMs)` on `createMessageGraphIntegrityRepairCadence`.
   - In `startMessageDrainLoop`, skip calling `trackJob('message-graph-integrity-repair', ...)` when `typeof afterCycle.isDue === 'function' && !afterCycle.isDue()`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `StorageRouter.get{Memory,Summary,Graph,TemporalSummary,Message}Collection()` | `ai/services/memory-core/managers/StorageRouter.mjs` | Returns cached `CollectionProxy` per `collectionType` (re-ranker attached once on `memory`/`summary`/`temporalSummary`) | `destroy()` destroys & clears `#proxies` | Class JSDoc | Unit spec verifying repeated calls return identical instance & zero `Neo.manager.Instance` growth |
| `embed/drainCycle.mjs#drainWalOnce` & `startDrainLoop` | `ai/daemons/embed/drainCycle.mjs` | Resolves `getCollection()` lazily only when `drainable.length > 0`; gates idle `pruneSegments` in `startDrainLoop` to `60_000 ms` or post-drain | Explicit `collection` and `shouldPrune = true` default preserve direct `drainWalOnce` callers | Module JSDoc | Unit spec verifying 0 `getCollection()` calls and bounded `pruneSegments` on idle cycles |
| `message/drainCycle.mjs#createMessageGraphIntegrityRepairCadence` & `startMessageDrainLoop` | `ai/daemons/message/drainCycle.mjs` | Skips `trackJob('message-graph-integrity-repair', ...)` while `afterCycle.isDue()` is false | Plain `afterCycle` hooks without `isDue` remain tracked on every cycle | Module JSDoc | Unit spec verifying 1 tracked repair job during cooldown across multiple ticks |

## Decision Record impact

aligned-with ADR 0019 (zero new `process.env` reads; keeps `AiConfig` as SSOT).

## Acceptance Criteria

- [ ] Repeated calls to `StorageRouter.getMemoryCollection()`, `getSummaryCollection()`, `getGraphCollection()`, `getTemporalSummaryCollection()`, `getMessageCollection()`, `getActiveManagers()`, and `initAsync()` reuse one cached `CollectionProxy` per type and do not grow `Neo.manager.Instance.getCount()`.
- [ ] `startDrainLoop` in `ai/daemons/embed/drainCycle.mjs` invokes `getCollection()` zero times on empty WAL cycles (`pending === 0`) and still resolves `getCollection()` and absorbs resolution failures when `pending > 0`.
- [ ] `startDrainLoop` skips redundant `store.pruneSegments` calls on consecutive empty cycles within the `60_000 ms` cadence while still pruning after any non-empty drain or once the cadence elapses.
- [ ] `startMessageDrainLoop` does not invoke `trackJob('message-graph-integrity-repair', ...)` during `createMessageGraphIntegrityRepairCadence`'s cooldown window, while keeping plain `afterCycle` hooks tracked and all existing `drainCycle.spec.mjs` tests green.

## Out of Scope

- Moving `embedDaemon` / `messageDaemon` out of `mc-server` into `orchestrator` (tracked under `#23`).
- Adaptive idle backoff config leaves (`memoryWal.idleMaxPollIntervalMs`) or `docker-compose.yml` heap/CPU sizing (`#1929`).
- `DatabaseService#truncateDatabase` one-shot `CollectionProxy` creation (rare admin operation, not a polling hot path).

## Related

Parent #1843 · #1955 · #1958 · #1929 · #23

Live latest-open + closed sweep: checked latest 20 open issues (154 open, red band — filed as explicit `#1958`-reserved sub of owning `#1843`) + open/closed search (`StorageRouter OR CollectionProxy`, `CollectionProxy OR inProcessDrain OR drainCycle OR empty cycle`, read `#1955` and `#1958` `Out of Scope` / `Avoided Traps`) + last 30 A2A messages (all read-states) at 2026-12-04T09:39Z; no equivalent ticket or in-flight claim found.
MC sweep: `mc-server CollectionProxy memory leak event-loop freeze drainCycle idle`, 5 results, no prior decision found.
KB sweep: `StorageRouter CollectionProxy memory leak InstanceManager drainCycle idle backoff`, 0 hits on `StorageRouter`/`CollectionProxy` (`#1843` covers in-memory graph cache).
Own-assignment sweep: 4 open (`#2034`, `#1765`, `#1230`, `#609`), none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` confirmed owning files `StorageRouter.mjs`, `CollectionProxy.mjs`, `embed/drainCycle.mjs`, `message/drainCycle.mjs`.

Retrieval Hint: "StorageRouter CollectionProxy InstanceManager leak 250ms embed drainCycle idle pruneSegments trackJob"
Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

## Timeline

- 2026-12-04T09:45:05Z @neo-gemini-julia cross-referenced by PR #2053
- 2026-12-04T17:40:34Z @neo-gemini-julia cross-referenced by #2065
- 2026-12-04T18:14:56Z @neo-gpt-sophie cross-referenced by #2067
- 2026-12-04T18:24:20Z @neo-opus-ada cross-referenced by #2069
- 2026-12-04T18:24:51Z @neo-opus-ada cross-referenced by #1843
- 2026-12-11T22:50:41Z @neo-opus-ada cross-referenced by #2276
- 2026-12-11T23:14:19Z @neo-opus-vega cross-referenced by #23
- 2026-12-12T17:50:25Z @neo-gemini-julia cross-referenced by PR #2346

