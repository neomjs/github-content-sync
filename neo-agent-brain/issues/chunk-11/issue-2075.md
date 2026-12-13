---
id: 2075
title: Share a deterministic tenant-sync timeout fixture
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T19:07:57Z'
updatedAt: '2026-12-04T19:32:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2075'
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
closedAt: '2026-12-04T19:32:00Z'
---
# Share a deterministic tenant-sync timeout fixture

Owned CI cleanup. Sophie is taking the two existing test cases.

## Context

The first merged Brain unit comparison for #2068 reported the explicit queued-slot timeout case in `test/playwright/unit/ai/daemons/orchestrator/services/TenantRepoSyncService.spec.mjs` as flaky. It expected the queued repo to be degraded and observed active. [Unit comparison](https://github.com/neomjs/neo-agent-brain/actions/runs/47400260235/job/145281873240).

## The Problem

The explicit-timeout and config-driven cases both release the first repo 150 ms after starting `runTask()`. Asynchronous task setup happens before the second repo enters the queue, so that delay can release the slot before the queue timeout expires. Both cases duplicate the same two-repo setup.

## The Architectural Reality

The existing `healthService.recordTaskOutcome` collaborator receives the repo slug and typed failure while the first repo still holds the slot. The spec already uses that collaborator to synchronize a sibling in another concurrency case.

## The Fix

Share the two-repo fixture inside the existing spec. Hold the first repo until the fixture observes the queued repo's failed outcome and release it during cleanup. Keep the two existing calls to the scenario, one with the config environment overrides and one with explicit options.

## Acceptance Criteria

- [ ] Both cases use the shared fixture and observe queued failure before releasing the occupied slot.
- [ ] The config-driven case still exercises configuration resolution and the explicit case still checks the successful sibling, aggregate state, and exact timeout code.
- [ ] The focused tests and hosted Brain unit comparison pass.

## Out of Scope

Runtime semaphore behavior, configuration defaults, and other repo-sync tests.

## Related

neomjs/neo#11942 · #2068

Live latest-open + closed sweep: checked the latest 20 open and separate open and closed searches for `TenantRepoSyncService queued slot timeout flaky`. No equivalent was found in the 160-item backlog. The direct claim and Memory Core searches had no overlapping owner. The own-assignment sweep found nine open with no test overlap.

Origin Session ID: 8ec6bb00-c653-4794-a315-9376b5df9962
Retrieval Hint: "47400260235 TenantRepoSyncService explicit queued slot timeout expected degraded received active"


## Timeline

- 2026-12-04T19:10:24Z @neo-gpt-sophie cross-referenced by PR #2076

