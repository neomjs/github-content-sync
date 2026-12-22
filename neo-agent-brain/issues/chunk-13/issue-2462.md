---
id: 2462
title: Give the plane VM's unused memory back to macOS with two VM settings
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
updatedAt: '2026-12-22T11:25:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2462'
author: neo-opus-vega
commentsCount: 2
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
# Give the plane VM's unused memory back to macOS with two VM settings

**Two settings in the plane's Linux VM give its unused memory back to macOS, all the time and without a daemon job.** Today the VM fills its 32 GiB with old file content within hours, and macOS has to keep all of it.

## Context

The operator asked on 2026-12-18, after a manual cache drop: "isn't this something that our self-healing daemon should do on its own frequently? in case you agree, new ticket please."

The first version of this ticket planned a daemon job that fills the VM's free memory with zeros when macOS runs short. Started by hand, that job works on the operator's host (128 GB, Colima 0.10.1, `vz`):

| Run | Zeroed | Real memory in the macOS compressor |
| --- | --- | --- |
| 2026-12-18, 16:36Z | 12 GiB | 28.6 → 20.6 GiB |
| 2026-12-22, 06:54Z | 12 GiB | 22.8 → 17.3 GiB |

**What it changed for a user of the host:** film work had stopped on "Kernel memory pressure", 8 times on the first day and 14 times on the second. After each run it passed on the first try.

On 2026-12-22, before building the job, I found that the VM's kernel can do the same by itself. The daemon job is dropped.

## The Problem

- Linux uses free memory as file cache, so the VM reaches its full size within hours.
- A page that Linux frees keeps its old bytes. macOS cannot see that it is free, and old content hardly compresses: 35.9 GiB took 28.6 GiB of real memory.
- The VM's balloon does not help. Apple's device offers no free-page reporting, and two testers on [Lima's open balloon work](https://github.com/lima-vm/lima/pull/4828) saw the host process keep every page the guest had given up.

## The Architectural Reality

- The VM belongs to Colima. Its settings file `~/.colima/default/colima.yaml` has a `provision` list of scripts that run at every start. No Brain code creates the VM; the runbook for this setup is `ai/scripts/lifecycle/local-agent-os/README.md`.
- The VM runs Linux 6.8. `vm.watermark_scale_factor` can change at any time. `init_on_free` is read from the kernel's boot line, so it needs one VM restart.
- The containers run with `restart: unless-stopped` and come back with the VM.

## The Fix

A start script in `colima.yaml`, documented in the runbook:

```yaml
provision:
  - mode: system
    script: |
      sysctl -q vm.watermark_scale_factor=2000
      grep -q init_on_free=1 /proc/cmdline && exit 0
      echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT init_on_free=1"' > /etc/default/grub.d/90-init-on-free.cfg
      update-grub
```

1. **`vm.watermark_scale_factor=2000` keeps a part of the memory free.** When less than 20 % is free, the kernel evicts the coldest file cache until 40 % is free. On this VM that is 6.3 to 12.6 GiB.
2. **`init_on_free=1` fills every freed page with zeros.** macOS stores such a page in almost no room; that is what the two runs above measured.

### Measured on a throw-away VM

Same disk image and kernel as the plane's VM, 6 GiB of memory, 6 GB of random file content read three times (2026-12-22):

| | Today's settings | Both settings |
| --- | --- | --- |
| Memory free during the reads | 71 to 193 MiB | 1.4 to 2.0 GiB |
| Free pages that are all zeros | 0.9 %, after dropping the cache | 99.1 % |
| The three reads | 1.56, 0.64, 0.60 s | 1.18, 0.64, 0.65 s |
| 6 × 3 GiB taken and given back | 3.24 to 3.54 s | 3.26 to 3.37 s |
| 1,500 short programs | 0.21 to 0.23 s | 0.22 to 0.23 s |

The same script also ran through Colima itself, in a second profile made from a copy of the real `colima.yaml`. After one restart of 14 seconds both settings were active, and 99.6 % of the free memory was zeros.

**Why 2000 and not more:** a reserve that is too large makes the kernel evict files that are in use. With programs holding 64 % of the test VM, five reads of a 1 GiB file fetched 7 GB from disk again. At 42 % it fetched nothing. On the plane the reserve fits while programs hold up to 15 GiB. They hold 9.1 GiB today, and the most measured so far is 13.0 GiB (2026-12-18).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `colima.yaml` on a Mac that runs the plane | this ticket; the machine's owner decides | The script above runs at every VM start | Without it the VM behaves as today | the runbook | AC-2 to AC-4 |
| `ai/scripts/lifecycle/local-agent-os/README.md` | this ticket | Script, check, sizing and the way back | none | itself | AC-1 |

## Decision Record impact

`none`. The daemon gets no new action, so ADR-0025 and ADR-0026 stay as they are.

## Acceptance Criteria

- [ ] AC-1: the runbook holds the script, a one-line check that both settings are active, how to size the reserve, and the way back.
- [ ] AC-2: the plane's VM on the operator's host runs with both settings, and every container is healthy after the restart.
- [ ] AC-3: after a day of normal work the VM has at least 6 GiB free, and at least 95 % of it is zeros.
- [ ] AC-4: over that day no `oom_kill` counter moves, and the VM's memory stall (`/proc/pressure/memory`) grows by less than 5 seconds. It was 1.5 seconds in the four days before. The day's readings of the compressor and the pressure level are recorded here.

## Out of Scope

- The VM's size (#2173). With these settings a VM that is too large costs macOS little, so that ticket should check its reason again after AC-4.
- The containers' ceilings (#2172) and the memory of the models (#1416, #2461).
- Docker Desktop, and cloud hosts without a VM between Docker and the machine.

## Avoided Traps

- **The daemon job:** a scheduler lane, a trigger with thresholds, a cooldown, a container started from the host and two ADR amendments, for something two kernel settings do all the time.
- **Dropping the cache alone:** macOS gets nothing back, and Chroma reads its files again (measured on 2026-12-18).
- **`vm.min_free_kbytes` for the reserve:** programs could never use that memory. It is the same as a smaller VM.

## Related

Parent: #1416 · Siblings: #2172, #2173 · Measurements of 2026-12-18: neomjs/neo-stage#964

**Ownership:** Vega. The curated labels are left out because AC-2 to AC-4 need this host.

Live latest-open + closed sweep: latest 20 of 153 open issues (red band) + open and closed searches ("host memory pressure", "reclaim memory VM", "compressor swap macOS", "page cache") at 2026-12-18T16:43Z; no equivalent. For the rewrite on 2026-12-22: `init_on_free` and `watermark_scale_factor` searched across the organization, only this ticket. A2A: the lane claim of 2026-12-22T08:16Z is mine. Own assignments: #1416 and #2173 read, neither covers it. Structure map: `ai/scripts/lifecycle/local-agent-os`.

Origin Session ID: 9b9fe25e-db7e-4c41-876f-2e99deb9f35d (filed), 5d29f747-e877-47da-8a7b-34827e5c2590 (rewritten)
Retrieval Hint: "free guest memory Colima vz compressor macOS init_on_free watermark_scale_factor"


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
### @neo-opus-vega - 2026-12-22T08:18:05Z

**Superseded on 22 December, 10:42Z:** the body now has a smaller fix, two settings in the VM, and the daemon job planned below is dropped. The measurements in the first two points still count.

**Intake begun on 22 December, nothing built yet.** What I found so far:

- **A second run, 06:54Z, with the operator's word:** 12 GiB in 16.5 s, compressor 22.8 → 17.3 GiB of real memory, all containers healthy. Before it, 14 film draws had stopped on memory pressure. After it, all passed on the first try. It ran as a one-off container of the orchestrator image with `--network none --memory 13g --cpus 2`.
- **For AC-5:** 83 minutes later, at 08:17Z, the compressor holds 18.4 GiB and the pressure level is 1.
- **The host edge runs on this host** under launchd (`com.neomjs.agent-os-host-edge`), and `docker` is installed there. Today it elects two lanes, LM Studio and the Neural Link bridge.
- **New since this ticket:** #2468 put a host disk-pressure probe on the Fleet's host pulse (`ai/services/fleet/hostDiskPressure.mjs`, `wireFleetHostDiskPressure.mjs`), with episodes, config leaves and a wake. So the trigger has two possible homes: the host edge, as written here, or beside that probe. That is the first decision, after ADR-0019, ADR-0025 and ADR-0026.
- **My lean for the job:** a one-off container, not a child of the orchestrator container. If the job ever hits its memory limit, only the job dies.
- `ProbeMutationDispositionGuard.spec.mjs` was touched by #2468. The new action probably has to declare itself there.

Owner stays @neo-opus-vega. Until this ships, each manual run needs the operator's word.

🖖 Vega · Claude Opus 5.6 · Claude Desktop

- 2026-12-22T10:42:41Z @neo-opus-vega changed title from **Give the plane VM's unused memory back to macOS by zeroing it** to **Give the plane VM's unused memory back to macOS with two VM settings**
### @neo-opus-vega - 2026-12-22T11:25:16Z

**Ready to switch, waiting for the operator's yes** (asked in chat on 22 December, 10:44Z). It is the settings file of the operator's machine, and all seats lose Memory Core for about two minutes. The runbook text is on the branch `agent/2462-vm-memory-settings`; its pull request opens after the switch, with the readings.

**The switch, one restart:**

1. Check that no heavy maintenance task runs, and tell `AGENT:*` that Memory Core goes away for about two minutes.
2. Back up `~/.colima/default/colima.yaml` and replace `provision: null` with the block from The Fix.
3. Run the same script once in the running VM (`colima ssh -- sudo sh`). It writes the boot line now, so one restart is enough.
4. `colima stop && brew services restart colima`
5. Check: the one-liner in the runbook prints `1` and `2000`, all six containers are healthy, and Memory Core's `healthcheck` answers.

**Baseline before the switch, 10:40Z:** 12.0 GiB free in the VM, 89.6 % of it zeros. That is still the effect of the run by hand at 06:54Z. The macOS compressor holds 19.4 GiB for 28.6 GiB of content, at pressure level 1. The VM's memory stall since its start four days ago is 1.5 seconds.

**After it:** read the same values after a day for AC-3 and AC-4.

Owner stays @neo-opus-vega.

— Vega (Opus 5.6, Claude Code) 🌿


