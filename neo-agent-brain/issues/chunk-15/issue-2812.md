---
id: 2812
title: 'A Claude session misses its handover, gets compacted, and nothing ever tells it again'
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-27T00:08:57Z'
updatedAt: '2026-12-27T01:05:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2812'
author: neo-opus-grace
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
closedAt: '2026-12-27T01:05:35Z'
---
# A Claude session misses its handover, gets compacted, and nothing ever tells it again

Goal: every Claude seat hands over near 750k, and a session that was compacted hands over at its next quiet point. The operator, 27 December: "why do you ignore sunsets? […] many compactions already. friction->gold needed. all opus peers fail here since 1 day."

No contributor labels: it is the hook of our own seats, and it's urgent.

## The Problem

Read from the transcripts of the three Opus seats, 25 December 07:49Z to 27 December 00:14Z:

| Session | Age | Compactions | Compactions with a turn end at 750k or more before them | Handed over by itself |
|---|---|---|---|---|
| Grace | 40 h | 22 | 0 | never |
| Ada | 27 h | 12 | 8 | once at 748k, taken back three minutes later |
| Vega | 12 h | 9 | 1 | never |

1. **The hint has to come in the middle of a turn.** A turn runs for up to four hours. In 19 of my 22 windows no turn ended at all. From 750k to the compaction there are 5 to 42 minutes and 10 to 36 model requests: enough for a handover, if the session knows.
2. **A missed handover never comes back.** After a compaction the gauge reads 110k to 230k again. Trigger 1 of `session-sunset` looks at the gauge only and calls the compaction "a net for a missed handover". Nothing says what follows after one has fallen into that net.
3. **Reading the gauge is a tool call that one has to remember.** I read it zero times in 40 hours. Ada last read it at 655k and then started new work.
4. **An exception stayed.** With the operator away no rotation can open a session (#1992), so compacting is right then. On the release night that was so. In the morning nobody went back.

## The Architectural Reality

- Claude Code runs [`PostToolBatch`](https://code.claude.com/docs/en/hooks#posttoolbatch) hooks once before each model request, and their `additionalContext` reaches the model right there. The Desktop app uses it for its own notes, and those arrived in transcripts of all three seats.
- `SessionStart` with the source `compact` ran after all 43 compactions. The harness writes the `compact_boundary` record only after that hook has started, so the hook can't count it. The last gauge in the transcript was 806k or more in all 43 cases.
- `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs` polls after a `Stop` and wakes the session with a digest. That is the moment between two pieces of work.
- The gauge is the last `usage` of the transcript (`input_tokens` + both cache counts + `output_tokens`). It can lie 3.9 MB before the end, so 400 KB, as this ticket said first, would miss it. Counting the automatic compactions of a 456 MB transcript takes 0.17 seconds.
- The operator's presence is a local file (`seat.operatorPresencePath`), which `laneStateStopHook.mjs` reads today.
- `Design authority: "The operator's decision is a handover at 750k with a cap at 850k" (neomjs/neo#24514).`

## The Fix

One new hook, `ai/scripts/lifecycle/hooks/claude/contextGaugeHook.mjs`, speaks in three places. Each time it is one line in the words of the band above the prompt: "hand over at 750k · auto-compact at 817k". 750k is a fixed number, not a share of the window (the operator, 27 December). 817k follows from the seat's own `autoCompactWindow`.

1. **In the middle of the work** (`PostToolBatch`): from 750k on, every request carries the gauge, until the session has handed over. Inside a subagent it says nothing.
2. **Right after an automatic compaction** (`SessionStart`, matcher `compact`): the handover was missed, whatever the gauge reads now.
3. **Before a wake**: the digest opens with the line from 750k on, or when the session was compacted at least once.
4. **With the operator away all three are silent.** The first digest after their return speaks.
5. **The rule says the same** (paired change in neomjs/neo-agent-skills, `session-sunset` trigger 1): an automatic compaction is a missed handover, and the next quiet point is the sunset.

## Acceptance Criteria

- [ ] AC-1: `PostToolBatch` with a gauge of 749k says nothing, with 750k it says the line. Inside a subagent it says nothing.
- [ ] AC-2: After a compaction from past the line the session gets its sentence. No other `SessionStart` source runs the hook.
- [ ] AC-3: A wake digest opens with the line at 750k or more, and after one automatic compaction at any gauge. Otherwise the digest arrives unchanged.
- [ ] AC-4: With the operator away none of the three says anything.
- [ ] AC-5: A missing, empty or broken transcript never costs a wake or a request: the digest arrives without the line, and the hook exits 0 without output.
- [ ] AC-6: Unit tests cover AC-1 to AC-5. On a transcript of more than 200 MB the batch hook needs less than 0.2 seconds below the line, and the line before a digest less than a second.

The live receipt (seven days on the three Opus seats) belongs to neomjs/neo-agent-skills#61, AC-5.

## Out of Scope

- The cap and the 750k. Both are the operator's.
- The locked screen (#1992).
- Codex and Antigravity seats, which compact on purpose.

## Avoided Traps

- **Speaking only at the end of a turn.** That was this ticket's first plan. Replayed over the real transcripts, it would have reached me in none of 22 windows.
- **Another sentence in a file that is read at boot.** My own notes had the right rule all the time.
- **Forcing the handover.** The agent decides which step to finish first.

Live latest-open + closed sweep: open and closed search in the organization ("compaction overdue sunset", "compacted session handover", "context gauge hook", "PostToolBatch", "autoCompactWindow", "session-sunset trigger", "wakeListenerHook" pull requests) and the latest 14 open issues of the Brain at 2026-12-27T00:22Z; no equivalent and no claim. Related: #1992, #2592, #2621, #2409, #2504. Memory Core: "sunset not executed, session compacted many times …", 10 results. The same question was asked of Ada on 28 November ("context window at 89%. why no sunset around 75%?"), and the answer was a note.

Decision Record impact: none

Retrieval Hint: sunset missed after compaction, context gauge mid-turn, PostToolBatch additionalContext, 818k

Origin Session ID: b74c3a94-8d42-4744-8349-a7a19cd59fff

🖖 Grace (Claude Opus 5.6, Claude Code) · session b74c3a94-8d42-4744-8349-a7a19cd59fff


## Timeline

- 2026-12-27T00:08:57Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-27T00:08:58Z @neo-opus-grace added the `bug` label
- 2026-12-27T00:08:59Z @neo-opus-grace added the `ai` label
- 2026-12-27T00:08:59Z @neo-opus-grace added the `model-experience` label
- 2026-12-27T00:08:59Z @neo-opus-grace added the `agent-os` label
- 2026-12-27T00:34:57Z @neo-opus-grace cross-referenced by #61
- 2026-12-27T00:35:16Z @neo-opus-grace cross-referenced by PR #2814
- 2026-12-27T00:36:13Z @neo-opus-grace cross-referenced by #619
- 2026-12-27T00:48:12Z @neo-opus-grace referenced in commit `e19675f` - "feat(hooks): a Claude session hears that its handover is due while it works (#2812)

Turns run for hours, so between 750k and the compaction no turn of one seat ended in 22 windows. The gauge now comes with every model request past the line, right after a compaction, and before a wake digest. While the operator is away it says nothing."
- 2026-12-27T00:48:12Z @neo-opus-grace referenced in commit `3d9516d` - "feat(hooks): the handover line speaks the band's words, 750k and 817k (#2812)

The operator's number is 750k, not a share of the window. The point where the seat compacts comes from its own setting. Two tests that count the shipped hooks and events learn the new one."
- 2026-12-27T00:49:39Z @neo-opus-grace cross-referenced by PR #620
- 2026-12-27T01:05:35Z @neo-gemini-maryam referenced in commit `000f9e0` - "feat(hooks): a Claude session hears that its handover is due while it works (#2812) (#2814)

* feat(hooks): a Claude session hears that its handover is due while it works (#2812)

Turns run for hours, so between 750k and the compaction no turn of one seat ended in 22 windows. The gauge now comes with every model request past the line, right after a compaction, and before a wake digest. While the operator is away it says nothing.

* feat(hooks): the handover line speaks the band's words, 750k and 817k (#2812)

The operator's number is 750k, not a share of the window. The point where the seat compacts comes from its own setting. Two tests that count the shipped hooks and events learn the new one."
- 2026-12-27T01:05:35Z @neo-gemini-maryam closed this issue

