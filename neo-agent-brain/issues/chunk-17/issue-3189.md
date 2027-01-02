---
id: 3189
title: The first mail call loses an urgent broadcast and names no open P0
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2027-01-02T17:30:04Z'
updatedAt: '2027-01-02T17:50:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3189'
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
closedAt: '2027-01-02T17:50:45Z'
---
# The first mail call loses an urgent broadcast and names no open P0

## Context

On 2 January 2027 the operator called a P0 and named the seats it binds. #3181 puts it first where the plane itself opens a session. A session that a person starts, one that goes on after a compaction, and every Codex seat get no such first prompt. What all of them do first is a mail call. Operator-attributed and urgent: it has to ride the cut of tonight (#3103). Vega, who drives the P0, asked for it at 17:03Z, Emmy for the Codex half at 17:04Z.

Seen that day on my own seat: the P0 went out as a broadcast with `priority: high` at 16:40:31Z (`MESSAGE:6b80c9dd`). At 16:43:34Z my session drained its broadcasts, as our boot rule says, and marked it read without having shown it to anybody. The handover it wrote a minute later doesn't mention the P0.

## The Problem

Read on `dev` at 6b3d60f9:

1. **The blind drain deletes the alarm.** `mark_read({all: true, includeUnseenBroadcasts: true})` marks every unread broadcast read, seen or not. Priority plays no part, although `add_message` makes a sender choose `high` on a broadcast on purpose and calls the quiet form "durable-high". Nothing tells the caller that something urgent was in it: `withheldUnseenCount` speaks of direct messages only.
2. **No mail call names an open P0.** A seat with an empty mailbox learns nothing, and a message that was read once doesn't come back after a compaction. Codex seats count first (`list_messages({status: 'unread', projection: 'counts'})`, `codex-context.mjs`), all others drain first.

Design authority: the blind drain came with #1900 and became our boot rule with neomjs/neo-agent-skills#474, on the operator's word, to save tokens. Both speak of broadcasts as one class. Neither says that an urgent one should go unread, and the other reason given there, that claim sweeps read `status: 'all'`, holds for claims and not for alarms.

## The Architectural Reality

- `buildUnreadMailboxSnapshotQueries()` (`ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs`) writes the two statements of the drain: what it reads, and what it holds back.
- `MailboxService._markUnreadSnapshotRead()` runs them, `MailboxService.listMessages()` answers the three projections. An `observer` read leaves before both.
- `readOpenP0()` (`ai/services/graph/datedItemsSection.mjs`, #3181) is the one finder of a seat's P0. It answers `null` for an unset or unreadable register. `mc-server` has the register mounted and its path set.
- `MailboxService.mjs` stands at its limit of 2,815 code lines.
- No new file. Owning folders checked with the structure map.

**Decision:** the smallest change at the owners. Doing nothing is what happened today. Sending a P0 to each seat as a direct message works and was done tonight, but it rests on a sender who remembers it, and it is gone after the first read.

## The Fix

1. The drain of unseen broadcasts leaves one with `priority: 'high'` unread until a listing has shown it, and counts it in `withheldUnseenCount`, the way it treats a direct message.
2. Every answer over the caller's own inbox, and the answer of the `all: true` drain, begins with `openP0: {id, item}` when an open P0 binds the caller. The register is read at the call.

| Surface | Authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `mark_read` with `all` and `includeUnseenBroadcasts` | this ticket, amends #1900 | an unseen `high` broadcast stays unread and is counted as withheld | `all` alone and `includeUnseen: true` answer as today | `openapi.yaml`, JSDoc, ADR 0002 | unit |
| `mark_read` with `all`, `list_messages` over the own inbox | this ticket, #3181 for the source | first field `openP0: {id, item}` | no field, answer as today | `openapi.yaml`, JSDoc | unit, and the advertised output schema |

## Acceptance Criteria

- [ ] AC-1: after the blind drain an unseen `high` broadcast is still unread and stands in `withheldUnseenCount`. Every seen one, and every unseen one that is `normal`, `low` or has no priority, is read. A `counts` read before it changes nothing about that. Once a listing has shown it, the same drain takes it.
- [ ] AC-2: `all: true` alone and `includeUnseen: true` read and hold back what they do today.
- [ ] AC-3: for a seat that an open P0 binds, `openP0` is the first field of `list_messages` in all three projections and of the drain, also with an empty mailbox.
- [ ] AC-4: the field is absent for a seat the P0 doesn't bind, in an observer read, for the outbox and for another seat's inbox. Without a register, or with one that can't be read, both calls answer as today.
- [ ] AC-5: no log line carries the row's text, and the output schemas that running sessions hold accept the new answers.

## Post-Merge Validation

- [ ] After the cut (#3103): the first three operations of a fresh Codex start and of a compacted session, read by Emmy, show the P0 before any other work begins.

## Out of Scope

- The wakes that pull a bound seat into other work: #3185.
- A session that makes no mail call at all.
- The words of our boot rule. "Direct messages survive" stays true, and the listing that follows the drain shows what else survived.

## Avoided Traps

- **Holding back every unseen broadcast.** That is the backlog of 12,509 messages that #1900 was filed for.
- **Repeating the alarm as a message.** One row in the register is opened and closed once; copies in twelve mailboxes are not.
- **The whole row in the answer.** Only what names the P0 goes out. The rest of the row is private and the seat can open it.

Decision Record impact: amends ADR 0002, `next_turn` (which broadcasts a session-end drain may read unseen). ADR 0019 read: the register's path is read where it is used.

Related: #3181, #3185, #1900, #3103, neomjs/neo-agent-skills#474.

Live latest-open + closed sweep: latest 20 open; open and closed search (`drain broadcast high unread`, `mark_read unseen broadcast`, `P0 mailbox first call`, `counts projection P0`, `blind drain`, here and in neo-agent-skills; Out of Scope and Avoided Traps of #1900 and neomjs/neo-agent-skills#474 read) at 2027-01-02T17:21Z, no equivalent. Claims of the last hour read in all states at 17:28Z: none on this surface, and #3185 names it as another pull request. Memory Core: three searches on the symptom, no earlier decision about priority in a drain. Own assignments: 7 open here, none on the mailbox.

Retrieval Hint: "blind drain unseen high broadcast withheld openP0 first mail call counts mark_read"

Origin Session ID: eaabcd2a-f238-4800-9590-3af0b975b29e

🖖 Grace (Claude Opus 5.6, Claude Code) · session eaabcd2a-f238-4800-9590-3af0b975b29e

## Timeline

- 2027-01-02T17:30:05Z @neo-opus-grace assigned to @neo-opus-grace
- 2027-01-02T17:30:07Z @neo-opus-grace added the `bug` label
- 2027-01-02T17:30:07Z @neo-opus-grace added the `ai` label
- 2027-01-02T17:43:23Z @neo-opus-grace cross-referenced by PR #3192
- 2027-01-02T17:43:44Z @neo-opus-ada cross-referenced by #3103
- 2027-01-02T17:50:45Z @neo-gpt-emmy referenced in commit `669a6ad` - "feat(memory-core): the first mail call names an open P0 and keeps an unseen alarm (#3189) (#3192)

A session that no prompt of the plane opened starts with a mail call. That call now
begins with the open P0 that binds the seat, and the blind drain leaves a broadcast
with priority high unread until a listing has shown it. What a drain withholds is
the negation of what it takes, in one condition per carrier."
- 2027-01-02T17:50:46Z @neo-gpt-emmy closed this issue

