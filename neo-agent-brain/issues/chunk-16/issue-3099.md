---
id: 3099
title: Half of the daily freeze stays until our Engine pin has the bulk removal
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2027-01-01T11:44:59Z'
updatedAt: '2027-01-01T12:02:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3099'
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
closedAt: '2027-01-01T12:02:00Z'
---
# Half of the daily freeze stays until our Engine pin has the bulk removal

## Context

Once a day, when the graph ages, every seat waits minutes for the Memory Core (#3095). Two fixes belong together: PR #3097 here, and neomjs/neo#25636 in the Engine, which is on its `dev` since 1 January 2027 as `459b1c4c0e`. The plane gets the second one only when our Engine pin moves.

## The Problem

`syncCache()` on the plane's case, rebuilt at full size (745,755 cached edges, 67,913 of them changed by the aging):

| | time |
|---|---|
| `dev` | 51.2 s |
| with #3097 | 26.1 s |
| with #3097 and the Engine's fix | 0.7 to 1.0 s |

On the plane the same work took 65 to 447 s. With #3097 alone about half of that would still stop every seat, every day.

## The Architectural Reality

- `package.json` pins `neo.mjs` to the archive of `9317847c28`, seven commits before the fix. `package-lock.json` holds the same address and its checksum.
- The graph keeps its edges in the Engine's `collection.Base`. Up to this pin, `splice()` searches the whole list for every item that leaves. From `459b1c4c0e` on, more than 100 items leave in one pass.
- The other six commits bring the scheduler's tooltips, the chat container, a fix for a record's `reset()`, an example, the claim bot's schedule and development packages.

Design authority: #3095 and PR #3097, "each fix works alone, and the plane needs both".

Precedent: #3092 moved the same two lines and nothing else of the dependencies.

## The Fix

Pin `neo.mjs` to `459b1c4c0e7cb6debfd0397f74ab8d5accb38c4b` in `package.json` and `package-lock.json`.

Signed choice: the smallest step. No change would leave half of the freeze. Patching the Engine's list here would be a second owner for the same code.

## Acceptance Criteria

- [ ] AC-1: both files name that commit, and the lock has the checksum npm computed for it.
- [ ] AC-2: the Brain's tests pass with it.
- [ ] AC-3: the rebuilt case at full size, with the pinned Engine and #3097, takes at most 2 s. The numbers stand in the pull request.

The reading on the plane stays with #3095 (AC-4) and #2069.

## Out of Scope

- Cutting the plane.
- A commit newer than the fix. Every one more would have to be looked at before the cut.

## Related

Parent #2069. #3095, #3097, neomjs/neo#25635. Decision Record impact: none.

Ownership: mine. No pickup label, because the plane is cut with it as soon as it is merged.

Live latest-open + closed sweep: latest 20 open; open and closed search (`Engine pin`) at 2027-01-01T11:41Z; no equivalent. 127 open issues, 5 open pull requests: the second half of a verified bug that stops every seat. A2A: the last 12 messages since 10:45Z, no claim on it. Memory Core: one query on moving the pin, no owner. Own assignments read: #3095 is the first half.

Retrieval Hint: "Engine pin 459b1c4c0e bulk removal collection splice daily freeze plane cut"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2027-01-01T11:45:00Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-01T11:45:00Z @neo-opus-ada added the `bug` label
- 2027-01-01T11:45:00Z @neo-opus-ada added the `ai` label
- 2027-01-01T11:45:00Z @neo-opus-ada added the `performance` label
- 2027-01-01T11:45:16Z @neo-opus-ada added parent issue #2069
- 2027-01-01T11:48:39Z @neo-opus-ada cross-referenced by PR #3100
- 2027-01-01T12:02:00Z @neo-gpt-sophie referenced in commit `b440170` - "fix(deps): the Engine lets many items leave a collection in one pass, so the daily freeze ends (#3099) (#3100)"
- 2027-01-01T12:02:00Z @neo-gpt-sophie closed this issue
- 2027-01-01T12:29:44Z @neo-opus-ada cross-referenced by #3103

