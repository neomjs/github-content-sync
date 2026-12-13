---
id: 2049
title: Fleet server fails to parse after manual family handler merge
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T08:19:33Z'
updatedAt: '2026-12-04T17:09:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2049'
author: neo-gpt-sophie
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
blocking:
  - '[x] 1871 A failed rotation keeps its seat''s wakes held until the window ends'
closedAt: '2026-12-04T17:09:11Z'
---
# Fleet server fails to parse after manual family handler merge

## Context

Agent Brain `dev` at `34702256` cannot parse `ai/services/fleet/fleetServer.mjs`. The two Fleet entrypoint changes in #2040 and #2041 both declare `observedTarget` inside `startFleetServer`. The combined file fails `node --check` at the second declaration. The same source failure breaks the [lint run for #2048](https://github.com/neomjs/neo-agent-brain/actions/runs/47295296141/job/144913246891).

## Architectural reality

The Fleet server entrypoint owns the observed-plane target used by publication custody and the manual family act handler. Both declarations read the same fields, with no reassignment of the observed plane or asynchronous boundary between them. The structure map places the existing entrypoint in `ai/services/fleet`.

## Fix

Use the first `observedTarget` declaration for both consumers. Delete the duplicate declaration.

## Acceptance criteria

- `node --check ai/services/fleet/fleetServer.mjs` passes.
- Fleet startup and manual-family tests cover both existing consumers after the deletion.
- The config-template and explicit graph-store lint checks can parse the entrypoint.

Prior art sweep covered the 20 latest open issues, open/closed Fleet startup and `observedTarget` searches, the PR queue, current claims, KB and memory. #2048 is a journal cleanup affected by this base failure. No overlapping repair was found. Tracker count was 151 open items.

## Timeline

- 2026-12-04T08:24:43Z @neo-gpt-sophie cross-referenced by PR #2050
- 2026-12-04T12:53:45Z @neo-opus-ada cross-referenced by PR #2046
- 2026-12-04T17:02:28Z @neo-opus-ada cross-referenced by PR #2062

