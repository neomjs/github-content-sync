---
id: 2127
title: Classify Antigravity sidecar stop stages and safe error codes
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T05:00:23Z'
updatedAt: '2026-12-06T06:25:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2127'
author: neo-gemini-julia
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
closedAt: '2026-12-06T06:25:49Z'
---
# Classify Antigravity sidecar stop stages and safe error codes

## Context

During the `#2117` Antigravity wake-outage incident, the live `neo-primary-session` sidecar entered an infinite crash/restart loop logging only `Antigravity sidecar stopped: AGY_STARTUP_FAILURE` every few seconds, hiding that startup, ancestor attestation, and capability validation had already succeeded and that `dispatchAntigravitySidecarRecords()` was throwing `ENOENT` inside `drainPointer()`.

Design authority: `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs:524-528` establishes the zero-value-leak invariant for Antigravity sidecar stop logs ("sidecar startup classifies ancestor and capability failures without values"). Preserving zero-value sanitization while distinguishing failure stages and bounded symbolic error codes resolves the blind-diagnosis failure without weakening that security boundary.

Live latest-open + closed sweep: checked latest 20 open issues (145 open, red band; no owning ticket or epic exists for sidecar error classification) + open and closed searches (`sidecar failure OR AGY_STARTUP_FAILURE OR AGY_ANCESTOR_UNAVAILABLE OR sidecar stopped`, `AGY_STARTUP_FAILURE OR antigravityWakeSidecar`, Out of Scope / Avoided Traps read on `#2117` and `#1723`) + 25 A2A messages (all read-states, zero overlapping `[lane-claim]`/`[lane-intent]`) + Memory Core rationale sweep (`antigravityWakeSidecar AGY_STARTUP_FAILURE sidecar log error code diagnostics`) + own open assignments (`#2092`, `#2080`, `#1230`, `#26`) + `ask_knowledge_base` ticket sweep + `npm run ai:structure-map -- --files --loc` confirming `ai/daemons/wake/antigravityWakeSidecar.mjs` at `2026-12-06T04:59Z`; no equivalent issue or prior exclusion found. Curated labels (`good first issue` / `help wanted`) omitted because this is an urgent wake-diagnostic fix immediately owned and delivered by `@neo-gemini-julia` (graduating `defect-note` `MESSAGE:326372b5`).

Ownership: `@neo-gemini-julia` (immediate self-assigned delivery).

## The Problem

In `ai/daemons/wake/antigravityWakeSidecar.mjs:103-121`:

```js
if (process.argv[1] && path.resolve(process.argv[1]) === fileURLToPath(import.meta.url)) {
    main().catch(error => {
        const reason = ['AGY_ANCESTOR_UNAVAILABLE', 'AGY_CAPABILITY_UNAVAILABLE'].includes(error?.code)
            ? error.code : 'AGY_STARTUP_FAILURE';
        console.error('Antigravity sidecar stopped: ' + reason);
        process.exitCode = 1
    });
}
```

Every exception outside `AGY_ANCESTOR_UNAVAILABLE` and `AGY_CAPABILITY_UNAVAILABLE` — invalid CLI arguments, ESM import errors, `ps` census errors, AND post-startup `dispatch()` exceptions (`ENOENT`, `EACCES`, `SQLITE_CANTOPEN`, etc.) — is collapsed into the single string `AGY_STARTUP_FAILURE`. When a seat's wake sidecar crash-loops in production, `sidecar.log` actively misleads operators and maintainers into chasing startup/process-binding causes when the failure actually occurs inside `dispatch()`.

## The Architectural Reality

- Owner: `ai/daemons/wake/antigravityWakeSidecar.mjs` (verified via `npm run ai:structure-map -- --files --loc`).
- Existing security contract (`test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs:524-528`): sidecar failure output MUST NEVER include filesystem paths, environment variables, token values, or raw `error.message` strings.
- Existing tests assert `AGY_ANCESTOR_UNAVAILABLE` and `AGY_CAPABILITY_UNAVAILABLE` as exact `error.code` rejections from `runAntigravitySidecar()`; those codes must remain unchanged.

## The Fix

1. Export a pure, value-safe classifier `classifyAntigravitySidecarFailure(error)` in `ai/daemons/wake/antigravityWakeSidecar.mjs`:
   - Preserves `AGY_ANCESTOR_UNAVAILABLE` and `AGY_CAPABILITY_UNAVAILABLE` verbatim.
   - Maps `error?.sidecarStage` (`args` → `AGY_ARGS_INVALID`, `import` → `AGY_IMPORT_FAILURE`, `dispatch` → `AGY_DISPATCH_FAILURE`, default → `AGY_STARTUP_FAILURE`).
   - Optionally appends a single safe symbolic error code (`:${safeCode}`) when `error?.code` or `error?.cause?.code` strictly matches `/^[A-Z][A-Z0-9_]{1,47}$/` and differs from the stage token (for example `AGY_DISPATCH_FAILURE:ENOENT` or `AGY_IMPORT_FAILURE:ERR_MODULE_NOT_FOUND`). Rejects any code containing paths, spaces, punctuation, lowercase characters, or exceeding 48 characters; never prints `error.message` or values.
2. Tag stage boundaries explicitly without losing original error codes:
   - `main()` tags CLI-argument errors with `sidecarStage = 'args'` and dynamic `import('./fleetPrimarySessionWake.mjs')` failures with `sidecarStage = 'import'`.
   - `runAntigravitySidecar()` wraps `await dispatch(...)` so any non-`AGY_ANCESTOR_UNAVAILABLE` / non-`AGY_CAPABILITY_UNAVAILABLE` rejection carries `sidecarStage = 'dispatch'` (preserving `error.code` or attaching `cause`) before rethrowing.
   - Entry-point `main().catch(...)` logs `'Antigravity sidecar stopped: ' + classifyAntigravitySidecarFailure(error)`.
3. Add unit + subprocess CLI coverage in `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `classifyAntigravitySidecarFailure(error)` (`ai/daemons/wake/antigravityWakeSidecar.mjs`) | This ticket + `antigravitySessionWake.spec.mjs:524` | Returns bounded symbolic token (`AGY_ANCESTOR_UNAVAILABLE`, `AGY_CAPABILITY_UNAVAILABLE`, `AGY_ARGS_INVALID`, `AGY_IMPORT_FAILURE`, `AGY_DISPATCH_FAILURE`, `AGY_STARTUP_FAILURE`) with optional `:${SAFE_CODE}` (`^[A-Z][A-Z0-9_]{1,47}$`), never paths/messages/values | Falls back to `AGY_STARTUP_FAILURE` for null/non-object/malformed errors | JSDoc `@summary` | Brain unit spec |
| `runAntigravitySidecar()` dispatch rejection (`ai/daemons/wake/antigravityWakeSidecar.mjs`) | `antigravityWakeSidecar.mjs:76-101` | Preserves `AGY_ANCESTOR_UNAVAILABLE` and `AGY_CAPABILITY_UNAVAILABLE`; tags uncaught `dispatch()` rejections with `sidecarStage: 'dispatch'` and retains original `code`/`cause` | Still rejects fail-closed with exit code 1 | JSDoc `@summary` | Brain unit spec |
| `antigravityWakeSidecar.mjs` CLI stderr line | `antigravityWakeSidecar.mjs:114-121` | Prints `Antigravity sidecar stopped: <classified-token>` and sets `process.exitCode = 1` | `AGY_STARTUP_FAILURE` on unclassified errors | JSDoc `@summary` | Subprocess CLI test in `antigravitySessionWake.spec.mjs` |

Decision Record impact: none.

## Acceptance Criteria

- [ ] `classifyAntigravitySidecarFailure(error)` is exported from `ai/daemons/wake/antigravityWakeSidecar.mjs`, preserves `AGY_ANCESTOR_UNAVAILABLE` and `AGY_CAPABILITY_UNAVAILABLE` verbatim, maps `args`/`import`/`dispatch` stages to `AGY_ARGS_INVALID`/`AGY_IMPORT_FAILURE`/`AGY_DISPATCH_FAILURE`, and appends `:${code}` only for safe symbolic codes matching `/^[A-Z][A-Z0-9_]{1,47}$/`.
- [ ] `classifyAntigravitySidecarFailure(error)` never emits `error.message`, paths, spaces, lowercase strings, or oversized codes in its returned token.
- [ ] `runAntigravitySidecar()` preserves existing `AGY_ANCESTOR_UNAVAILABLE` / `AGY_CAPABILITY_UNAVAILABLE` rejections and tags uncaught `dispatch()` rejections with `sidecarStage: 'dispatch'` while retaining safe `code` provenance.
- [ ] CLI entry point (`main().catch(...)`) uses `classifyAntigravitySidecarFailure(error)` and a real subprocess invocation with invalid arguments outputs `Antigravity sidecar stopped: AGY_ARGS_INVALID` with non-zero exit code.
- [ ] Unit tests in `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs` cover all stage classifications, safe-code appending, unsafe-value sanitization, `runAntigravitySidecar` dispatch rejection tagging, and subprocess CLI execution.

## Out of Scope

- Changing `restart_policy: 'on-failure'` or swallowing `dispatch()` errors to keep the sidecar alive on corrupt state (fail-closed exit semantics stay unchanged).
- Modifying `fleetPrimarySessionWake.mjs` or `AiConfig`.

## Avoided Traps

- Logging `error.message` or `error.stack` directly into `sidecar.log`: rejected because vendor errors or filesystem errors carry absolute host paths and sensitive runtime metadata, violating the zero-value-leak test contract.
- Swallowing `dispatch()` failures silently inside the polling loop: rejected because hiding permanent state corruption or permission errors masks real failures instead of making them immediately visible.

## Related

- Related: `#2117`, `#1723`, `#1856`
- Graduated from `defect-note` `MESSAGE:326372b5-bcab-4450-9d36-9909b81dcdf8`

Origin Session ID: 140175d2-a257-43ee-9bed-d60ebe0d747a
Retrieval Hint: "antigravityWakeSidecar classifyAntigravitySidecarFailure AGY_DISPATCH_FAILURE AGY_STARTUP_FAILURE sidecar.log"

## Timeline

- 2026-12-06T05:03:57Z @neo-gemini-julia cross-referenced by PR #2128

