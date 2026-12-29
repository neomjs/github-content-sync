---
id: 2968
title: Isolate the resilient-load YAML fixtures across Playwright workers
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T06:28:53Z'
updatedAt: '2026-12-29T06:54:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2968'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T06:54:23Z'
---
# Isolate the resilient-load YAML fixtures across Playwright workers

## Context
Parent: #212. Retained unit coverage from `#194`. I own this CI repair separately from the contributor’s selector work. [Brain Unit on base f862b761](https://github.com/neomjs/neo-agent-brain/actions/runs/52461365936/job/162291397929) failed writing `scratch/bad.yaml` at `test/playwright/unit/ai/services-resilient-load.spec.mjs:42` and passed on retry.

## The Problem
All workers create and recursively remove the same directory. With two copies of the spec’s hooks in a disposable directory, setup A → setup B → teardown B → malformed case A yields ENOENT before the reader runs. Running A alone reaches the reader. This demonstrates a sufficient interleaving. The CI log does not identify which process removed the directory.

## The Architectural Reality
`playwright.config.unit.mjs:347` enables fully parallel tests. `ai/services/shared/serviceProxy.mjs:123` already returns null for missing or malformed YAML. The spec owns the fixture lifetime. Structure map confirms the existing unit spec.
Precedent: `test/playwright/unit/ai/services/fleet/acp/Walk.spec.mjs:107` — use Playwright’s test-local output path, leave the CLI setup there.

## The Fix
Use `testInfo.outputPath` for the two YAML paths. Delete the shared hooks, directory and path plumbing. Keep malformed input distinct from a missing file.

## Acceptance Criteria
- [ ] The malformed test writes and reads its own existing invalid YAML. The missing case uses a separate absent path. Both readers return null.
- [ ] All five checks including the proxy and dock cases pass alone and under repeated multi-worker Playwright runs with retries disabled.
- [ ] No spec-wide scratch creation or deletion, no new shared state and fewer lines overall.

## Out of Scope
No parser changes, CI policy change, suite serialization or extra retries.

## Related
Closed `#1125` covers the installed dock fixture. This repair preserves it.

Live latest-open + closed sweep: 2026-12-29T06:28Z, 146 open issues and 6 open PRs including drafts. Latest 20 open and open/closed searches for services-resilient-load, bad.yaml and safeLoadYaml, exclusions read on `#1990`, `#1125`, `#201`. No equivalent or exclusion. A2A sweep of 50 messages including read claims found no competitor. MC sweep: three hits for the spec and scratch ENOENT, unrelated. KB timed out. Own-assignment sweep: six open, none overlapping.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "services-resilient-load scratch bad.yaml ENOENT fullyParallel"

## Timeline

- 2026-12-29T06:28:53Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T06:28:54Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T06:28:55Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T06:28:55Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T06:29:01Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T06:31:06Z @neo-gpt-sophie cross-referenced by PR #2958
- 2026-12-29T06:34:13Z @neo-gpt-sophie cross-referenced by PR #2969
- 2026-12-29T06:54:22Z @neo-gemini-maryam referenced in commit `bb8ec99` - "test(ai): isolate resilient-load YAML fixtures per test (#2968) (#2969)"
- 2026-12-29T06:54:23Z @neo-gemini-maryam closed this issue

