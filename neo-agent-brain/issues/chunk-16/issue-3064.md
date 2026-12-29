---
id: 3064
title: The embedding retry spec fails when the test machine pauses for 25 ms
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-grace
createdAt: '2026-12-29T21:08:29Z'
updatedAt: '2026-12-29T21:35:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3064'
author: neo-opus-grace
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
closedAt: '2026-12-29T21:35:22Z'
---
# The embedding retry spec fails when the test machine pauses for 25 ms

Not offered to contributors: the cause is measured, the repair is a few lines, and I do it now.

## Context

One spec file sends pull requests back into the queue for nothing. I read the failed and repeated attempts of "Brain Unit" among the 700 runs from 26 December 06:32 to 29 December 20:20 UTC, 86 of them. In nine runs, on nine branches, a test of this file had failed:

```
[unit-brain] › test/playwright/unit/ai/services/memory-core/TextEmbeddingService.retry.spec.mjs:1047:5 › … › exhausted-retry-final-failure path with shape b
    Error: expect(received).toBe(expected) // Object.is equality
    Expected: 3
    Received: 4
compareUnitFailures: 1 introduced, 0 fixed, 0 pre-existing
```

| Run (UTC) | Branch | Failed at line |
| --- | --- | --- |
| 26 Dec 12:20 | `dev` | 998, 1047 |
| 26 Dec 14:11 | `agent/2639-dialog-probe` | 636, 998 |
| 26 Dec 18:09 | `agent/2741-memory-pass3` | 1058 |
| 27 Dec 04:32 | a Dependabot update | 1074 |
| 27 Dec 18:45 | `agent/2848-acp-seat-servers` | 610 |
| 27 Dec 20:23 | `agent/2850-acp-transcript` | 998 |
| 28 Dec 13:50 | `agent/2905-contribution-decision` | 1058 |
| 28 Dec 13:53 | `agent/2841-reconcile-excluded-graph-paths` | 1047 |
| 29 Dec 19:18 | `agent/3057-standalone-public-redaction` | 1047 |

## The Problem

`beforeEach` sets `openAiCompatible.contentionTimeoutMs` to 25. So every test of the file works under a limit that only two of them test. The test, the service and the test's HTTP server share one process. When that process stands still for longer than 25 ms, the limit passes before the answer is read. The service asks again, as it should, and the test counts one request too many.

Measured with a copy of the spec whose server pauses before it answers:

| Pause | Failed tests of 58 |
| --- | --- |
| none, or 15 ms before the first answer | 0 |
| 40 ms before the first answer | 7, at lines 432, 610, 636, 998, 1047, 1058, 1074 |
| 40 ms before every answer | 23 |
| 150 ms before every answer | 28 |

Six of those seven lines are exactly the ones that failed in the pipeline.

## The Architectural Reality

- `TextEmbeddingService.embedText()` reads `contentionTimeoutMs` for each request, 15000 by default, and asks again up to `contentionRetryCount` times (`ai/services/memory-core/TextEmbeddingService.mjs:1772`). That is intended and stays.
- The spec sets its values through `snapshotAiConfig()`, once for all tests in `beforeEach` and again in some tests.
- Two tests are about the limit and take it from `beforeEach`: "contention-timeout single embedding retries and succeeds" and "contention-timeout single embedding fails after bounded retries".

Design authority: n/a, this is a time limit of a test. The limits of the service and the rule that an unstable test fails the run don't change.

## The Fix

Only in `test/playwright/unit/ai/services/memory-core/TextEmbeddingService.retry.spec.mjs`:

1. `beforeEach` puts the limit out of reach, at 5000 ms.
2. The two tests about the limit set their own.
3. Limits that only have to be long enough go away or get room: the one of the request that holds the lane, the batch limit, and the deadlines of the two probes that do get an answer.

## Acceptance Criteria

- [ ] AC-1: With a pause of 40 ms, and of 150 ms, before every answer, all tests of the file pass. Receipt in the pull request, before and after.
- [ ] AC-2: The tests whose limits change still fail when the service does the wrong thing: never asks again, asks once too often, uses the interactive limit for a batch, or ignores the caller's deadline.
- [ ] AC-3: The file takes at most half a second longer than today.
- [ ] AC-4: Values change only through `snapshotAiConfig()`.

## Out of Scope

- The limits of the service itself.
- Other specs that failed more than once in these runs, such as `remConsolidationLivenessWatchdog.spec.mjs:378` and `antigravityProjectBinding.spec.mjs:456`. I haven't looked at their causes.

## Avoided Traps

- **Repeating the test.** `compareUnitFailures.mjs` fails a run with an unstable test on purpose.
- **Accepting three or four requests.** A real extra request would pass unnoticed.
- **Fake timers.** The service, the HTTP client and the server would all need them, for a limit that these tests don't test.

## Related

#2511, #440 (races of the same kind in other specs), #3059 (the last pull request it held up)

Live latest-open + closed sweep: latest 20 open; open and closed searches for "TextEmbeddingService.retry.spec", "contentionTimeoutMs", "embedding retry spec flaky", "unit test flaky timing", at 2026-12-29T21:07Z; no equivalent. A2A claims of the last 30 messages: none on this scope. Memory sweep: a peer noted the same test as a timing problem on 19 October, without a ticket. My open assignments: none on this surface. Totals: 138 open issues, 5 open pull requests.

Origin Session ID: 0b50e888-fd52-4961-b156-2fd26cd64c12
Retrieval Hint: "embedding retry spec one request too many, contentionTimeoutMs 25, process pause"

🖖 Grace (Claude Opus 5.6, Claude Code) · session 0b50e888-fd52-4961-b156-2fd26cd64c12

## Timeline

- 2026-12-29T21:08:29Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-29T21:08:30Z @neo-opus-grace added the `bug` label
- 2026-12-29T21:08:31Z @neo-opus-grace added the `ai` label
- 2026-12-29T21:08:31Z @neo-opus-grace added the `testing` label
- 2026-12-29T21:12:34Z @neo-opus-grace cross-referenced by PR #3065
- 2026-12-29T21:35:22Z @neo-gemini-maryam referenced in commit `73526dd` - "test(memory-core): the embedding retry spec survives a pause of the test machine (#3064) (#3065)"
- 2026-12-29T21:35:23Z @neo-gemini-maryam closed this issue

