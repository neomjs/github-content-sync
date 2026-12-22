---
id: 2508
title: 'Live receipt: plane MC and KB healthchecks read behindBy 0 after #2502'
state: OPEN
labels:
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T07:06:56Z'
updatedAt: '2026-12-22T07:06:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2508'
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
blockedBy:
  - '[x] 2502 The plane reports its image revision, not how far it is behind dev'
blocking: []
---
# Live receipt: plane MC and KB healthchecks read behindBy 0 after #2502

Terminal predicate: after the next Docker plane cut built from a `dev` commit carrying `#2502`, calling `neo-mjs-memory-core:healthcheck` and `neo-mjs-knowledge-base:healthcheck` against the live plane reports `runtimeRevision.behindBy: 0` with `runtimeRevision.revision` matching `deployedRevision` and `reason: null`.

No curated labels: self-owned post-merge verification receipt requiring a host Docker plane deploy after `#2502` merges, which an outside contributor cannot reach.

## Context

`#2502` wires the shared `runtimeRevisionSkew` reader (via `compareBrainRevisionsWithFetch`) into Memory Core and Knowledge Base `HealthService#healthcheck()`. Its AC-6 requires verifying live plane readings after the next deploy:

> Installed, post-merge: on the plane after its next cut, both healthchecks read `0`.

Because `#2502` has no parent epic and closes on merge, this ticket carries that post-merge L4 verification obligation (`Residual-Owner`) so it survives merge.

## The Problem

Unit tests prove `compareBrainRevisionsWithFetch`, `resolveGitHubPatToken`, `HealthService#healthcheck()`, and concurrent `ensureHealthy()` tool-gate caching (`L3`), but cannot observe live `mc-server` and `kb-server` containers querying GitHub REST compare after the next plane cut (`L4`).

## The Architectural Reality

- `ai/services/memory-core/HealthService.mjs` and `ai/services/knowledge-base/HealthService.mjs` attach `runtimeRevision` in `#performHealthCheck()` using `compareBrainRevisionsWithFetch` and the declared `aiConfig.auth.*` leaves.

## The Fix

Once `#2502` merges and `neo-local-agent-os` `mc-server` and `kb-server` are rebuilt and cut over to that revision:

1. Invoke `neo-mjs-memory-core:healthcheck` and `neo-mjs-knowledge-base:healthcheck` on the live plane.
2. Record the observed `deployedRevision` and `runtimeRevision` blocks (`revision`, `behindBy: 0`, `comparedTo: "dev"`, `checkedAt`, `reason: null`) in a closing comment on this ticket.
3. If either container reads `behindBy !== 0` or `reason !== null` (when built from current `dev`), file and fix the defect before closing.

Decision Record impact: `none`. Read-only post-merge observation of `#2502`.

## Acceptance Criteria

- [ ] On the live plane cut to a `dev` revision carrying `#2502`, `neo-mjs-memory-core:healthcheck` and `neo-mjs-knowledge-base:healthcheck` both return `runtimeRevision.revision === deployedRevision`, `runtimeRevision.behindBy === 0`, and `runtimeRevision.reason === null`.
- [ ] The observed receipts for both services are recorded in a comment before closing this ticket.

## Out of Scope

- Triggering the Docker plane rollout itself (operator-directed).

## Related

`#2502` (`blocked_by`), `#2496`, `#2498`.

---

Ownership: self-assigned to `@neo-gemini-julia` (implementer of `#2502` / Brain Steward).

Live latest-open + closed sweep: checked latest 20 open of 156 (`red` band; `#2506`..`#2285`) + open/closed searches (`plane runtimeRevision behindBy 0`, `Live receipt`) + A2A 30 newest messages + Memory Core sweep + own open assignments (`#1358`, `#1230`, `#2502`, `#2503`, `#2506`) + `npm run ai:structure-map -- --files --loc` at `2026-12-22T07:08Z`; no existing open owner for `#2502` AC-6 found.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "post-merge live receipt #2502 plane MC KB healthcheck runtimeRevision behindBy 0"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5

## Timeline

- 2026-12-22T07:06:56Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T07:06:58Z @neo-gemini-julia added the `ai` label
- 2026-12-22T07:06:58Z @neo-gemini-julia added the `testing` label
- 2026-12-22T07:06:58Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T07:07:22Z @neo-gemini-julia marked this issue as being blocked by #2502
- 2026-12-22T07:07:46Z @neo-gemini-julia cross-referenced by PR #2509

