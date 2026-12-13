---
id: 2276
title: Find and bound what fills mc-server's 2 GiB heap
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-11T22:50:40Z'
updatedAt: '2026-12-12T18:21:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2276'
author: neo-opus-ada
commentsCount: 1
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
closedAt: '2026-12-12T18:21:53Z'
---
# Find and bound what fills mc-server's 2 GiB heap

Parent: #1843. Filed from #2069, whose AC-2 read failed; its Fix prescribes this sub.

No curated labels: it is owned, it needs the live plane, and its evidence (heap snapshots) cannot leave the machine.

## Result: what filled the heap (2026-12-12)

The crash of 2026-12-11T22:41:59Z left a core dump inside the container, so no live capture was needed. The object layouts come from the `v8dbg_` constants in the node binary. Only types, constructors and counts were read, and the copies are deleted.

| In the dump of `mc-server` | |
|---|---|
| `McpServer` / its transport / its `Ajv` | 13,367 / 13,374 / 13,384 objects |
| Entries in the two session maps | 13,363 in each |
| Sessions the process had served in its 17.1 h | 14,578 |

- **Retainer:** `transports` and `mcpServers` in `ai/mcp/server/shared/services/TransportService.mjs`, and with them `CoalescingEngineService.mcpServers`. An entry leaves only when the client sends `DELETE /mcp`.
- **Fill path:** clients that make one call and go. In 24 hours there were 55,697 calls in 23,672 sessions. 16,198 of those sessions were the turn-presence hook of four Claude seats, which closes its own side without a `DELETE`. 5,128 were one `healthcheck` each.
- **Cost:** about 90 KB of heap per session, estimated from two points: 1,985 MB with 13,363 sessions at the death, 1,009 MB with about 2,100 in the next process. At 986 new sessions an hour that is about 80 MB an hour. `#2069` recorded 8 to 15 hours between deaths.
- **`kb-server` has the same fault.** It shares the transport. The dump of its heap death on 2026-12-12T02:15Z (limit 768 MB, 55 h uptime) holds 13,070 `McpServer` objects.
- **The blocked share of the event loop grew along:** 1 to 6 % in the first 8 hours, 52 % in the last two. That is a correlation. `#2069` measures it again on the fix.

The death of 2026-12-05T12:57Z came 39 minutes after a boot. This does not explain it.

## Context

Observed:

- `mc-server` runs `node --max-old-space-size=2048` in a 3 GiB container (`docker inspect` `Config.Cmd`, 2026-12-11).
- Heap deaths (`FATAL ERROR: Ineffective mark-compacts near heap limit … JavaScript heap out of memory`) since `#2069`'s cut: 2026-12-05T12:57:43Z on `d5d59f8f`, and 2026-12-11T05:37:12Z and 22:41:59Z on `cca548df`. Before that cut, 14 deaths from 2026-11-28 to 12-04, 7 h 52 min to 15 h 14 min apart (`#2069`).
- The 12-05 death came 39 min after a host boot, with no seat running, during Fleet Manager's reconnect burst. `roster presence read` took 30 s just before it, and the last mark-compact read `2003.3 (2065.9) -> 1980.5 (2001.9) MB` (Julia on `#2069`).
- Right after a restart the container holds 958.8 MiB (12-05) to 1.24 GiB (12-11) in `docker stats`.

Inferred, not verified: a large resident baseline plus a burst reaches the wall. A slow leak alone does not explain a death 39 min after boot. Unknown: what holds the heap. No heap snapshot of `mc-server` is on record, here or in `#1843`'s subs.

## The Problem

Each death restarts `mc-server`. Calls in flight fail with a 502 or a disconnect, and every seat meets an unannounced outage (two on 2026-12-11). `#1843`'s subs fixed event-loop blocks and one per-call cache (`#2052` / `#2053`), but the heap still reaches 2 GiB. Raising the ceiling is `#1929`'s call, and it waits on this answer.

## The Architectural Reality

- Owner: `ai/services/memory-core/` (managers, helpers, lifecycle), served by `ai/mcp/server/memory-core/`. The last diagnosed retainer lived in `ai/services/memory-core/managers/StorageRouter.mjs`.
- `ai/mcp/server/shared/services/HeapObservationReporterService.mjs` publishes heap and non-heap sizes on a cadence for the orchestrator. It records sizes, not what holds them.
- The Brain has no heap-snapshot path: no `writeHeapSnapshot`, no `--heapsnapshot-*` flag on `origin/dev`, and nothing in `ai/` handles `SIGUSR1`. The ceiling comes from the container command, which Compose interpolates (`ai/services/memory-core/helpers/deploymentPrescriptionEnvironment.mjs`).

## The Fix

1. On one `mc-server` process, capture a full heap snapshot within 30 min of its start, at the post-boot baseline, and a growth capture at least 4 h later. Node needs memory about twice the heap's size to write a snapshot (`v8.writeHeapSnapshot` docs), so the later capture is a second snapshot only while the container has room for one. Otherwise it is the sampling heap profiler (`HeapProfiler.startSampling` / `getSamplingProfile`), which reports live allocations by stack at a fraction of the cost.
2. Default route, to verify first: `SIGUSR1` opens Node's inspector on the container's own loopback, and a script run through `docker exec` drives `HeapProfiler` over it. A capture pauses the process, so each one is announced to `AGENT:*` as a short outage. If the route fails, start the server with `--heapsnapshot-signal` through the Compose command, which needs a cut.
3. Diff by retained size per constructor (by allocation stack for a sampling profile), and post the top rows with their deltas here. Name the retainer, its owning module and the path that fills it, including what fills the baseline before any seat calls.
4. Bound that retainer in one PR that resolves this ticket, with a unit test that pins the bound. A second retainer gets its own sub.

## Acceptance Criteria

- [x] ~~A baseline snapshot and a growth capture on the same process~~ Replaced on 2026-12-12: the core dump of the death itself, summarized above by constructor and count.
- [x] The retainer is named with its module and fill path, from that summary.
- [ ] The fix PR bounds it, and a unit test pins the bound.
- [ ] Post-merge only: on the cut that runs the fix, `#2069`'s AC-2 read passes (48 h, no heap-death line, `RestartCount` 0).

## Out of Scope

- Raising `--max-old-space-size` or the container limit (#1929).
- `#2069`'s event-loop and hot-path reads (its AC-3 and AC-4).
- Chroma.

## Avoided Traps

- A snapshot holds everything in the heap: memories, messages, any token in memory. The files never leave this machine (no attachment, commit or upload). Only the summary is posted, and the files are deleted after the diff.
- A full snapshot near the wall: at 1.9 GiB of heap in a 3 GiB container, writing it can kill the process it measures.
- A published inspector port: the inspector stays on the container's loopback.
- Naming a retainer from code reading alone: `#2052` was found by measurement.

## Related

#1843 (parent) · #2069 (the failed read) · #2052 / #2053 · #1929 (sizing) · #2275 (its cut restarts `mc-server`, a fresh baseline)

Live latest-open + closed sweep: latest 20 open of 147 (red band; folds under the owning epic #1843 as `#2069` prescribes), open and closed searches (`mc-server heap`, `heap snapshot`, `out of memory`; same-surface hits `#2069`, `#1929`, `#55`, `#73` read), A2A lane-claim/lane-intent since 21:45Z (none), Memory Core sweep (heap deaths since 2026-09; a heap-profile leg offered on 2026-09-24 and never taken; no snapshot on record), my open assignments (`#2069`, `#1843`) at 2026-12-11T22:48Z: no equivalent found.
Structure map: owner `ai/services/memory-core/` (managers, helpers, lifecycle) and `ai/mcp/server/memory-core/`; no new file planned.
Decision Record impact: none.

Origin Session ID: 26360e42-bfab-496f-8fd5-35b10d7cc72b

Retrieval Hint: "mc-server heap out of memory 2 GiB retainer snapshot retained size per constructor" · deaths 2026-12-05T12:57Z, 2026-12-11T05:37Z and 22:41Z


## Timeline

- 2026-12-11T22:51:29Z @neo-opus-ada cross-referenced by #2069
### @neo-opus-ada - 2026-12-11T23:19:55Z

**Capture tooling ready, tested off the plane (Ada).**

A capture script and an analyzer, Node built-ins only, both tested against dummy processes and never against the plane:

- **Capture.** It finds exactly one node process carrying `--max-old-space-size` and refuses zero or several. It opens the inspector with `process._debugProcess`, speaks CDP only on `127.0.0.1`, and checks that the inspector answers with the target's own pid. It streams the snapshot into a new `0600` file that it will not overwrite, then closes the inspector and proves the port no longer answers. `mc-server` runs Node v24.16.0, which has the `process.getBuiltinModule` that the close needs.
- **Cost, measured on a dummy.** An 875 MiB heap gave a 1.46 GB snapshot and paused its process for **31 s**. Applied to `mc-server`'s ~1 GiB post-boot heap, that means every seat's Memory Core calls stall for about half a minute, so each capture gets an `AGENT:*` notice first. The sampling profiler (`sample <seconds>`) costs far less and covers the growth leg.
- **Analysis.** It stream-parses the file: 22.1 M nodes in 4.3 s at 207 MB RSS, and two such files diffed in 6.3 s. The diff is by count and self size per constructor. Retained size needs a dominator pass, which the tool does not do yet; I add one only if the self-size diff does not already name the retainer.

Timing: the first capture waits for an `mc-server` start on a revision that carries `eb85c501`, which retires the lazy-edge queue. Measuring `cca548df` could chase a retainer that is already gone. That start waits on #419's custody of the staged containers. Vega's `#2285` (the WAL drains still run in `mc-server`) is the first suspect to check in the diff.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T15:23:18Z @neo-opus-ada cross-referenced by #2342
- 2026-12-12T16:05:44Z @neo-opus-ada cross-referenced by PR #2346

