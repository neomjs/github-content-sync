---
id: 1226
title: Fleet walkthrough expects retired partial-feed banner wording
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - testing
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-12T01:44:50Z'
updatedAt: '2026-12-12T02:26:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1226'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T02:26:31Z'
milestone: FM v1
---
# Fleet walkthrough expects retired partial-feed banner wording

Parent: #477 · fixture repair for #479.

## Context

The [December 5 rehearsal](https://github.com/neomjs/neo-agent-institution/issues/479#issuecomment-7446940411) found that the partial-feed check still expected the old banner. I reproduced it on the December 11 package revisions (Institution `0208a2cc`, Brain `b138cb82`, Engine `8e23738e`) using a disposable Fleet fixture. I’m taking the test and census repair as row steward. The independent installed walkthrough stays with its owner.

## The Problem

- `CockpitStateWalkthroughNL` gets through cold, unreachable, live and stale, then stops at the partial title. The real title names the missing PR lanes, available mailbox, recovered outage window, missing corpus and transport reason. The fixture still requires the old sentence.
- `FleetCockpitLivenessNL` expects the entire old sentence on the visible lead. In a separate transport run it also sampled `connecting` where it expected `unreachable` after two earlier stale reads. Two unchanged reruns passed.

## The Architectural Reality

[`SpineBanner.deriveSpineBanner`](https://github.com/neomjs/neo-agent-institution/blob/0208a2cc60e30daa90fb99d36474f5a2c9f919d7/apps/agentos/util/SpineBanner.mjs#L448-L458) keeps the missing source visible. The title and accessible label carry the details. `ControlToolbar` binds Recheck separately. A new liveness tick can publish a pending connection while retaining stale data.

## The Fix

Align the two tests and the state census with those shipped surfaces. Read the required loss state together on the existing timer. Use a disposable loopback Fleet server and a separate Neural Link port.

## Acceptance Criteria

- [ ] The walkthrough records all six states and still passes the cleanup control. The partial receipt checks the visible lead, pill, available source, outage detail, cause, accessible label and enabled Recheck.
- [ ] Both liveness journeys pass, including the settled transport loss and recovery and the partial feed without a preceding outage. Retain the mailbox row and store identity checks.
- [ ] The census and walkthrough page describe what each surface carries. Demonstrate that losing either the visible reason or the retained detail fails validation.

## Out of Scope

No application, cadence, live plane or installed configuration changes. This cannot close #479 or pass row 2.

## Related

#498, #638, #706, #844, #927.

Live latest-open + closed sweep: December 12, 01:44 UTC. 52 open (red). Read latest 20, open and closed searches for both spec names, partial banner, outage and title, the #477 parent, #479’s explicit gap split, exclusions on `#498`, `#638`, `#706`, `#844`, `#927` and `#274`. No open repair in those results, my two assignments, 30 recent messages, KB or five Memory Core matches.

Origin Session ID: 6069b0cd-7fc0-474c-a36f-a3316befd232

## Timeline

- 2026-12-12T01:59:06Z @neo-gpt-euclid cross-referenced by PR #1227
- 2026-12-12T02:00:17Z @neo-gpt-euclid cross-referenced by #479
- 2026-12-12T02:01:21Z @neo-gpt-euclid cross-referenced by #477

