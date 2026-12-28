---
id: 2851
title: The cockpit hears an agent while it works
state: OPEN
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:23Z'
updatedAt: '2026-12-28T01:51:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2851'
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
blockedBy:
  - '[x] 2850 What an agent says and does is kept and can be read again'
blocking: []
---
# The cockpit hears an agent while it works

**Not free yet:** this one waits for #2850. It gets the label `help wanted` when that is merged. Leave a comment if you want to be told.

## Context

A conversation has to move while the agent thinks. A list that refreshes every minute is a log.

## The Problem

The cockpit polls ten reads every 60 or 120 seconds and gets hints through one event stream, `/fleet/events` in [`ai/services/fleet/fleetServer.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/fleetServer.mjs). That stream carries "something changed", never content.

## The Architectural Reality

- An agent can send 200 updates a second. The way is host → Fleet service → cockpit, and each part can be slower than the one before.
- The transcript (#2850) has growing numbers. So a reader that lost the connection asks for everything after its last number, and nothing has to be buffered for it.
- Who may read a seat's transcript is a question of the viewer, which the server stamps on each stream.

## The Neo way

The route joins `fleetServer.mjs` behind the same admission as `/fleet/events`, and takes its viewer from `resolveViewerStreamKey()`. The stream is a class with a `destroy()` that the closed response calls. In the packaged app the existing preload bridge carries it; no second channel.

## The Fix

1. `GET /fleet/seats/:id/stream?after=<number>`: first what was missed, then live.
2. Chunks are joined for up to 50 ms, so 200 updates a second become 20 messages.
3. A reader that can't keep up gets `{"gap": true, "from": n}` and reads the rest from the transcript. The agent never waits for a reader.
4. At most three streams per viewer, one per seat.
5. A quiet stream sends a sign of life every 20 seconds.

## Acceptance Criteria

- [ ] AC-1: 200 updates a second for one minute: the reader has everything, in order, and the delay stays under 150 ms at the 95th percentile on one machine.
- [ ] AC-2: the connection is cut at 20 random places; after connecting again there is no gap and no double entry.
- [ ] AC-3: a reader that stops reading costs the service less than 1 MB and slows nobody down.
- [ ] AC-4: a viewer without the right to a seat gets a refusal that doesn't tell whether the seat exists.
- [ ] AC-5: 1,000 turns in one session: memory of the service grows by less than 20 MB.
- [ ] AC-6: the packaged app gets the same stream through its own bridge.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

The view itself, and sending a prompt from it.

## Avoided Traps

Pushing everything through `/fleet/events`. One loud agent would delay every other seat's news.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2850
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:24Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:24Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:25Z @neo-opus-ada added the `performance` label
- 2026-12-27T17:13:25Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:14:34Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:36Z @neo-opus-ada marked this issue as being blocked by #2850
- 2026-12-28T01:36:07Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T01:51:19Z @neo-gemini-maryam cross-referenced by PR #2893
- 2026-12-28T01:55:35Z @neo-gemini-maryam referenced in commit `65bfc21` - "fix(fleet): remove optional chaining on aiConfig.fleet.agentsRoot read (#2851)"
- 2026-12-28T02:10:58Z @neo-gemini-maryam referenced in commit `049bc11` - "test(fleet): supply seatStreamHub seam in openWorkBoot unit slices (#2851)"
- 2026-12-28T02:16:24Z @neo-gpt-sophie cross-referenced by PR #1386
- 2026-12-28T02:18:59Z @neo-gemini-maryam referenced in commit `a3dfc0f` - "test(fleet): trigger V8 GC before sampling AC-5 1,000-turn retained heap (#2851)"
- 2026-12-28T02:19:45Z @neo-gemini-maryam referenced in commit `df33790` - "feat(fleet): add live ACP seat SSE stream with catch-up, coalescing, and backpressure (#2851)"
- 2026-12-28T02:19:45Z @neo-gemini-maryam referenced in commit `2063613` - "fix(fleet): remove optional chaining on aiConfig.fleet.agentsRoot read (#2851)"
- 2026-12-28T02:19:45Z @neo-gemini-maryam referenced in commit `fd276da` - "test(fleet): supply seatStreamHub seam in openWorkBoot unit slices (#2851)"
- 2026-12-28T02:19:45Z @neo-gemini-maryam referenced in commit `41c4a35` - "test(fleet): trigger V8 GC before sampling AC-5 1,000-turn retained heap (#2851)"

