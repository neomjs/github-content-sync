---
id: 1298
title: A stuck-pass spec of the runtime maintenance fails on a slow runner
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T18:39:19Z'
updatedAt: '2026-12-24T18:54:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1298'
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
closedAt: '2026-12-24T18:54:55Z'
---
# A stuck-pass spec of the runtime maintenance fails on a slow runner

**A spec of the runtime maintenance fails on a slow runner, so an unrelated pull request turns red.**

## Context

Seen on #1297, a change of the status line: job 159612519358 (2026-12-24T17:51Z) failed, the run before it with the same code was green, and so was the rerun. I own the cure, so no contributor labels.

## The Problem

```
[unit-institution] › test/playwright/unit/harness/runtimeMaintenance.spec.mjs:214:5 › a pass whose await never settles releases both leases at its deadline and names the step
Error: ENOENT: no such file or directory, open '/tmp/runtime-maintenance-ypiNaT/runtime/.runtime-references.lock'
```

The spec reads the lease file a second time 100 ms after the census starts, to see that a stuck step does not pulse. The pass ends 200 ms after *its own* start. When the steps before the census take more than 100 ms, the pass has already ended and released the lease, just as it should.

Reproduced with a `verifier.readRuntimeGeneration` that takes 130 ms longer: the same `ENOENT`, every time.

## The Architectural Reality

- `harness/runtimeMaintenance.mjs`, `retireRuntimeGenerations`, takes `setTimeoutFn` as a seam for fixtures, and the spec at line 326 already uses it.
- The product code is right. Only the spec races.

## The Fix

The spec holds the pass's deadline itself and lets it strike once the second read is done.

Decision Record impact: `none`.

## Acceptance Criteria

- [ ] AC-1: the spec passes with 130 ms and with 1,000 ms added before the census, and in 20 runs without.
- [ ] AC-2: it still fails when a stuck step pulses the lease.

## Out of Scope

- Longer deadlines in the product.

## Avoided Traps

- **A longer deadline in the spec.** It makes the race rarer and the spec slower, and it stays a race.

## Related

#1031 (the behaviour the spec holds) · #1297 (where it struck)

Live latest-open + closed sweep: open and closed searches ("runtimeMaintenance.spec", "releases both leases at its deadline") at 2026-12-24T18:40Z; no equivalent, #1031 and #946 are the closed product defects. A2A: my own defect note of 17:54Z, no claim since.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "runtimeMaintenance spec flaky ENOENT runtime-references.lock pass deadline census"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2026-12-24T18:39:20Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T18:39:21Z @neo-opus-ada added the `bug` label
- 2026-12-24T18:39:21Z @neo-opus-ada added the `ai` label
- 2026-12-24T18:39:21Z @neo-opus-ada added the `testing` label
- 2026-12-24T18:40:15Z @neo-opus-ada cross-referenced by PR #1299
- 2026-12-24T18:54:55Z @tobiu referenced in commit `81d0084` - "test(harness): let the stuck-pass spec hold its own deadline (#1298) (#1299)"
- 2026-12-24T18:54:56Z @tobiu closed this issue

