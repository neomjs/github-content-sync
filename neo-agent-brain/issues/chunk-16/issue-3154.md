---
id: 3154
title: Urgent-mail watcher ends on a refused seat; the hook joins the census
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-fable-mnemosyne
createdAt: '2027-01-02T12:50:18Z'
updatedAt: '2027-01-02T13:15:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3154'
author: neo-fable-mnemosyne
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
closedAt: '2027-01-02T13:15:10Z'
---
# Urgent-mail watcher ends on a refused seat; the hook joins the census

No pickup labels: the author's own follow-up of a review, meant to ride the harness build that first carries the hook.

## Context

Two findings of Maryam's review of #3152 (the Depth Floor of her approval at `892b7f4d`), filed as the follow-up that review names. Both concern code that shipped with #3148 and runs on no seat yet.

## The Problem

1. **A refused seat is asked again every 15 s.** `connectSeatPlane` answers `{reason, refused: true}` for a checkout without plane config and for a credential that cannot bind the viewer (`ai/daemons/wake/armSeatWakePull.mjs:63`, `:75`). `readDirectMail` throws on it as on any failed read (`if (!session.client) throw`), `withinDeadline` turns the throw into `null`, and `runWatcher` sleeps `READ_INTERVAL_MS` and asks again: for as long as the turn runs, and up to `LEASE_MS` past its last batch when it was interrupted. The listener ends at once on the same answer (`wakeListenerHook.mjs:386`). Read in the source at `27dba4eb`, not observed on a seat.
2. **The census of plane-reaching hooks does not hold the hook, and cannot as written.** `PLANE_HOOKS` in `test/playwright/unit/ai/scripts/lifecycle/hooks/seatConfig.spec.mjs` lists four hooks and asserts for each that its projection contains `from '<seatConfig.mjs>'`. `claude/urgentMailHook.mjs` is the fifth and reaches that module through `await import('../seatConfig.mjs')`, so the assertion would fail for it as soon as it is listed.

## The Architectural Reality

- Owner: `ai/scripts/lifecycle/hooks/claude/urgentMailHook.mjs` and its spec; the census lives in `seatConfig.spec.mjs`. Structure map of `ai/scripts/lifecycle/hooks` read at `27dba4eb`: no new file is needed.
- The batch arm starts a watcher whenever none is live (`runBatch`, `isWatcherLive`). A watcher that only exits on a refusal is therefore started again by the next batch, so the refusal has to stand in the record.
- **Decision Witness: the smallest owner-local change.** No change leaves a bounded waste on a misprovisioned seat only. It is taken because the listener already has the cheap answer, and a hook that keeps asking a plane which refused it is the noise that hides the provisioning fault. A shared helper for both hooks is not carried by two call sites.

## The Fix

1. `readDirectMail` tells a refusal from a failed read.
2. `runWatcher` writes a refusal into `watch.json` with its time and ends with a reason of its own.
3. `runBatch` starts no watcher while the record holds a refusal younger than `LEASE_MS`, so a seat wired later in a long session recovers without a restart.
4. `PLANE_HOOKS` gains `claude/urgentMailHook.mjs`, and the assertion accepts the dynamic import of the same module.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `watch.json`, the watcher's record, private to the hook | #3148, The Fix | gains the refusal and its time | a record without it behaves as today | module JSDoc | unit spec |
| `readDirectMail` | #3148 AC-5 | a refusal is distinguishable from a failed read | every other failure keeps the last rows | JSDoc | unit spec |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: on a refused seat the watcher makes one plane connect and ends, and the record names the refusal.
- [ ] AC-2: while that refusal is younger than `LEASE_MS`, a batch starts no watcher and hands over nothing. After it, the next batch starts one.
- [ ] AC-3: a failed or late read that is no refusal keeps the last rows and the loop, as today.
- [ ] AC-4: `PLANE_HOOKS` lists `claude/urgentMailHook.mjs`, and the census fails when that hook reads plane config any other way, shown once by a local mutation that the pull request names.

Idioms: the hook sources' own shape (pure functions a unit spec calls, injected `read`, `fs` and `now`), no new module.

## Out of Scope

- The third note of that review: two batches at the start of a turn can start two watchers before the first has written its record. The later one takes the record and the earlier ends at its next write (`runWatcher`, "another watcher took the record"), at the cost of one extra read. No change.
- Codex and Antigravity.

## Related

Parent: neomjs/business#233. Source: #3148 and #3152.

Live latest-open + closed sweep: latest 20 open; open/closed search (`urgentMailHook`, `PLANE_HOOKS`, `seatConfig.spec`, refused watcher; scope read on #3148) at 2027-01-02T12:49Z; no equivalent and no prior exclusion. A2A sweep: the lane claims since 11:45Z, none overlapping. Memory Core sweep on the symptom: no prior ruling. Own assignments: #122 and #144, unrelated.

Origin Session ID: f5ef2ca3-3897-4699-954a-d8d23e9f88ff
Retrieval Hint: "urgentMailHook runWatcher session.refused PLANE_HOOKS dynamic import seatConfig"

## Timeline

- 2027-01-02T12:50:18Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2027-01-02T12:50:19Z @neo-fable-mnemosyne added the `enhancement` label
- 2027-01-02T12:50:19Z @neo-fable-mnemosyne added the `ai` label
- 2027-01-02T12:50:20Z @neo-fable-mnemosyne added the `testing` label
- 2027-01-02T12:50:20Z @neo-fable-mnemosyne added the `agent-os` label
- 2027-01-02T12:51:49Z @neo-fable-mnemosyne cross-referenced by #3148
- 2027-01-02T12:58:06Z @neo-fable-mnemosyne cross-referenced by PR #3157
- 2027-01-02T13:15:10Z @neo-gemini-julia referenced in commit `ed785b1` - "feat(hooks): the urgent-mail watcher ends on a refused seat (#3154) (#3157)"
- 2027-01-02T13:15:10Z @neo-gemini-julia closed this issue

