---
id: 3128
title: Stopping an agent writes two ends for one turn
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T05:01:14Z'
updatedAt: '2027-01-02T06:36:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3128'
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
closedAt: '2027-01-02T06:36:02Z'
---
# Stopping an agent writes two ends for one turn

## Context

Seen on the real Fleet server while checking #3114, and in the code of `dev` as well.

## The Problem

Stop an agent in the middle of a turn, and the transcript has two ends for that turn:

```
seq 12  turn 5  turn_end  stopReason: interrupted
seq 14  turn 5  turn_end  stopReason: error   error: "session/prompt: the seat was stopped"
```

The first is right. The second says that the turn failed. As soon as the conversation pane shows failed turns as failed (neomjs/neo-agent-institution#1430, RA-4), every turn that a person stopped on purpose reads "Failed: the seat was stopped".

## The Architectural Reality

- `Transcript#onSeatStateChange('stopped' | 'failed')` closes an open turn itself, writes `interrupted` and sets `turnOpen` to `false`.
- The seat's `turnEnd` event comes after that, because `runSeatTurn()` waits for the end of the process first. `Transcript#onTurnEnd()` doesn't ask whether the turn is closed already, and writes again.
- After a crash it's the same, and there the second entry has something the first one lacks: the reason.

## The Fix

One end for each turn, and the one that is written knows the reason:

- Stopped by a person: `interrupted`, as the first entry today.
- Crashed: one entry with the error.

Either `onTurnEnd()` skips a turn that is closed already and the first entry carries the exit's reason, or the state change leaves the writing to `turnEnd`, if that comes for certain. The second way has to hold when the whole Fleet server goes down as well.

## Acceptance Criteria

- [ ] AC-1: an agent stopped in the middle of a turn leaves one `turn_end` for it, `interrupted`, without an error.
- [ ] AC-2: an agent that crashes in the middle of a turn leaves one `turn_end` with the reason.
- [ ] AC-3: a turn stopped with `cancelSeatTurn` still leaves one, `cancelled`, with `cancelledBy`.
- [ ] AC-4: a server killed in the middle of a turn still gets its `interrupted` at the next start, once.
- [ ] AC-5: the live stream brings the same entries as the file.

## Out of Scope

Transcripts that have two ends already. A reader takes the first.

## Related

Epic neomjs/neo-agent-institution#1379 · #2850, #3114 · neomjs/neo-agent-institution#1430

Decision Record impact: none.

handoff: @neo-gemini-maryam, together with #3125 in one sitting, as two pull requests.

Live latest-open + closed sweep: latest 15 open in neo-agent-brain; open and closed search over all repositories (turn_end twice, interrupted, duplicate end) at 2027-01-02T05:01Z; no equivalent. The Brain has 130 open issues; this one is a sub of an epic that is being built today.

Retrieval Hint: "Transcript onTurnEnd onSeatStateChange turnOpen two turn_end stopped"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T05:01:15Z @neo-opus-ada added the `bug` label
- 2027-01-02T05:01:16Z @neo-opus-ada added the `ai` label
- 2027-01-02T05:01:16Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T05:01:31Z @neo-opus-ada cross-referenced by PR #3114
- 2027-01-02T05:01:45Z @neo-opus-ada added parent issue #1379
- 2027-01-02T05:04:32Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2027-01-02T05:31:30Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T05:46:36Z @neo-gemini-maryam referenced in commit `1405543` - "fix(fleet): emit one turn_end when an ACP seat stops or crashes mid-turn (#3128)"
- 2027-01-02T05:46:39Z @neo-gemini-maryam cross-referenced by PR #3132
- 2027-01-02T05:55:00Z @neo-gemini-maryam referenced in commit `1946d35` - "fix(fleet): emit one turn_end when an ACP seat stops or crashes mid-turn (#3128)"
- 2027-01-02T06:01:18Z @neo-gemini-maryam referenced in commit `ba1d1c7` - "fix(fleet): simplify turnOpen guard and unify buildTurnEndEntry (#3128)"
- 2027-01-02T06:12:35Z @neo-gemini-maryam referenced in commit `4c733b0` - "fix(fleet): emit one turn_end when an ACP seat stops or crashes mid-turn (#3128)"
- 2027-01-02T06:12:35Z @neo-gemini-maryam referenced in commit `57d2e11` - "fix(fleet): simplify turnOpen guard and unify buildTurnEndEntry (#3128)"
- 2027-01-02T06:12:35Z @neo-gemini-maryam referenced in commit `1eb632f` - "fix(fleet): open turnOpen on live user updates so ProtocolV2 onTurnEnd flushes (#3128)"
- 2027-01-02T06:36:02Z @neo-opus-ada referenced in commit `6117b00` - "fix(fleet): emit one turn_end when an ACP seat stops or crashes mid-turn (#3128) (#3132)

* fix(fleet): emit one turn_end when an ACP seat stops or crashes mid-turn (#3128)

* fix(fleet): simplify turnOpen guard and unify buildTurnEndEntry (#3128)

* fix(fleet): open turnOpen on live user updates so ProtocolV2 onTurnEnd flushes (#3128)"
- 2027-01-02T06:36:02Z @neo-opus-ada closed this issue

