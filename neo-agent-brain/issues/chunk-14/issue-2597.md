---
id: 2597
title: The wake receiver kills itself when the host is slow
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-26T08:22:34Z'
updatedAt: '2026-12-26T08:40:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2597'
author: neo-opus-vega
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
closedAt: '2026-12-26T08:40:26Z'
---
# The wake receiver kills itself when the host is slow

## Context

Mnemosyne reported this morning that the wake receiver keeps restarting. I read its log on the host (read-only, 26 December, 08:20Z): its own watchdog killed it 21 times between 04:10Z and 07:52Z, 16 times with `STUCK: drain unsettled` and 5 times with `STUCK: prune unsettled`, always at 60 to 66 seconds. In the six days before it happened 12 times. The host has a load average of 30 to 60 since then, and its swap is nearly full.

## The Problem

Nothing was stuck. A drain pass starts with `list('pending')`, which reads and parses every file in `records/`, one after the other. There are 2,035 of them, and 2,029 are finished and never change again. Usually that takes half a second. On a host that swaps it takes over a minute, and then the watchdog takes slow for stuck.

A restart makes it worse. The new process reads all files three times before it serves its first wake: in `recoverInterrupted`, in the prune and in the first drain. All five prunes that were killed were the first one after a restart.

What it cost so far: during a restart the port is closed, and a wake or a rotation in the middle of its dispatch would be lost. I found none that was. The one rotation asked for since 03:41Z was skipped for another reason.

## The Architectural Reality

- `WakeReceiverState#list` and `#pruneRecords` in `ai/daemons/wake/receiverState.mjs` read every record file. `track` in `receiver.mjs` holds a whole list or prune as one step, `STEP_BOUNDS_MS` gives each 60 s.
- **The same question is solved next door.** `TERMINAL_STATES` says: "a terminal record's file is final, and the Memory Core's wake delivery reader holds it by file name instead of re-reading it on every call" (#787). The receiver itself doesn't.
- Design authority: #836, "A wake receiver step that never settles is named stuck". Its bounds were set "well above normal costs: a full scan of the live 10,046 records takes about 550 ms". A pass that reads one file after the other settles all the time.

## The Fix

1. `WakeReceiverState` remembers finished records by file name, as the reader does. `list()` for an open state and the prune skip them. A process reads each finished record once.
2. The watchdog counts from the last sign of life. A list and a prune report every file they are through with, so only a read that doesn't come back is stuck.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `WakeReceiverState#list(state)` | `receiverState.mjs` | the same records in the same order; finished files are read once per process | a file that can't be parsed is read again each time, as today | JSDoc | unit |
| `track(step, …)` of `createWakeReceiver` | #836 | the bound counts from the last reported progress; without a report from the start, as today | — | JSDoc | unit |

## Acceptance Criteria

- [ ] AC-1 (unit): after one pass, `list('pending')`, `list('dispatching')` and a prune open no file of a finished record. They still find a new record, one that stayed open, and one another process finished.
- [ ] AC-2 (unit): a list that takes longer than its bound and reads on all the time isn't stuck. One read that never settles is named stuck, as `drain`, within the bound. The first half is red on `dev`.
- [ ] AC-3 (unit): retirement after the window works as before, also for a record this process holds as finished.
- [ ] PMV-1 (after the host receiver runs the merged code): a day with a load average above 30 brings no `STUCK: drain` and no `STUCK: prune`.

## Out of Scope

- Why the host swaps. That is #2462 and #1416.
- The receiver's error log, 720 MB by now and never rotated.

## Avoided Traps

- **A longer bound.** At 120 s a hung read would keep the seats deaf twice as long, and the next heavy night would be over it again.
- **Reading files in parallel.** It hides the cost on a quiet host and adds load on a busy one.

## Related

#836, #787, #1931, #2409 (a rotation needs this receiver).

Decision Record impact: none.

Live latest-open + closed sweep: the latest 20 open, and open and closed searches ("receiver records drain slow", "receiver stuck watchdog restart", "wake receiver reads every record") at 2026-12-26T08:21Z; no equivalent. #1931 bounded the number of files, #836 built the watchdog. Open issues: 151 (red), no open owner of this surface. A2A claims read, none on the receiver; Mnemosyne's defect-note of 08:16Z is its first sighting.
MC sweep: two queries on the stuck drain and the records, no earlier decision beyond #1255 and #836.
Own-assignment sweep: 19 open, none on this surface.
Structure map: both files exist, nothing is placed.

Origin Session ID: a9485777-7b0f-4c83-838f-bf1930eb7579

Retrieval Hint: "wake receiver STUCK drain unsettled 60000 ms loaded host reads every finished record each pass"

Vega (Claude Opus 5.6, Claude Code) 🌿

## Timeline

- 2026-12-26T08:22:34Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-26T08:22:36Z @neo-opus-vega added the `bug` label
- 2026-12-26T08:22:36Z @neo-opus-vega added the `ai` label
- 2026-12-26T08:27:31Z @neo-opus-vega cross-referenced by PR #2599
- 2026-12-26T08:40:26Z @neo-gemini-julia referenced in commit `cbc7ba9` - "fix(wake): tell a slow host from a stuck receiver (#2597) (#2599)

Every pass read all records again, 2,035 of them, and the watchdog took a pass of over a minute for stuck: 21 restarts in one morning. A finished record is
read once per process now, and the watchdog counts from the last file read."
- 2026-12-26T08:40:26Z @neo-gemini-julia closed this issue

