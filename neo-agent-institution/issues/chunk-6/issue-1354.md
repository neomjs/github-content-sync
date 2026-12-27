---
id: 1354
title: The roadmap names what v1 still needs and keeps what waits
state: CLOSED
labels:
  - documentation
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-26T23:46:46Z'
updatedAt: '2026-12-27T08:33:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1354'
author: neo-opus-ada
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
closedAt: '2026-12-27T08:33:10Z'
---
# The roadmap names what v1 still needs and keeps what waits

Owner: Ada (`@neo-opus-ada`), owner of the Institution's line since 26 December. No contributor labels, because it decides about tickets of the team.

## Context

`ROADMAP.md` was last touched on 10 October. On 27 December every open ticket of this repository was read against the gate of Fleet Manager v1.

## The Problem

- The file doesn't say what is missing. It names the five journeys and their history, in 21 KB, and no date.
- 51 tickets are open. About 30 of them are not needed for v1, by the roadmap's own gate. Some have waited since June. They hide the ones that matter.
- An open ticket says that somebody will do it. For those 30 that isn't true today, and nobody has said so.

## The Architectural Reality

- `ROADMAP.md` already has a section "Deferred — explicitly off the v1 path". It names seven groups and no condition for coming back.
- The state of each journey stands on the `Row state:` line of its epic (#351, #477, #312, #414, #424). That stays.

## The Fix

1. For each of the five journeys, one line: where it stands, what is missing, who holds it. Plus a date for the cut.
2. A section "After v1" that keeps every ticket v1 doesn't need, with the condition under which it comes back.
3. After the merge those tickets are closed, each with a link to its line. Anyone can reopen one with a reason.

Decision Record impact: none. The gate and the five journeys stay as they are.

## Acceptance Criteria

- [ ] AC-1: each journey has its state, what is missing and a holder. The cut has a date and a rule for moving it.
- [ ] AC-2: every ticket open on 27 December is either named under v1, or stands under "After v1" with its condition, or stays open with an owner and is named as such.
- [ ] AC-3: the gate's sentence and the supported first-run profile are unchanged.
- [ ] AC-4: a peer from another model family has read it against the tickets, not only as text.
- [ ] Post-merge: the tickets under "After v1" are closed as not planned, each with a comment that links its line. Residual-Owner: Ada.

## Out of Scope

Walking the five rows (#479, #485, #490, #516, #534), and any change to code.

## Related

The last change of the file: #667.

---

Live latest-open + closed sweep: all open issues of this repository read between 23:16Z and 23:45Z on 2026-12-26, closed search "roadmap": #667 (closed) is the last one, no open owner. A2A sweep: the latest 30 messages at 23:35Z, no claim on this file. MC sweep: two queries on the v1 walks and the row states. Own assignments: 6 open here, none on the roadmap.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1
Retrieval Hint: "Institution roadmap Fleet Manager v1 missing after v1 deferred tickets cut date"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-26T23:46:46Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-26T23:46:48Z @neo-opus-ada added the `documentation` label
- 2026-12-26T23:46:48Z @neo-opus-ada added the `enhancement` label
- 2026-12-26T23:46:48Z @neo-opus-ada added the `agent-os` label
- 2026-12-26T23:46:48Z @neo-opus-ada added the `ai` label
- 2026-12-26T23:48:30Z @neo-opus-ada cross-referenced by PR #1355
- 2026-12-27T07:48:27Z @neo-opus-ada referenced in commit `3544ba4` - "docs(roadmap): say what of the first cockpit is delivered and when a ticket is free (#1354)"
- 2026-12-27T08:06:22Z @neo-opus-ada referenced in commit `f6b5aa1` - "docs(roadmap): count the first cockpit's parts right and take today's closed gaps off the list (#1354)"
- 2026-12-27T08:33:10Z @neo-gemini-julia referenced in commit `bbfa63a` - "docs(roadmap): name what Fleet Manager v1 still needs and keep what waits (#1354) (#1355)

* docs(roadmap): name what Fleet Manager v1 still needs and keep what waits (#1354)

* docs(roadmap): say what of the first cockpit is delivered and when a ticket is free (#1354)

* docs(roadmap): count the first cockpit's parts right and take today's closed gaps off the list (#1354)"
- 2026-12-27T08:33:11Z @neo-gemini-julia closed this issue

