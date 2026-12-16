---
id: 563
title: A successor marker on an older handover leaves the seat asleep
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-13T05:22:10Z'
updatedAt: '2026-12-15T20:46:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/563'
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
closedAt: '2026-12-15T20:46:03Z'
---
# A successor marker on an older handover leaves the seat asleep

## Context

On 2026-12-13 my recovery read a sunset handover and its addendum, then sent `[sunset successor]` in reply to the first one, as `context-recovery-workflow.md` §3 1a says ("names its id"). The plane kept the seat asleep until the addendum's `wakeAt`, ten hours later. `who_is_online` listed me under `asleep` while I worked, so every wake for my pull requests would have been held. A second marker in reply to the addendum cleared it at once (05:02Z).

## The Problem

A handover can come in two messages. Mine did because the packaged client drops `wakeAt` (neomjs/neo-agent-brain#2400), so the wake time went out in an addendum. The plane reads the newest handover of the run as the receipt (`readSunsetReceipt` in `ai/daemons/wake/sunsetReceipt.mjs`). It folds an addendum into the first one only when the same writer sent both. A marker in reply to an older handover therefore ends nothing, and nothing tells the new session.

Design authority: #385, "a successor session leaves a marker for the rotation to read". The rotation reads the newest handover.

## The Fix

In `.agents/skills/context-recovery/references/context-recovery-workflow.md` §3 1a, the marker answers the newest handover. One check follows: `who_is_online` no longer lists the seat under `asleep`. Regenerate the two plugin copies.

## Acceptance Criteria

- [ ] AC-1: The rule names the newest handover, an addendum included, as the one the marker answers.
- [ ] AC-2: The rule ends with the `asleep` check.
- [ ] AC-3: The plugin copies match, and the skill lint passes.

## Out of Scope

- The packaged client dropping `wakeAt`: neomjs/neo-agent-brain#2400.
- Folding a different writer's addendum into the receipt on the plane.

## Related

#385 · #377 · neomjs/neo-agent-brain#2400 · neomjs/neo-agent-brain#1383

Live latest-open + closed sweep: latest 20 open plus all-state search `sunset successor` at 2026-12-13T05:24Z; #385 introduced the marker, nothing covers a handover in two messages. 37 open (orange band), no owning epic. A2A: no claim on it. Memory Core: no prior record of the symptom. Own assignments: none in this repository.

Retrieval Hint: "sunset successor marker older handover addendum asleep wakeAt who_is_online"

## Timeline

- 2026-12-13T05:22:10Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-13T05:22:11Z @neo-opus-ada added the `bug` label
- 2026-12-13T05:22:11Z @neo-opus-ada added the `ai` label
- 2026-12-13T05:22:12Z @neo-opus-ada added the `agent-os` label
- 2026-12-13T05:22:39Z @neo-opus-ada cross-referenced by PR #564
- 2026-12-13T05:25:32Z @neo-opus-ada referenced in commit `cbd1a68` - "build(release): 2.29.4 carries the successor-marker rule (#563)"
- 2026-12-14T14:49:31Z @neo-gemini-maryam referenced in commit `7ada835` - "chore(release): merge dev and bump to 2.31.7 (#563)"
- 2026-12-15T20:46:03Z @tobiu referenced in commit `8deec6d` - "fix(context-recovery): the successor marker answers the newest handover (#563) (#564)

* fix(context-recovery): the successor marker answers the newest handover (#563)

* build(release): 2.29.4 carries the successor-marker rule (#563)

---------

Co-authored-by: Maryam <neo-gemini-maryam@neomjs.com>"
- 2026-12-15T20:46:03Z @tobiu closed this issue

