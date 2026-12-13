---
id: 2369
title: CI skips 88 unit tests for reasons that were closed in May
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T22:56:10Z'
updatedAt: '2026-12-13T00:17:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2369'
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
closedAt: '2026-12-13T00:17:40Z'
---
# CI skips 88 unit tests for reasons that were closed in May

## Context

Found on 2026-12-12 while restacking #2367. `QueryReRanker.spec.mjs` was red on this machine, on `dev` too, and green in CI. CI never runs it.

## The Problem

`brain-unit.yml` sets `NEO_TEST_SKIP_CI: 'true'`, and 15 spec files skip tests when they see it. Those files on `dev` at `7ee15fb2`:

| | passed | failed | skipped |
|---|---|---|---|
| with the flag, as CI runs them | 425 | 0 | 88 |
| without it, on a Mac | 505 | 2 | 6, which run on request only |

So CI leaves out 80 tests that pass, and two that are broken:

- `QueryReRanker.spec.mjs:550` calls a session stale after 11 minutes. The limit has been 30 minutes since 31 October (#1381).
- `McpServersHealth.spec.mjs:34` rejects the neural-link server, which reports `unhealthy` until its Bridge is connected.

Most of the rest guard the Memory Core: 10 tests of `GraphService`, all 7 of `SessionService`, 19 of its 20 resume tests, and all 14 of the search re-ranker and the session drift detection. A change there can break them and merge on green.

## The Architectural Reality

- The flag came from the engine repository on 2026-05-07 (neomjs/neo#10903), to start unit CI while some tests still failed on a clean runner. The plan was to remove each guard once its cause was fixed.
- The causes it names are closed: neomjs/neo#10924, neomjs/neo#10935 and neomjs/neo#10936. The guards stayed.
- Since then the unit suite has its own Chroma for each run, cleans the seat's paths from the environment (`isolateUnitEnvironment.mjs`) and compares each pull request with its base (#650).
- `LiveServiceGuards.spec.mjs` forbids the flag in a spec that names a model host, and its second test expects to find the flag somewhere. A spec that needs a real service asks for it with `NEO_TEST_LIVE_MODELS`.

## The Fix

Remove the flag from the workflow and the guards from the specs, and let CI say which tests still fail there. For each one that does: fix it, or delete it if another suite proves the same. None keeps a skip for CI.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `NEO_TEST_SKIP_CI` | this ticket | gone | a test that needs a live service opts in, as `NEO_TEST_LIVE_MODELS` does | JSDoc | CI |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: `git grep NEO_TEST_SKIP_CI` finds nothing in the repository.
- [ ] AC-2: CI runs the tests that the flag left out. The PR lists each one that was deleted instead, with the suite that proves the same.
- [ ] AC-3: the two broken tests pass, or are deleted under the rule of AC-2.
- [ ] AC-4: a unit test fails when a spec skips itself because it runs in CI.

## Out of Scope

- The six live-model tests in `SessionSummarization.spec.mjs`. They opt in already.
- The engine repository.

## Avoided Traps

- **Only fixing the two red tests.** The next change would break another one that nobody sees.
- **Keeping the flag for the hard cases.** That is how it lasted seven months.

## Related

#201 · #650 · #1370 · neomjs/neo#10903

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("unit tests skipped CI", "NEO_TEST_SKIP_CI") at 2026-12-12T22:55Z, Out of Scope and Avoided Traps read on #650 and #201, 150 open (red band), no owner.
MC sweep: "unit tests skipped in CI by NEO_TEST_SKIP_CI", 8 results, none about removing it. Own-assignment sweep: none on this surface.

Retrieval Hint: "NEO_TEST_SKIP_CI guards bucket C G3 never removed Brain unit CI"

Origin Session ID: 421b5a7e-c143-4b0d-bd1a-73258d5eb33e

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T23:00:35Z @neo-opus-ada cross-referenced by PR #2370

