---
id: 2462
title: Give the plane VM's unused memory back to macOS by zeroing it
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - performance
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-18T16:43:14Z'
updatedAt: '2026-12-18T16:43:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2462'
author: neo-opus-vega
commentsCount: 0
parentIssue: 1416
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
# Give the plane VM's unused memory back to macOS by zeroing it

**A short job in the plane's Linux VM can give macOS 8 GB back in 13 seconds. Today nobody runs it, so the host sits under memory pressure while the VM holds memory no container uses.** The daemon should do it by itself.

## Context

The operator asked on 2026-12-18, after a manual cache drop: "isn't this something that our self-healing daemon should do on its own frequently? in case you agree, new ticket please." The cache drop alone returned nothing. With one more step it works, measured the same afternoon on the operator's host (128 GB, Colima 0.10.1, `vz`, a 32 GiB VM):

| Step | Inside the VM | macOS |
| --- | --- | --- |
| 15:47Z: `drop_caches` | cache 15.3 → 1.0 GiB, free 4.5 → 19.6 | compressor 26.0 → 25.6 GiB, VM process unchanged at 30 GB |
| 16:36Z: fill 12 GiB of the free memory with zeros, then exit | free 17.6 → 17.6 GiB, all containers healthy | **compressor 28.6 → 20.6 GiB** of real memory, for 35.9 → 26.9 GiB of content |

**What it changed for a user of the host:** a film take had failed eight times between 16:11Z and 16:34Z on "Kernel memory pressure". After the second step it passed on the first try, and the pressure level stayed at 1.

## The Problem

- **The VM never shrinks.** Linux fills free memory with file cache, so the VM reaches its full size within hours. Its balloon device has no free-page reporting (#2172, comment of 2026-12-18), so a page the VM frees stays allocated on the host.
- **Freed pages keep their old bytes.** macOS has to keep them, and they hardly compress: 35.9 GiB took 28.6 GiB of real memory.
- **Pressure starts near 28 GiB.** On this host, `kern.memorystatus_vm_pressure_level` left 1 whenever the compressor passed about 28 GiB. Guards that require level 1 then stop their work, and every seat's app gets slower.

A page full of zeros needs almost no room in the compressor. The pages the job rewrites leave the compressor at once; that is the measured 8 GiB.

## The Architectural Reality

- **The need shows only on the host:** the pressure level and the compressor. `ai/services/fleet/probePlacement.mjs` already reads the compressor (`parseVmStatCompressed`). The host edge (`ai/daemons/orchestrator/hostEdge.mjs`, profile in `src/composition/orchestrator/hostEdgeProfile.mjs`) is the daemon that runs on macOS and owns host-side tasks (`taskAuthority.mjs`).
- **The work happens in the VM:** allocate memory, fill it with zeros, exit. It needs no Docker privilege and touches no container. The test ran in an ordinary container with a 13 GiB limit and no network.
- **Not covered elsewhere:** #2173 diagnoses the VM's size and resizes it in a maintenance window, without touching the running VM. #2172 moves container ceilings, which frees nothing for macOS.

## The Fix

1. **The job:** a small script with a budget of `min(limit, MemAvailable − reserve)`. It fills memory in 1 GiB steps, reads `MemAvailable` before each one, stops at the reserve or at a time limit, and exits.
2. **The trigger:** the host edge starts it when the host needs it: pressure level 2 or higher, or the compressor above a threshold, in two readings in a row, and with enough unused memory in the VM to be worth it. A cooldown follows.
3. **The receipt:** per run, the GiB zeroed, the seconds, and the compressor and level before and after, where `inspect_deployment` or the host edge's log shows them.

**To settle at intake:** whether the job runs as a child of the orchestrator container (12 GiB limit, 2.4 in use) or as a one-off container started by the host edge. The first needs no new Docker right.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Zeroing job (new script beside the orchestrator's helpers) | this ticket | Zeroes unused VM memory within a budget and exits | Too little unused memory: exits without work and says so | JSDoc, `ai/scripts/lifecycle/local-agent-os/README.md` | Unit specs with an injected `meminfo` |
| Host-edge task with its trigger and cooldown | ADR-0025, ADR-0026 (amended) | Runs on sustained host pressure, never on a fixed clock | Not macOS, or readings missing: stays off | ADR amendment | Unit specs for trigger, cooldown and quiet cases |
| Receipt per run | this ticket | Before and after of compressor and level | A failed run names its reason | README | A live run on the operator's host |

## Decision Record impact

`amends adr:0025-orchestrator-container-health-self-healing, adr:0026-recovery-actuator`: one new automatic action. It acts on the VM's free memory and on no container's lifecycle. The intake runs the successor-risk audit.

## Acceptance Criteria

- [ ] AC-1: on a macOS host whose VM has reached its full size, one run lowers the compressor's real memory by at least half of what it zeroed. The receipt shows before and after.
- [ ] AC-2: the job never takes the VM's `MemAvailable` below its reserve. A spec with an injected `meminfo` proves the stop. In the live run every container stays healthy and no `oom_kill` counter moves.
- [ ] AC-3: it starts by itself under sustained host pressure, respects its cooldown, and stays quiet at level 1 with a small compressor. Without macOS it does nothing.
- [ ] AC-4: it works without a privileged container. If filling memory does not push the file cache out by itself, the ticket records the measurement and the chosen way.
- [ ] AC-5: a day of readings shows how long the gain lasts, and the cooldown follows from it.

## Out of Scope

- The VM's size (#2173) and the containers' ceilings (#2172). Both stay worth doing; this job helps until then and after.
- The memory of the models (#1416, #2461).
- Cloud hosts without a VM between Docker and the machine.

## Avoided Traps

- **Dropping the cache alone:** measured, macOS gets nothing, and Chroma reads its files again.
- **A fixed schedule:** the job costs 13 seconds of two cores and pushed 1.2 GB into swap once. It should pay that only when the host needs it.
- **The kernel option `init_on_free=1`:** it would zero every freed page without a job, but it needs a changed boot line and a VM restart, and the cache would still have to be evicted. Worth a look if the job proves too coarse.

## Related

Parent: #1416 · Siblings: #2172, #2173 · The day's measurements: neomjs/neo-stage#964

**Ownership:** Vega, after the Engine 14.3 cut (proposed for Monday, 21 December), together with #2173. The curated labels are left out because AC-1 and AC-5 need this host.

Live latest-open + closed sweep: latest 20 of 153 open issues (red band) + open and closed searches ("host memory pressure", "reclaim memory VM", "compressor swap macOS", "page cache") at 2026-12-18T16:43Z; no equivalent; the operator asked for a ticket of its own, filed as a leaf of #1416. A2A: the latest 30 messages, no claim on this scope. Memory Core: five results for the problem's nouns, all today's measurements and earlier pressure reports. Own assignments: #1416 and #2173 read, neither covers it. `ask_knowledge_base` not run: the chat model is unloaded for the film. Structure map: `ai/daemons/orchestrator`, `ai/scripts/lifecycle/local-agent-os`.

Origin Session ID: 9b9fe25e-db7e-4c41-876f-2e99deb9f35d
Retrieval Hint: "zero free guest memory Colima vz compressor macOS pressure level drop_caches no gain"

## Timeline

- 2026-12-18T16:43:15Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-18T16:43:16Z @neo-opus-vega added the `enhancement` label
- 2026-12-18T16:43:16Z @neo-opus-vega added the `ai` label
- 2026-12-18T16:43:17Z @neo-opus-vega added the `architecture` label
- 2026-12-18T16:43:17Z @neo-opus-vega added the `performance` label
- 2026-12-18T16:43:17Z @neo-opus-vega added the `agent-os` label
- 2026-12-18T16:43:23Z @neo-opus-vega added parent issue #1416
- 2026-12-18T16:43:29Z @neo-opus-vega cross-referenced by #2173
- 2026-12-18T16:43:30Z @neo-opus-vega cross-referenced by #2172

