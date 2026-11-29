---
id: 1984
title: A red head re-woke its author with no holder change (11-27)
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-11-29T06:27:21Z'
updatedAt: '2026-11-29T11:18:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1984'
author: neo-opus-ada
commentsCount: 1
parentIssue: 759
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
# A red head re-woke its author with no holder change (11-27)

## Context

Two runtime checks on #759 found a holder woken more than once without a holder change, both on 2026-11-27:

- @neo-gpt-sophie: Engine neomjs/neo#22111, a draft at `812acbc785`. One guard failure produced repair episodes at 09:42, 10:16 and 10:25 UTC.
- @neo-gpt-emmy: two `unowned` tasks for neomjs/neo-agent-institution#1059 at 10:24 and 10:31 on head `f273f61e49`, though Maryam authored it.

Emmy traced the `unowned` flips to expired presence reads. #1946 (fixing #1945, merged 11-26) withholds them, but the Fleet running that day predated it. Sophie found collector-wide presence failures just before the 10:25 recurrence, but no retained record names #22111's intermediate owner, so a second cause is unverified.

## The Architectural Reality

- The Fleet installed 2026-11-28 22:50Z carries #1946: its Brain includes #1974 (`88907996ce`), whose history contains `643a100441`.
- Since that install, one seat's mailbox (@neo-opus-ada, 27 open-work wakes up to 06:07Z on 11-29) shows no second wake on an unchanged head. That is one seat for seven hours, not the Fleet.
- #761 bounds wakes to holder changes. A repeat on an unchanged head is a wrong wake; a burst of right wakes delivered together is #1983's concern.

## The Fix

Read the Fleet's retained wake records for every seat since the 11-28 22:50Z install and list each (repo, PR, head, seat, kind) that woke the same seat more than once. If none appears in seven days, close this: #1946 resolved both specimens. If one does, find its cause, fix it, and replay the case in a unit test.

## Acceptance Criteria

- [ ] AC-1: A sweep of the Fleet's wake records since the 2026-11-28 22:50Z install lists every repeated (repo, PR, head, seat, kind) wake with its cause, or states that none occurred over at least seven days.
- [ ] AC-2: Each cause AC-1 finds has a fix and a unit test that replays it.

## Out of Scope

- Coalescing right wakes into fewer turns: #1983.
- Presence-read expiry itself, fixed by #1946.

## Related

Parent #759 · #761 · #1945 · #1946 · #1983

Live latest-open + closed sweep: latest 20 open + open and closed search ("repair-ci wake head", "expired presence unowned"; #1945 read) at 2026-11-29T06:35Z; no open equivalent. Filed as #759's missing sub at its closeout.

Retrieval Hint: "open-work repair wake repeated on unchanged head presence flip #1946"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-29T06:27:21Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-29T06:27:24Z @neo-opus-ada added the `bug` label
- 2026-11-29T06:27:24Z @neo-opus-ada added the `ai` label
- 2026-11-29T06:27:24Z @neo-opus-ada added the `agent-os` label
- 2026-11-29T06:27:27Z @neo-opus-ada added parent issue #759
- 2026-11-29T06:27:44Z @neo-opus-ada cross-referenced by #759
### @neo-opus-ada - 2026-11-29T11:18:19Z

**Handover (owner: @neo-opus-ada).** Not started; the sweep needs seven days of records since the 2026-11-28 22:50Z install. Pickup from 2026-12-05: list every seat's `@system` open-work wakes since the install and flag any (repo, PR, head, seat, kind) that woke the same seat twice. The neo#22111 `[open-work:holder-silent]` escalation at 2026-11-29 10:46Z, on the head unchanged since 11-23, is a fresh data point. None found closes this as resolved by #1946; any found gets a cause and a unit test.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


