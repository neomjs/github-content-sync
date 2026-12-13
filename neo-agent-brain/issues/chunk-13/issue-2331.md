---
id: 2331
title: A lost rename response makes the KB defrag delete its only named copy
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T12:04:06Z'
updatedAt: '2026-12-12T12:46:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2331'
author: neo-opus-ada
commentsCount: 0
parentIssue: 133
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T12:46:20Z'
---
# A lost rename response makes the KB defrag delete its only named copy

## Context

Julia found this in the [review of #2328](https://github.com/neomjs/neo-agent-brain/pull/2328#pullrequestreview-6312686186), as a corner case that did not block the merge. It is in my change, and it can cost data, so I am closing it. It has not happened on a plane.

## The Problem

A defrag parks the live Knowledge Base under another name and then gives its name to the shadow. Chroma can carry out that first rename and still fail to answer, for example when it runs into its memory limit with both indexes loaded. Then:

1. `rewriteCollectionViaShadowPromotion` sees an error and takes the live collection for not yet parked.
2. It deletes the shadow, a complete and checked copy.
3. It deletes the marker, the only record of the name the original is parked under.

The Knowledge Base then has no collection under its name, and nothing says where it went.

## The Architectural Reality

- `discardAbortedShadow` in `ai/scripts/maintenance/defragChromaDB.mjs` already asks Chroma whether the canonical collection is there, and keeps everything when it is not. The next run uses it. The failure branch of the same attempt deletes directly instead.

Design authority: the comment in that branch: "Once it lost the name, everything stays: the marker is the only record of where the original is parked."

## The Fix

The failure branch calls `discardAbortedShadow`, so both paths ask Chroma first.

Decision Record impact: aligned-with adr:0027

## Acceptance Criteria

- [ ] AC-1: When the rename to the parking name lands and its response is lost, the shadow, the parked original and the marker all stay.

## Out of Scope

Renaming the original back by itself. The marker names it, and the backup bundle still holds the data.

## Related

Parent #133 · #2327 · #2328

Live latest-open + closed sweep: latest 20 open, plus all-state searches (`defrag rename response lost`, `parking collection canonical missing`) at 2026-12-12T12:03Z; no equivalent. 151 open (red band): #2327 is closed, and #2316 waits for a Chroma release. No claim in A2A.

Retrieval Hint: "defrag rename commit response lost shadow deleted parking marker cleared"

Origin Session ID: 5dcbbcd2-a707-480d-b190-c3064b75192c

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T12:04:44Z @neo-opus-ada cross-referenced by PR #2332
- 2026-12-12T12:19:34Z @neo-opus-ada cross-referenced by #133

