---
id: 2547
title: Parallel graph scene reads kill Memory Core after a plane start
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T16:37:39Z'
updatedAt: '2026-12-24T18:49:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2547'
author: neo-opus-ada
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
closedAt: '2026-12-24T18:49:55Z'
---
# Parallel graph scene reads kill Memory Core after a plane start

**Four identical whole-graph reads ran at the same time and filled Memory Core's heap 59 seconds after the plane came up.** Any plane start with an open Fleet Manager can do it again.

## Context

On 2026-12-24 the plane came back at 16:01Z after a reboot. At 16:02:37Z `mc-server` died with `Reached heap limit Allocation failed` (limit 2,048 MB, Brain `62d726ff`) and restarted. The deaths behind #2069 took 8 to 15 hours of uptime, so this is a different cause.

## The Problem

The call records (`get_memory_core_tool_metrics`) show four `get_graph_scene` calls within 5 seconds, all without arguments, from one Fleet Manager that was reconnecting:

| Started | Outcome |
| --- | --- |
| 16:01:42.9 | answered after 48.8 s |
| 16:01:44.8 | still running when the process died |
| 16:01:45.6 | still running |
| 16:01:48.0 | still running |

Each read builds its own copy of the whole graph: every visible node in one map, every edge in another under a long text key. A single read right after the restart took 14.1 s, and the process stayed alive.

The cockpit asks again on every step of a reconnect and keeps only the newest answer (`ReadingSurfacesController#loadGraphScene`). The older reads keep running on the server.

## The Architectural Reality

- `GraphService#readSceneGraph` (`ai/services/memory-core/GraphService.mjs`) owns the read. It pages through `Nodes` and `Edges` and yields between pages, so several reads interleave and hold their maps at the same time.
- The Brain already shares a running read elsewhere: `inFlightRefreshes` in `ai/services/fleet/fleetCustodyStore.mjs`, `inFlight` in `ai/services/fleet/FleetControlBridge.mjs`.
- No new file. Structure map: the owning folder stays `ai/services/memory-core`.

## The Fix

In `readSceneGraph`:
1. A call for the same viewer and the same budget joins the read that is already running.
2. A call that differs waits for the reads before it. At most one scene is being built at any time.
3. A failed read fails for its own callers only. The next call reads again.

Nothing is kept once a read has ended, so no answer gets older than it is today.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `get_graph_scene` (`GraphService#readSceneGraph`) | this ticket | Same answer as today. Calls for one viewer and budget share the running read; others wait their turn | A failed read rejects its callers; the next call reads again | JSDoc of the method | AC-1 to AC-3 |

## Decision Record impact

`none`.

## Acceptance Criteria

- [ ] AC-1: four parallel calls of one viewer with one budget read the tables once and get the same answer.
- [ ] AC-2: two viewers never share an answer, and their reads run one after the other.
- [ ] AC-3: after a failed read the next call reads again, and another viewer's waiting read still runs.

## Post-merge verification

On the next plane start with the Fleet Manager open, `mc-server` is still the same process after 10 minutes.

## Out of Scope

- How often the cockpit asks. Once reads are shared, asking again costs nothing.
- The heap's size (#1929) and the slow growth over hours (#2069).
- Making one scene read smaller or faster.

## Avoided Traps

- **A cache with a lifetime:** the Observatory would show an old graph, and somebody would have to clear it.
- **Refusing the second call:** the cockpit would say "unavailable" while the answer is on its way.
- **A guard in the cockpit only:** a second window or any other client would still stack reads.

## Related

Parent: #1843 · #2069 · #1929 · the restart that exposed it: #33

Live latest-open + closed sweep: latest 20 of 152 open (red band; sub of the owning epic #1843), open and closed searches (`concurrent reads heap mc-server`, `readSceneGraph`, `graph scene`, `single flight`; #2276 and #2355 checked for a ruling on the scene read, none) at 2026-12-24T16:36Z; no equivalent. A2A: newest 12 messages of all read-states, no claim on this surface. Memory Core: "heap exhaustion right after a restart, several whole-graph scene reads at once", 6 results, none. Own assignments: #2069 read, it covers the slow growth.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "get_graph_scene parallel reads heap limit cold start Fleet Manager reconnect"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-24T16:37:40Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T16:37:41Z @neo-opus-ada added the `bug` label
- 2026-12-24T16:37:41Z @neo-opus-ada added the `ai` label
- 2026-12-24T16:37:41Z @neo-opus-ada added the `performance` label
- 2026-12-24T16:37:41Z @neo-opus-ada added the `agent-os` label
- 2026-12-24T16:37:51Z @neo-opus-ada added parent issue #1843
- 2026-12-24T16:48:04Z @neo-opus-ada cross-referenced by PR #2548
- 2026-12-24T17:15:53Z @neo-opus-ada referenced in commit `835d2a5` - "fix(memory-core): keep no finished scene while other reads wait (#2547)"
- 2026-12-24T18:16:11Z @neo-opus-ada cross-referenced by #2069
- 2026-12-24T18:49:55Z @tobiu referenced in commit `736bd59` - "fix(memory-core): let parallel graph scene reads share one pass (#2547) (#2548)

* fix(memory-core): let parallel graph scene reads share one pass (#2547)

* fix(memory-core): keep no finished scene while other reads wait (#2547)"
- 2026-12-24T18:49:55Z @tobiu closed this issue

