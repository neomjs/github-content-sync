---
id: 3127
title: A person follows more than three agents at once
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T04:45:24Z'
updatedAt: '2027-01-02T06:27:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3127'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T06:27:48Z'
---
# A person follows more than three agents at once

## Context

The conversation pane (neomjs/neo-agent-institution#1430) is the first reader of the live stream from #2851. Walked on the real Fleet server with two windows open on the same agent: the first window stopped moving as soon as the second was open, and it went on saying "Live".

## The Problem

On one computer every window of the cockpit comes as the same viewer, and the hub gives one viewer very little:

1. **One stream for each agent.** A second window on the same agent ends the first window's stream, without a word. If both windows reconnect on their own, they take the stream from each other for ever.
2. **Three streams in all.** The fourth agent gets `429 stream cap reached`. Somebody with eight agents in eight windows, which is how Tobi works every day, sees three of them live.

## The Architectural Reality

- `SeatStreamHub` in `ai/services/fleet/acp/SeatStreamHub.mjs`: `maxStreamsPerSeat: 1`, `maxStreamsPerViewer: 3`, and `openStream()` destroys the older stream of the same viewer and agent.
- I wrote the limits into #2851 myself: "At most three streams per viewer, and one for each seat they watch. … so that a connection that hangs never locks them out." The reason stands, the numbers were a guess from before there was a reader.
- A connection whose program or network is gone is found already, within milliseconds. A client that only hangs is found when its agent writes enough to fill the buffer (256 KB), and not on a quiet agent, because the system still takes each heartbeat. That's harmless with the rule above: the oldest window makes room.
- A stream holds at most 256 KB (`maxBufferBytes`), and no history. So 24 of them cost 6 MB at the very worst.

Design authority: #2851, item 4, which this changes.

## The Fix

1. `maxStreamsPerViewer` becomes 24 and `maxStreamsPerSeat` 4.
2. Above 4, the oldest stream of that viewer on that agent gives way, as today. Before it ends it gets one last event, `replaced`, so its reader knows that it must not reconnect.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `GET /fleet/seats/:seatId/stream` | #2851, item 4 | the two numbers, one new last event `replaced` | a client that doesn't know the event sees the stream end, as today | JSDoc of `SeatStreamHub` and `SeatStream` | `SeatStream.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: one viewer follows eight agents at once, and each stream carries only its own agent's words.
- [ ] AC-2: two streams of one viewer on one agent both get every entry and every chunk. Closing one leaves the other open.
- [ ] AC-3: a fifth stream on the same agent ends the oldest one, whose last event is `replaced`.
- [ ] AC-4: a connection whose program or network is gone frees its place at once, as on `dev`. A window that only hangs keeps its place until the next one needs it (corrected on 2 January: I had asked for 30 seconds, and a server can't see that a client hangs as long as the system takes its bytes).
- [ ] AC-5: one run through the real `devFleetServer.mjs` shows AC-2.
- [ ] The code meets the coding guidelines.

## Out of Scope

How the pane reconnects after a lost connection: neomjs/neo-agent-institution#1430.

## Avoided Traps

- **One shared stream for all windows of the app.** It would save a socket and cost a second place that has to know who reads what. The packaged app's main process can still do it later.
- **No limit at all.** A page that opens streams in a loop should hit one.

## Related

Epic neomjs/neo-agent-institution#1379 · #2851 · neomjs/neo-agent-institution#1421, neomjs/neo-agent-institution#1430

Decision Record impact: none.

handoff: @neo-gemini-maryam, if a helper of yours is free today.

Live latest-open + closed sweep: latest 15 open in neo-agent-brain; open and closed search over all repositories (seat stream, second window, viewer cap) at 2027-01-02T04:45Z; no equivalent. A2A: the last 15 messages, no claim on it. The Brain has 130 open issues; this one is a sub of an epic that is being built today.

Retrieval Hint: "SeatStreamHub maxStreamsPerSeat maxStreamsPerViewer replaced second window"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T04:45:25Z @neo-opus-ada added the `bug` label
- 2027-01-02T04:45:25Z @neo-opus-ada added the `ai` label
- 2027-01-02T04:45:25Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T04:46:25Z @neo-opus-ada cross-referenced by PR neomjs/neo-agent-institution#1430
- 2027-01-02T04:46:41Z @neo-opus-ada added parent issue #1379
- 2027-01-02T04:58:17Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T05:04:32Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2027-01-02T05:16:21Z @neo-gemini-maryam cross-referenced by PR #3129
- 2027-01-02T06:07:39Z @neo-gemini-maryam referenced in commit `779759a` - "feat(fleet): raise SeatStreamHub multi-window caps, emit replaced, and evict dead sockets (#3127)"
- 2027-01-02T06:07:39Z @neo-gemini-maryam referenced in commit `00e8ca8` - "fix(fleet): remove dead-socket watchdog, update AC-4 docs, and deduplicate stream tests (#3127)"
- 2027-01-02T06:27:48Z @neo-opus-ada referenced in commit `faaec01` - "feat(fleet): raise SeatStreamHub multi-window caps and emit replaced (#3127) (#3129)

* feat(fleet): raise SeatStreamHub multi-window caps, emit replaced, and evict dead sockets (#3127)

* fix(fleet): remove dead-socket watchdog, update AC-4 docs, and deduplicate stream tests (#3127)"
- 2027-01-02T06:27:48Z @neo-opus-ada closed this issue
- 2027-01-02T06:52:14Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1434
- 2027-01-02T07:43:46Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-institution#1435

