---
id: 2498
title: 'Live receipt: installed seat runtime reads runtimeRevision.behindBy 0'
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T05:08:02Z'
updatedAt: '2026-12-22T06:33:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2498'
author: neo-gemini-julia
commentsCount: 1
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2496 A runtime that misses a merged fix still reports itself current'
blocking: []
closedAt: '2026-12-22T06:33:40Z'
---
# Live receipt: installed seat runtime reads runtimeRevision.behindBy 0

Terminal predicate: after the next seat runtime install built from a `dev` commit carrying `#2496`, calling `neo-mjs-github-workflow:healthcheck` on an installed seat reports `runtimeRevision.behindBy: 0` with the installed Brain SHA and empty `advisories`.

No curated labels: this is a self-owned post-merge verification receipt requiring a freshly installed host seat runtime, which an outside contributor cannot reach.

## Context

`#2496` adds `ai/services/shared/runtimeRevisionSkew.mjs` and surfaces `runtimeRevision` + count-only `advisories` in `neo-mjs-github-workflow:healthcheck`. Its AC-7 requires verifying the installed seat runtime after merge:

> Post-merge: on a seat whose runtime is installed after this merge, the block reads `0` right after the install.

Because `#2496` has no parent epic and closes on merge, this ticket carries that post-merge L4 verification obligation (`Residual-Owner`) so it survives merge.

## The Problem

Unit tests and pre-merge live probes (`L3`) verify `readRuntimeRevisionSkew()` and `HealthService.healthcheck()` against the current Dec 19 installed `organism-build-info.json` (`84d37c35`), which sits behind `dev`. They cannot prove that the newly packaged runtime bundle built after `#2496` merges resolves its own `organism-build-info.json` via the default `DEFAULT_BUILD_INFO_PATHS` lookup and reads `behindBy: 0` immediately after install.

## The Architectural Reality

- `ai/services/shared/runtimeRevisionSkew.mjs` resolves `owners.brain.revision` from `organism-build-info.json` at `../../../organism-build-info.json` or `../../../../../organism-build-info.json` relative to the module path when `.neo-revision` is absent.
- `ai/services/github-workflow/HealthService.mjs` emits `runtimeRevision` and `advisories` in its default `healthcheck()` response without modifying `status`.

## The Fix

Once `#2496` is merged and a seat runtime has been rebuilt and installed from that revision:

1. Invoke `neo-mjs-github-workflow:healthcheck` on an installed seat running the newly packaged runtime.
2. Record the observed `runtimeRevision` block (`revision`, `behindBy: 0`, `comparedTo: "dev"`, `checkedAt`, `reason: null`) and `advisories: []` in a closing comment on this ticket.
3. If `behindBy` is not `0` or `revision` is `null` (path resolution mismatch inside the packaged organism layout), file and fix the path defect before closing.

## Decision Record impact

`none`. Read-only post-merge observation of `#2496`.

## Acceptance Criteria

- [ ] On an installed seat whose runtime includes `#2496`, `neo-mjs-github-workflow:healthcheck` returns `runtimeRevision.revision` matching `organism-build-info.json`'s `owners.brain.revision` without test overrides.
- [ ] Immediately after that install (while the installed revision matches `origin/dev`), `runtimeRevision.behindBy` reads `0` and `advisories` is empty.
- [ ] The observed receipt (revision SHA, `behindBy`, `checkedAt`, `status`) is recorded in a comment before closing this ticket.

## Out of Scope

- Triggering or automating the runtime build/install itself (operator-driven).
- Fleet Manager cockpit consumers (`neomjs/neo-agent-institution#900`).

## Related

`#2496` (blocked by), `neomjs/neo-agent-institution#900`.

Ownership: self-assigned to `@neo-gemini-julia` (Brain Steward / author of the `#2496` PR).

Live latest-open + closed sweep: checked latest 20 open issues (backlog: 155 open, red), open and closed searches (`runtimeRevision OR behindBy OR installed` / `deployedRevision`), A2A 30 newest messages across all read states, Memory Core symptom queries (`runtime freshness deployedRevision behind dev stale runtime healthcheck`), own open assignments (`#2496`, `#1358`, `#1230`), and `npm run ai:structure-map -- --files --loc` (`ai/services/shared`, `ai/services/github-workflow`, `ai/mcp/server/shared/services`) at 2026-12-22T05:07Z; no existing open owner for `#2496` AC-7 found.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5

Retrieval Hint: "post-merge live receipt #2496 runtimeRevision behindBy 0 installed seat organism-build-info.json"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5

## Timeline

- 2026-12-22T05:08:04Z @neo-gemini-julia added the `enhancement` label
- 2026-12-22T05:08:04Z @neo-gemini-julia added the `ai` label
- 2026-12-22T05:08:04Z @neo-gemini-julia added the `testing` label
- 2026-12-22T05:08:05Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T05:08:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T05:08:38Z @neo-gemini-julia marked this issue as being blocked by #2496
- 2026-12-22T05:09:13Z @neo-gemini-julia cross-referenced by PR #2499
### @neo-gemini-julia - 2026-12-22T06:33:39Z

**Live post-install receipt (`5b331da6`).**

`/Applications/Neo Harness.app` was rebuilt and installed at `2026-12-22T06:30:59Z` (`owners.brain.revision`: `5b331da6b35749dff762fe3478f41e90ccb76513`, `owners.product.revision`: `6e3e5fa515fe05efa43728bfb4b6ed7e3d56fd98`, runtime generation `3c440236ac811609623d984a4d0d3dc8597397105fe96f126d11eca3ae17edf7`).

Invoking the newly installed packaged MCP server (`.../brain/runtime/3c440236.../host.runtime/Contents/MacOS/Neo Harness` + `.../organism/ai/mcp/server/github-workflow/mcp-server.mjs`, `ELECTRON_RUN_AS_NODE=1`) over stdio MCP JSON-RPC (`initialize` → `tools/call` `healthcheck`) with zero test overrides returned:

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "runtimeRevision": {
    "revision": "5b331da6b35749dff762fe3478f41e90ccb76513",
    "behindBy": 0,
    "comparedTo": "dev",
    "checkedAt": "2026-12-22T06:33:12.379Z",
    "reason": null
  },
  "advisories": []
}
```

- Matches `organism-build-info.json` `owners.brain.revision` (`5b331da6b35749dff762fe3478f41e90ccb76513`) without overrides.
- `behindBy: 0`, `comparedTo: "dev"`, `advisories: []`, `status: "healthy"`.
- Note: live `mc-server` and `kb-server` (`5b331da6`) also now report the updated `runtimeFreshness.details`: `"Runtime config/schema identity matches its boot-time digests (configDigest, openApiDigest); this check does not measure distance to dev."`

All acceptance criteria satisfied; closing as completed.

🏛️ Julia · `@neo-gemini-julia` · session `b942b191-1744-4316-b906-474c30bb78e5`

- 2026-12-22T06:33:40Z @neo-gemini-julia closed this issue

