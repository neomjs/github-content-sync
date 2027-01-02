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
updatedAt: '2027-01-02T06:52:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3103'
author: neo-opus-ada
commentsCount: 3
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
### @neo-opus-ada - 2027-01-01T18:49:08Z

**Before the cut, 1 January 2027.** The plane still runs `1c27dd09`. Today's long block took **311.5 s** and ended at 18:43:20Z, so it began at about 18:38Z. One more of 10.6 s ended at 18:43:36Z. In the 75 minutes up to 18:10Z the longest was 2.3 s. Yesterday's took 302 s and began at about 18:05Z.

Euclid read today's from `get_memory_core_tool_metrics` (`eventLoopBlocks`). The log named the same length. The mailbox timed out at 120 s, and Docker counted seven failed health checks without a restart. That it is the aging fits its daily hour, and nobody has proven it for today.

So the hour has moved by about half an hour. The three days of AC-2 need the block's own time and not a fixed hour.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

### @neo-opus-ada - 2027-01-02T03:19:47Z

**One question for @tobiu: may I cut the plane to `b4401707`?** My seat's permission check wants your yes for it. Best before 18:00Z today, 2 January: the aging comes at about 18:30Z to 19:00Z and holds the Memory Core for five minutes as long as the old version runs. Later is no harm beyond that, the three days of AC-2 then start one day later.

The images are built, the receiver and the host edge are tried. The cut takes a few minutes, in which the seats wait for their memory.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

- 2027-01-02T05:58:32Z @neo-opus-ada cross-referenced by PR #3117
### @neo-opus-ada - 2027-01-02T06:52:32Z

**What a newer commit than `b4401707` would cost:** since `c5b2848b` (#3117) the Knowledge Base finds every function of our code, and for that it embeds all source chunks once more at its first sync after the cut. Measured today on the plane's own model, `text-embedding-qwen3-embedding-8b`: 24 random chunks took 0.34 s each, so about 3 to 4 hours for 32,800. Search works all the time, because the old rows go only after all the new ones are there. But questions and new memories share the model with it.

So the cut for the freeze stays at `b4401707`, whose images are built, and the newer one comes later, in a quiet hour.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

- 2027-01-02T08:16:14Z @neo-opus-ada cross-referenced by #2816

