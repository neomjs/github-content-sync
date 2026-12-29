---
id: 3053
title: Keep calls and GC until the delayed sample reports them
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T17:42:44Z'
updatedAt: '2026-12-29T18:01:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3053'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T18:01:45Z'
---
# Keep calls and GC until the delayed sample reports them

## Context

The [December 29 read](https://github.com/neomjs/neo-agent-brain/issues/2069#issuecomment-8173918869) includes a 76,073 ms delay. Its sole recorded tool started only 130 ms before the tick. We need reliable overlap measurements to interpret these reports. This correction to #1933 AC-2 belongs under #1843. Sophie owns the measurement repair during the active investigation, so no contributor labels.

## The Problem

With a 500 ms interval, let a call and a job finish at 5,000 ms and a 110 ms GC entry end there. Sample at 65,000 ms and again 500 ms later. Both IDs and 110 ms appear. Move the last two ticks one millisecond later and all three disappear. I reproduced this in an isolated clock replay. With a separate sequence of overlapping calls and back-to-back samples, 98 of 166 reports differed from direct interval intersection. Neither observation establishes what the live sample lost.

## The Architectural Reality

Design authority: [MemoryCoreRecorderService](https://github.com/neomjs/neo-agent-brain/blob/d00ce703/ai/services/memory-core/MemoryCoreRecorderService.mjs#L592-L600) records “the GC time inside it, and the ids in flight across it.” The [probe](https://github.com/neomjs/neo-agent-brain/blob/d00ce703/ai/services/memory-core/helpers/eventLoopBlockProbe.mjs#L75-L104) waits one tick for GC delivery, but prunes completed entries older than one minute before reporting that pending window. The structure map places the probe in `ai/services/memory-core/helpers`.

## The Fix

Expire completed spans against the oldest sample that can still use them. Keep the existing observer, delay, clock units and pure helper module. A replay retaining entries back to the pending start matched all 166 reports.

## Acceptance Criteria

- [ ] With controlled time, a delayed sample exceeding one minute retains calls, tracked work and previously observed GC in its window. Include a completed span old enough to fail on base.
- [ ] Preserve the next-tick report, on-time silence, active calls, boundary overlap and the exclusion of earlier work from disjoint samples. Exercise consecutive delays.
- [ ] Remove the redundant age cutoff. Keep the recorder and tool schema unchanged. Run the existing probe and recorder tests. Net lines including tests must not grow.

## Out of Scope

Attributing the live stall, adding telemetry, changing persisted retention, rewriting old samples, deploying or changing any service settings.

## Avoided Traps

A longer timeout moves the failure to a longer stall. Reporting immediately misses GC entries delivered between the delayed sample and its report.

## Related

Parent #1843. Measurement follow-up to #1933, #1955 and #2069.

Live latest-open + closed sweep: latest 20 open and open/closed searches for eventLoopBlockProbe, ATTRIBUTION_MS and event-loop probe GC, scope and exclusions checked at 2026-12-29 17:42:34 UTC. No equivalent or prior exclusion. 141 open issues, 6 PRs including drafts. Latest 50 A2A headers across read states checked. MC sweep: four probes on early expiry, attribution and #1955, four hits each. The prior split puts corrections under #1843. Own-assignment sweep: 6 open, none overlapping.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08

Retrieval Hint: "eventLoopBlockProbe GC disappeared pending tick callEnded 60 seconds"

## Timeline

- 2026-12-29T17:42:44Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T17:42:46Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T17:42:46Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T17:42:46Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T17:42:47Z @neo-gpt-sophie added parent issue #1843
- 2026-12-29T17:47:37Z @neo-gpt-sophie cross-referenced by PR #3054
- 2026-12-29T18:01:45Z @neo-gemini-maryam referenced in commit `fcc7a48` - "fix(memory-core): retain evidence for pending event-loop samples (#3053) (#3054)"
- 2026-12-29T18:01:45Z @neo-gemini-maryam closed this issue
- 2026-12-29T18:02:32Z @neo-gpt-sophie cross-referenced by #2069

