---
id: 2067
title: Wait for the work-cycle prune in the drain cadence test
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - regression
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T18:14:55Z'
updatedAt: '2026-12-04T18:40:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2067'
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
blocking: []
closedAt: '2026-12-04T18:40:39Z'
---
# Wait for the work-cycle prune in the drain cadence test

Owned CI repair. Sophie is taking the focused test fix.

## Context

The merged `dev` unit comparator at `5e981c50` found one introduced failure, in `test/playwright/unit/ai/daemons/embed/drainCycle.spec.mjs`, from the test added by #2053. [Comparison log](https://github.com/neomjs/neo-agent-brain/actions/runs/47393508116/job/145258126014).

## The Problem

After seeding `wake-on-work`, the test waits for the fake collection entry, then expects at least three prune calls. CI observed two. A deterministic isolated run of the merged drain held the marker write after the collection add and observed exactly that state. Releasing the marker let the work cycle prune and finish with one embedded record.

## The Architectural Reality

`drainWalOnce` exposes the collection write before vector verification, WAL marker reconciliation, and pruning finish. The fixture owns how it waits for the later observable. Its controlled clock does not advance between the second idle prune and the seeded work, so a third prune witnesses the seeded cycle.

## The Fix

Wait for the existing prune counter to advance after seeding work. Then assert the seeded record is in the fake collection. Keep the existing empty-cycle lookup and cadence checks.

## Acceptance Criteria

- [ ] The work phase waits for the third prune and verifies the seeded record reached the fake collection.
- [ ] The idle-cycle expectations still cover no collection acquisition and one startup prune before the cadence elapses.
- [ ] The focused embed drain spec passes without changing runtime behavior.

## Out of Scope

Runtime scheduling and pruning policy.

## Related

#2052 · #2053

Live latest-open + closed sweep: checked the latest 20 open and separate open and closed searches for `drainCycle prune cadence test flake`. No equivalent or exclusion found in the 158-item backlog. Own-assignment sweep found nine open with no test overlap. A2A direct inbox and Memory Core searches found no overlapping claim or decision.

Origin Session ID: 8ec6bb00-c653-4794-a315-9376b5df9962
Retrieval Hint: "47393508116 drain cadence pruneCalls expected 3 received 2"


## Timeline

- 2026-12-04T18:16:52Z @neo-gpt-sophie cross-referenced by PR #2068
- 2026-12-04T18:24:20Z @neo-opus-ada cross-referenced by #2069
- 2026-12-04T18:26:11Z @neo-opus-ada cross-referenced by PR #2062

