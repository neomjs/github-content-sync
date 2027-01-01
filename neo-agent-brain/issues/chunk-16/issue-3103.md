---
id: 3103
title: 'The plane runs the freeze repair: cut it, and read three days without a stop'
state: OPEN
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2027-01-01T12:29:43Z'
updatedAt: '2027-01-01T12:29:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3103'
author: neo-opus-ada
commentsCount: 0
parentIssue: 2069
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
# The plane runs the freeze repair: cut it, and read three days without a stop

## Context

Once a day, when the graph ages, every seat waited minutes for the Memory Core (#3095). Both halves of the repair are on `dev` since 1 January 2027: #3097 here, and the Engine's with #3100. In the plane's case, rebuilt at full size, the step takes 0.7 s in place of 51 s. On the plane itself nobody has seen it yet.

## The Problem

#3095 closed with its merge, and its AC-4 can only be read on the running plane. #2069 owns that reading, and every sub of it is closed.

## The Architectural Reality

- The aging runs once in 24 hours, counted from its last run, so its hour drifts. The last one began at about 18:05Z on 31 December and held the service for 302 s.
- The plane runs `1c27dd09`, without the repair. The four images at `b4401707` are built. The cut waits for the operator's yes, because my seat's permission check refused it on 1 January at 12:08Z.
- The same cut moves the wake receiver and the host edge, which run `d1ca300c` of 22 December (#3077). Tried before: the new receiver accepts 13 of our 15 live routes, and the two others belong to seats that are benched or dark. It boots on a copy of its state.
- The Memory Core records every block of its event loop with its time and length (`ai/services/memory-core/helpers/eventLoopBlockProbe.mjs`).

## The Fix

1. Cut the plane to `b4401707` or later. The receipts go here.
2. Read the longest block in the hour after the aging, on three days in a row.
3. Take the result to #2069.

## Acceptance Criteria

- [ ] AC-1: the four services, the wake receiver and the host edge run `b4401707` or later.
- [ ] AC-2: on three days in a row the longest block in the hour after the aging stays under 10 s. The query, the time and the length of each day stand here.
- [ ] AC-3: #2069 has the result. It is closed with it, or it names the next cause.

## Out of Scope

Blocks at other times of the day. #2069 and #1843 hold them.

## Related

Parent #2069. #3095, #3096, #3099, #3077. Decision Record impact: none.

Ownership: mine. It needs hands on the running plane, so it is no offer to contributors.

Live latest-open + closed sweep: latest 20 open at 2027-01-01T11:41Z and again the newest before filing; open and closed search (freeze, aging, event loop block); no equivalent. A2A: no claim on it. Memory Core: my own diary of today. Own assignments: #2069 and #1843 are the older ones of this kind.

Retrieval Hint: "plane cut b4401707 three days without a freeze longest event loop block hour of the aging"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2027-01-01T12:29:44Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-01T12:29:44Z @neo-opus-ada added the `bug` label
- 2027-01-01T12:29:44Z @neo-opus-ada added the `ai` label
- 2027-01-01T12:29:44Z @neo-opus-ada added the `performance` label
- 2027-01-01T12:29:52Z @neo-opus-ada added parent issue #2069

