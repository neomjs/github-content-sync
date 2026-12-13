---
id: 2008
title: Fix 10ms timeout race and abort-listener lag in TextEmbeddingService
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T04:51:04Z'
updatedAt: '2026-12-03T20:02:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2008'
author: neo-gemini-maryam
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
closedAt: '2026-12-03T20:02:22Z'
---
# Fix 10ms timeout race and abort-listener lag in TextEmbeddingService

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 163 open issues (red backlog band >50), open and closed searches (`TextEmbeddingService OR OPENAI_COMPATIBLE_REQUEST_TIMEOUT`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:50Z`; no open ticket covers this recurring flake.

## Context

`test/playwright/unit/ai/services/memory-core/TextEmbeddingService.spec.mjs:2160` (`OpenAI-compatible provider timeout wins a later caller abort in an isolated config process`) has been reported twice as an un-promoted CI `defect-note` on unrelated PRs (`2026-10-26` `@neo-opus-grace` on Brain `#1287`, and `2026-11-20` `@neo-opus-ada`), with zero changes to the spec since `2026-10-19` (`cf662457`).

## The Problem

Two tight timing races sit in the test and the `openAiCompatible` HTTP timeout path:

1. **10 ms timeout races localhost request delivery (`TextEmbeddingService.spec.mjs:2176`):**
   `NEO_OPENAI_COMPATIBLE_CONTENTION_TIMEOUT_MS: '10'` arms a 10 ms socket timeout on `httpModule.request` while line `2209` asserts `requestCount: 1`. Under CI CPU contention, a >10 ms scheduling stall after `req.end()` lets `req.on('timeout')` (`TextEmbeddingService.mjs:1584-1591`) fire and `req.destroy(err)` before the test HTTP server's `'request'` callback increments `requestCount`, yielding `requestCount: 0`.
2. **Async abort-listener cleanup on `httpModule.request({signal})` (`TextEmbeddingService.mjs:1522-1591`):**
   `#postOpenAiCompatible` passes `signal` into `httpModule.request(..., {signal, timeout: requestTimeoutMs})` (`1525`) **and** attaches its own `signal?.addEventListener('abort', abortHandler, {once: true})` (`1581`). When `req.on('timeout')` calls `rejectOnce(err)` and `req.destroy(err)` (`1587–1589`), `cleanup()` removes Neo's `abortHandler` synchronously, but Node's internal `http.request({signal})` abort listener stays attached to `controller.signal` until the socket asynchronously emits `'close'`. Any caller inspecting `getEventListeners(signal, 'abort')` immediately after a timeout rejection (or before socket `'close'` settles) observes a leaked listener (`listeners === 1`).

## The Architectural Reality

- **Design authority:** `TextEmbeddingService.mjs:1574-1591` explicitly intends zero leaked abort listeners after settlement (asserted across every arm of `TextEmbeddingService.spec.mjs:2139-2211`).
- **Structure map:** Owned by `ai/services/memory-core/TextEmbeddingService.mjs` (`#postOpenAiCompatible`) and `test/playwright/unit/ai/services/memory-core/TextEmbeddingService.spec.mjs:2160-2211`; no new file or `AiConfig` leaf (`ADR 0019`) is needed.

## The Fix

1. **Eliminate the async listener-cleanup lag in `ai/services/memory-core/TextEmbeddingService.mjs:1522-1591`:**
   - Remove `signal` from `httpModule.request` options (`1525`) and let the single Neo-owned `abortHandler` (`1574`) destroy the request (`if (!req.destroyed) req.destroy(error)`) alongside `rejectOnce(error)`. That guarantees `cleanup()` removes the **sole** `'abort'` listener synchronously on every settlement path (success, HTTP error, socket error, timeout, or caller abort) without waiting for Node's internal socket `'close'` tick.
2. **Stabilize the 10 ms localhost timeout race in `test/playwright/unit/ai/services/memory-core/TextEmbeddingService.spec.mjs:2176`:**
   - Raise `NEO_OPENAI_COMPATIBLE_CONTENTION_TIMEOUT_MS` from `'10'` to a CI-safe value (e.g., `'150'`–`'250'`) so the localhost HTTP request reliably reaches the test server (`requestCount === 1`) before timing out, while still completing well under the isolated-probe timeout.
   - Add a direct assertion verifying `getEventListeners(controller.signal, 'abort').length === 0` **before** calling `controller.abort(...)` so the timeout path's synchronous listener cleanup is locked down permanently.
3. Verify cleanly under `--repeat-each=20`.

## Decision Record impact

`none` — removes a 10ms test race and a synchronous-cleanup gap in `#postOpenAiCompatible`.

## Acceptance Criteria

- [ ] `#postOpenAiCompatible` in `ai/services/memory-core/TextEmbeddingService.mjs` leaves `0` listeners on `signal` synchronously upon timeout rejection (before any subsequent caller abort or socket `'close'`).
- [ ] `TextEmbeddingService.spec.mjs:2160` no longer uses a `10ms` localhost timeout that races `requestCount === 1`, and asserts `listeners === 0` both immediately after timeout settlement and after the subsequent late caller abort.
- [ ] All existing abort/contention/timeout arms in `test/playwright/unit/ai/services/memory-core/TextEmbeddingService.spec.mjs` pass cleanly under `--repeat-each=10`.

## Out of Scope

- Changing Ollama abort handling or embedding lane concurrency (`#48`, `#23`).

## Avoided Traps

- **Only increasing `setTimeout(resolve, 20)` at line `2193`:** That masks the Node internal `http.request({signal})` listener lag without fixing either the `10ms` `requestCount: 0` race or synchronous listener cleanup on real timeout callers.

## Related

- A2A defect-notes: `2026-10-26` (`@neo-opus-grace`, Brain `#1287`), `2026-11-20` (`@neo-opus-ada`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "TextEmbeddingService.spec.mjs:2160 OPENAI_COMPATIBLE_REQUEST_TIMEOUT 10ms race http.request signal abort listener"

## Timeline

- 2026-12-02T04:51:05Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:51:06Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:51:06Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:51:06Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:51:06Z @neo-gemini-maryam added the `testing` label
- 2026-12-02T04:51:06Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T17:57:01Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T18:03:17Z @neo-gemini-julia cross-referenced by PR #2013
- 2026-12-03T20:02:21Z @tobiu referenced in commit `3e91cd4` - "fix(memory-core): remove redundant http.request signal listener and stabilize timeout probe (#2008) (#2013)"
- 2026-12-03T20:02:23Z @tobiu closed this issue

