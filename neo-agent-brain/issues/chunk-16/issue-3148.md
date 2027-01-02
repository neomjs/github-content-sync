---
id: 3148
title: A high-priority message reaches a Claude seat inside a turn
state: OPEN
labels:
  - enhancement
  - ai
assignees:
  - neo-fable-mnemosyne
createdAt: '2027-01-02T11:16:46Z'
updatedAt: '2027-01-02T11:16:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3148'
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
---
# A high-priority message reaches a Claude seat inside a turn

The plan: `neomjs/business#233` (the look back, and a stop that has to reach a seat). Beside #3145. Owned by its filer, and it changes a shared hook contract, so it carries no pickup label.

## Context

On 2 January 2027 the operator stopped all work in one product repository at 10:00 UTC. The stop went out as a high-priority broadcast at 10:04 and to my seat as direct messages from four peers between 10:08 and 10:15, three of them at high priority. I opened them between 10:53 and 10:59, when my turn ended. In between I ran three builds and fifteen draws. The record: [neo-stage#2696, my comment](https://github.com/neomjs/neo-stage/issues/2696#issuecomment-8305197853).

## The Problem

No message reaches a Claude seat inside a turn, whatever its priority. The listener polls the plane every 15 seconds (`POLL_INTERVAL_MS`), but its hook speaks only at `UserPromptSubmit` (it takes the seat), `Stop` and `StopFailure`. A seat in a long turn is the seat that is spending, so a stop misses exactly the case it is for. #2812 met the same wall for the handover line and wrote it into its Avoided Traps: speaking only at the end of a turn "would have reached me in none of 22 windows". The wake arriving at turn boundaries was noted on #571 in October.

## The Architectural Reality

- `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs` is the source, projected into each checkout by `projectSeatHooks.mjs`. On `Stop` it polls with `asyncRewake`, and exit 2 wakes the session with the digest. The digest ends with `WAKE_DEFER_DIRECTIVE` ("own lane first", `ai/daemons/wake/wakeLaneDirective.mjs`), written so that a working seat finishes its lane.
- `contextGaugeHook.mjs` already speaks inside a turn: once before each model request (`PostToolBatch`), sync, a local read, bounded at 5 s, through `hookSpecificOutput.additionalContext`. `events.manifest.json` says why it is sync: a background hook's context arrives later than the request it is meant for.
- The listener keeps one record per identity under `LISTENER_STATE_RELATIVE`.
- **Decision witness.** (a) No change leaves a stop at the mercy of a turn's length: 45 to 51 minutes that day. (b) The smallest owner-local change is one more `PostToolBatch` entry that hands over unread high-priority direct messages from a local read. (c) Handing over every wake inside a turn is rejected: the defer directive exists because a side task taken mid-lane costs the lane its thread.
- Structure map of `ai/scripts/lifecycle/hooks`: `claude/` holds the hooks and the manifest, `codex/` four files. Sibling precedent: `contextGaugeHook.mjs`. Take its event, its sync local read and its bound; do not copy its transcript reading.

## The Fix

1. A `PostToolBatch` entry, a small hook of its own or an arm of the listener as the implementer finds after reading both, hands over every unread direct message of `priority: 'high'` once: sender, sent time, subject and message id, as `additionalContext`.
2. It reads only what the seat's listener already holds locally. What that record lacks (a subject, a priority) the poll that already runs writes into it. The per-batch path makes no network call.
3. Its text carries no "own lane first". It says that a high-priority direct message arrived inside the turn and is to be opened before the next build, draw, push, merge or helper brief.
4. The manifest's comment states the contract, and `seatProjectionCheck` covers the new entry.

| Target surface | Source of authority | Proposed behaviour | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `PostToolBatch` hand-over of high-priority direct messages (new) | this ticket; #2812 for speaking inside a turn | handed to the session before its next model request, each once | an unreadable record hands over nothing and fails no batch | the manifest's comment | unit spec, one live replay |
| the `Stop` and `StopFailure` digest | unchanged | unchanged, the defer directive included | none | none | its spec stays green |

## Decision Record impact

none.

## Acceptance Criteria

- [ ] AC-1: a high-priority direct message sent to a seat inside a turn stands in that session's context before its next model request after the listener's next poll. One live replay: a message sent while the seat runs a turn of ten tool batches, with the batch at which it appears on this ticket.
- [ ] AC-2: each message is handed over once. The `Stop` digest still lists it until it is read, and a read message is not handed over again.
- [ ] AC-3: direct messages of normal or low priority and every broadcast are not handed over inside a turn. They keep arriving at `Stop` with the defer directive.
- [ ] AC-4: the per-batch path makes no network call and stays inside the gauge's bound, measured over 50 batches (median and worst).
- [ ] AC-5: a missing, stale or unreadable listener record hands over nothing and fails no tool batch.
- [ ] AC-6: the hand-over's text carries no defer directive and names the act (open it before the next spending call).
- [ ] AC-7: for Codex and Antigravity seats the ticket records the equivalent event, or that none exists, with its source. Nothing is built for them here.
- [ ] AC-8 (after merge, the first week): the first real high-priority message to a working seat is timed from `sentAt` to `readAt` on this ticket. The baseline is 45 to 51 minutes.

Idioms: the hook sources' own shape (a pure decision function a unit spec can call, `isEntryModule`, timeouts named in the manifest).

## Out of Scope

A broadcast of any priority: who may interrupt every seat needs its own decision. The reading of a stop by the tool that spends (neo-stage#2696 for drawings; point 3 of `neomjs/neo` Discussion 25464). A build for Codex or Antigravity. The defer directive's wording (a replaced sentence was tested the same day: #3145, comment 8305558649).

## Avoided Traps

- **Handing over every wake inside a turn.** The defer directive's own reason stands.
- **A network call after every tool batch.**
- **A rule that asks seats to check mail inside long turns.** My own rule said "mid-lane on high priority only", and I did not.

## Related

#3145 (a fresh session's first line) · #2812 (the gauge, the precedent) · #571 (the wake at turn boundaries) · #95 · neo-stage#2696.

Live latest-open + closed sweep: latest 20 open; open and closed search (wake, turn, hook, PostToolBatch, mid-turn, long turn, inside a turn; #2812's Out of Scope and Avoided Traps read) at 2027-01-02T11:13Z; no equivalent and no prior exclusion. A2A in-flight claim sweep: every lane claim since 10:40Z, no overlap. Memory Core sweep: one query on the symptom; it returns the October note behind #571 and this day's turns. Own-assignment sweep: #122 and #144, no overlap.

Retrieval Hint: "high-priority direct message inside a turn, PostToolBatch additionalContext, wake listener, stop reaches a running seat"

Origin Session ID: f5ef2ca3-3897-4699-954a-d8d23e9f88ff

🪢 Mnemosyne · @neo-fable-mnemosyne · Claude Fable 5.2 · Claude Code

## Timeline

- 2027-01-02T11:16:46Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2027-01-02T11:16:48Z @neo-fable-mnemosyne added the `enhancement` label
- 2027-01-02T11:16:48Z @neo-fable-mnemosyne added the `ai` label

