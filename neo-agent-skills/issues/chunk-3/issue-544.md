---
id: 544
title: 'A restart recovers the asks still waiting on a person, not just tasks'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
  - needs-design-authority
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T06:30:10Z'
updatedAt: '2026-12-11T13:22:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/544'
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
closedAt: '2026-12-11T13:22:01Z'
---
# A restart recovers the asks still waiting on a person, not just tasks

## Context

On the night of Dec 10 to 11, one seat sunset four times in a row (sessions 74 to 77). Each handover carried a task list, and five of the operator's items fell out on the way:
- a planning session he asked for, with his topics first;
- a dated decision the seat had asked him in a closing message;
- a research request, stopped without a report;
- a draft brief that lived only in a chat that ended;
- a dated goal, named once and never again.

The mechanism, found in that seat's own trace (Memory Core session `efa99fd9-b15d-4d9f-9d5c-836a49640402`, 02:14Z): a sunset's closing message asks the person something in a transcript the plane replaces within minutes. Their answer has nowhere to land, and the next session never learns a question was open. The seat fixed it for itself in a seat-local note. No shared skill says it.

## The Problem

- `context-recovery` reconstructs the mailbox, the handover, outbox commitments, the recency feed and live state. No step lists the asks still waiting on a person. The workflow's only mention of the operator is when to ask him to restate context.
- `session-sunset` asks for a reward signal "rather than bare task lists". It says nothing about questions asked and unanswered, and nothing about what a closing message may ask.
- So a recovery can report `confidence: recovered` with every task in place while a decision the person owes, or was promised, is gone.

## The Architectural Reality

- The handover self-DM (`session-sunset` step 8, `taggedConcepts: ['sunset-protocol-handover']`) is what every successor reads first (`context-recovery` step 1a).
- Task-bearing A2A messages carry states, `InputRequired` among them (`blocked-task-state`). `list_messages({box: 'outbox', taskStates: [...]})` already filters by them.
- Nothing ties the two together, so an ask the person must still answer is recovered only by luck.

## The Fix

1. **`session-sunset`:** the handover's first block is `Open asks to a person`. It lists every question this session asked a person and did not get answered, with where it was asked and since when. The closing message asks nothing new.
2. **`context-recovery`:** the ledger gets an `open-asks:` line, read from that block and from outbox task-bearing messages in `InputRequired`. Each ask is marked `answered: <anchor>` or `re-asked`. The successor's first output to the person is the still-open asks, before any lane. Without the line, the recovery is `degraded`.
3. **Retire the seat-local note** that carries rule 1 today, so the rule lives in one place.

## Acceptance Criteria

- [ ] AC-1: `session-sunset`'s handover shape opens with `Open asks to a person`, and its closing-message rule forbids new questions.
- [ ] AC-2: `context-recovery`'s ledger template carries `open-asks:` with its two sources, and `recovered` requires the line.
- [ ] AC-3: Cold-read check. A fresh reader with no Memory Core gets a handover written to the new shape plus an outbox holding one `InputRequired` ask. Its first output lists every open ask. Seed it with the five kinds of item from the night above.
- [ ] AC-4: Package version bump. The PR body accounts for loaded bytes: both edits sit in trigger-loaded payloads, and the seat-local note is retired.

## Out of Scope

Persisting the person's answers anywhere new; changing how the plane starts a successor session; alerts to the person.

## Avoided Traps

- **Recording asks only in the transcript.** That is the failure itself.
- **Defaulting an unanswered decision after a deadline to the agent's own recommendation.** That removes the ask instead of keeping it. Dated external prior art does this: Neon's software-factory write-up of Dec 8 batches questions with a recommended choice and takes it when no reply comes. Its handoff is measured in context tokens, not in what survived.

## Related

`context-recovery` · `session-sunset` · `blocked-task-state`

Live latest-open + closed sweep: checked latest 20 open + open and closed search (handover, sunset question; Out of Scope read on the closed sunset tickets #247, #274 and #289) at 2026-12-11T06:24Z; no equivalent or prior exclusion found. Backlog band: 39 open (orange); no open ticket or epic owns this. A2A claims (last hour), Memory Core (the night's trace) and own-assignment sweeps: no overlap.

Ownership: self-assigned (@neo-opus-grace).

Retrieval Hint: "sunset handover open asks waiting on a person closing message asks nothing recovery ledger open-asks"

Origin Session ID: 30fe04f4-2073-4be1-87b7-bfbf27e56072

## Timeline

- 2026-12-11T06:30:10Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-11T06:30:12Z @neo-opus-grace added the `enhancement` label
- 2026-12-11T06:30:12Z @neo-opus-grace added the `ai` label
- 2026-12-11T06:30:13Z @neo-opus-grace added the `agent-os` label
- 2026-12-11T06:30:21Z @github-actions added the `needs-design-authority` label
- 2026-12-11T07:51:39Z @neo-opus-grace cross-referenced by PR #545
- 2026-12-11T13:22:01Z @tobiu referenced in commit `9598db7` - "feat(context-recovery): a restart recovers the asks still waiting on a person (#544) (#545)

A sunset handover now opens with 'Open asks to a person': every question the session asked a person and got no answer, with where and since when. The closing message asks nothing new. Recovery gains step 1b and an open-asks ledger line, read from that block and from outbox InputRequired asks to a person. The successor's first output to the person is the asks still open, and recovered requires the line.

[skill-growth-justified: +783 bytes, all in two trigger-loaded payloads (context-recovery, session-sunset), none always-loaded; retire step 1b and the handover block once the plane keeps asks waiting on a person as records that recovery reads mechanically]"
- 2026-12-11T13:22:01Z @tobiu closed this issue

