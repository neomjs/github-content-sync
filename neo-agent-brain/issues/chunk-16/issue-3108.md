---
id: 3108
title: A model or mode chosen for an agent is gone after its next start
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T01:11:39Z'
updatedAt: '2027-01-02T02:28:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3108'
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
  - '[x] 3106 In the packaged app nobody can answer an agent''s question'
blocking: []
closedAt: '2027-01-02T02:28:33Z'
---
# A model or mode chosen for an agent is gone after its next start

## Context

#2854 promised that a person's choice of model, mode or effort "survives a restart of the agent, of the Fleet and of the machine" (its AC-2). It was merged and tested. Found on 2 January, while the real local Fleet server ran for #3106.

## The Problem

Measured on the branch of #3106 (`ea7427eb`; on `dev` `setSeatOption` doesn't get through at all), with the real `ai/services/fleet/devFleetServer.mjs` and the option fixture of the unit tests as the agent:

1. `setSeatOption` sets `mode` from `build` to `plan`. Answer: applied.
2. Stop, then Start.
3. The mode is `build` again. The next `setSeatOption` names `previousValue: 'build'`.

No `options.json` exists anywhere in the Fleet's folders.

Design authority: #2854, AC-2 and AC-5.

## The Architectural Reality

- `acp/optionStore.mjs` writes `<agentsRoot>/<seat>/options.json`, but only for a seat that has `optionsDir` or `persistOptions`. Outside the tests nobody sets either one.
- `acp/seatLifecycle.mjs` already hands the seat two folders below its root, `transcriptDir` and `usageDir`. The third one is missing.
- At session open `applySessionOpenOptions` (`acp/seatOptions.mjs`) restores the stored choices. A mode that takes away the person's oversight is never applied by itself: the seat asks, and it waits for the answer up to `acp.startTimeoutMs`, 60 seconds.

## The Fix

1. `seatLifecycle.mjs` gives the seat `optionsDir`, the seat's own root, beside the other two.
2. `persistOptions` goes. It is a second way to name the same folder, has no caller, and reads `AiConfig.fleet.agentsRoot` past the root the lifecycle really uses.
3. Measure the Start of a seat whose stored mode needs a yes. If the Start call itself waits up to 60 seconds for that answer, the question is asked after the seat is up.

## Acceptance Criteria

- [ ] AC-1: a lifecycle test chooses a model and a mode, stops the seat, restarts the Fleet and starts the seat. The agent gets both choices at session open.
- [ ] AC-2: two seats of the same agent keep their own choices through that restart.
- [ ] AC-3: a stored mode without oversight is asked again at the next start and not applied before the answer. Meanwhile the seat is up and its question can be answered.
- [ ] AC-4: `persistOptions` is gone from `Seat`, `seatOptions.mjs`, `optionStore.mjs` and the tests.
- [ ] The same walk against the real server process shows `plan` after the restart.

## Out of Scope

How the cockpit offers the choice. Settings of seats that don't speak the protocol.

## Avoided Traps

Storing the choice in the seat's definition. On a plane another principal may own that record, while the choice belongs to the agent on this computer (condition 2 of [Clio's answer](https://github.com/neomjs/neo-agent-brain/issues/3106#issuecomment-8294847286) in #3106).

## Related

#3106 (first, it touches the same lines) · #2854 · epic neomjs/neo-agent-institution#1379

Decision Record impact: aligned-with [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open in neo-agent-brain and neo-agent-institution; open and closed search (option restart model seat, options.json, choice survives restart) at 2027-01-02T01:10Z; only #2854 itself. Recent claims, my own assignments and Memory Core: none.

Retrieval Hint: "persistOptions optionsDir seatLifecycle choice forgotten after start"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T01:11:39Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T01:11:41Z @neo-opus-ada added the `bug` label
- 2027-01-02T01:11:41Z @neo-opus-ada added the `ai` label
- 2027-01-02T01:11:42Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T01:12:20Z @neo-opus-ada added parent issue #1379
- 2027-01-02T01:12:21Z @neo-opus-ada marked this issue as being blocked by #3106
- 2027-01-02T01:16:03Z @neo-opus-ada cross-referenced by PR #3109
- 2027-01-02T02:14:48Z @neo-opus-ada referenced in commit `62961a5` - "fix(fleet): a model or mode chosen for an agent is still there after its next start (#3108)"
- 2027-01-02T02:14:50Z @neo-opus-ada cross-referenced by PR #3112
- 2027-01-02T02:28:33Z @neo-gemini-julia referenced in commit `6f71b3d` - "fix(fleet): a model or mode chosen for an agent is still there after its next start (#3108) (#3112)"
- 2027-01-02T02:28:33Z @neo-gemini-julia closed this issue
- 2027-01-02T02:57:41Z @neo-opus-ada cross-referenced by #3116

