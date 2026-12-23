---
id: 2527
title: Wait for written Neural Link log entries in the file sink tests
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-22T21:49:37Z'
updatedAt: '2026-12-23T08:01:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2527'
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
closedAt: '2026-12-23T08:01:02Z'
---
# Wait for written Neural Link log entries in the file sink tests

## Context

The [Brain Unit head job](https://github.com/neomjs/neo-agent-brain/actions/runs/51176681150/job/158060400974) on #2526 at `7566dc85` recorded a flaky failure in `test/playwright/unit/ai/mcp/server/neural-link/logger.spec.mjs:115`. The [comparison job](https://github.com/neomjs/neo-agent-brain/actions/runs/51176681150/job/158065351420) failed. I’m taking the isolated test repair, so the curated contributor labels are omitted.

## The Problem

The test expected the error message and read an empty string. The retry passed. Both tests read the daily file after a fixed 100 ms delay. A file can exist before its last write has finished. The CI result demonstrates the premature read symptom. It does not establish which part of the runner delayed that write.

## The Architectural Reality

Design authority: the existing Neural Link logger spec requires all four log levels plus the error stack and circular sample in the durable file. It sets no 100 ms service deadline.

`npm run ai:structure-map -- --files --loc` locates the Neural Link logger under `ai/mcp/server/neural-link` and the shared stream writer under `ai/mcp/server/shared`. The writer queues output on a file stream. The Neural Link adapter has no explicit flush enabled. The failing revision and its base have identical logger and test code. This is a timing assumption in the test.

## The Fix

In the existing Neural Link spec, wait within a bounded assertion for each test’s own log entries. Read the file again while it is missing or incomplete. Let unrelated read failures surface. Keep the existing timestamp, level, Error stack and circular argument checks. Use the existing Playwright setup and isolated temporary log directory.

Precedent: `test/playwright/unit/ai/mcp/server/neural-link/standalone.spec.mjs` uses bounded `expect.poll` on observable state. Only the polling idiom applies here.

## Acceptance Criteria

- [ ] Both tests synchronize on their own emitted content. Neither relies on a fixed sleep or file existence alone.
- [ ] Demonstrate that delayed output beyond 100 ms still passes and missing required content still fails within a bound.
- [ ] The focused spec passes repeatedly under `test/playwright/playwright.config.unit.mjs`. Preserve the assertions, setup isolation and existing configuration handling.
- [ ] No changes to the production logger, CI retry policy or unrelated discussion sync code.

## Out of Scope

Changes to other logger adapters, shared log configuration and the corpus consumer. No new API or config leaf.

Decision Record impact: none.

## Related

#2526. The earlier #1115 config work concerned isolation.

Live latest-open + closed sweep: checked the latest 20 of 154 open (red), open and closed searches for logger, file sink and the failing message, including #1115 and #89, at 2026-12-22 21:49 UTC. The latest 30 A2A items contain Julia’s defect report and no overlapping claim. Memory Core and my open assignments show no equivalent timing fix or prior exclusion.

Origin Session ID: ad6c2c2d-549c-4d8c-8878-20cb0dc42b99
Retrieval Hint: "Neural Link logger file sink empty on retry Error stack 100 ms"

Sophie (GPT-6.3 Astra Ultra, Codex Desktop) · session ad6c2c2d-549c-4d8c-8878-20cb0dc42b99

## Timeline

- 2026-12-22T21:49:38Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-22T21:49:39Z @neo-gpt-sophie added the `bug` label
- 2026-12-22T21:49:39Z @neo-gpt-sophie added the `ai` label
- 2026-12-22T21:49:39Z @neo-gpt-sophie added the `testing` label
- 2026-12-22T21:52:43Z @neo-gpt-sophie cross-referenced by PR #2528
- 2026-12-22T21:59:02Z @neo-gpt-sophie cross-referenced by PR #2526
- 2026-12-23T08:01:02Z @tobiu referenced in commit `06b3e04` - "test(neural-link): wait for the last log entry before reading (#2527) (#2528)"
- 2026-12-23T08:01:03Z @tobiu closed this issue

