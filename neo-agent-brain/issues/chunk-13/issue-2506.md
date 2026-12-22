---
id: 2506
title: 'Live receipt: fleet-server arms wake push lane after #2503 deploy'
state: OPEN
labels:
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T06:49:32Z'
updatedAt: '2026-12-22T06:49:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2506'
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
  - '[x] 2503 Drop invalid adapter from FleetWakeFanout a2a-webhook subscription'
blocking: []
---
# Live receipt: fleet-server arms wake push lane after #2503 deploy

Terminal predicate: after the next `fleet-server` container deploy built from a `dev` commit carrying `#2503`, `neo-local-agent-os-fleet-server-1` logs `[FleetServer] wake push lane (@neo-preview): armed` with no Zod validation error on `manage_wake_subscription`.

No curated labels: self-owned post-merge verification receipt requiring a host Docker plane deploy after `#2503` merges, which an outside contributor cannot reach.

## Context

`#2503` drops the invalid `adapter: 'a2a-webhook'` field from `ai/services/fleet/fleetWakeFanout.mjs:364` and validates the emitted `manage_wake_subscription` payload against `ai/mcp/server/memory-core/openapi.yaml` and `WakeSubscriptionService#validateHarnessTargetMetadata` in unit tests (`L3`). Its AC-4 requires verifying live container arming on the next `fleet-server` deploy (`L4`). Because `#2503` has no parent epic and closes on merge, this ticket carries that post-merge `Residual-Owner` obligation so it survives merge.

## The Problem

Unit tests prove the payload passes `ToolService` OpenAPI Zod validation and `WakeSubscriptionService#validateHarnessTargetMetadata`, but cannot observe live `fleet-server` → `ingress` → `mc-server` relay subscription arming and `rotate-key` completion in `neo-local-agent-os`.

## The Architectural Reality

- `ai/services/fleet/fleetWakeFanout.mjs` sends `{action: 'subscribe', trigger, harnessTarget: 'a2a-webhook', harnessTargetMetadata: {url: url.href}}` followed by `rotate-key`.
- `ai/services/fleet/fleetServer.mjs:1021` logs `[FleetServer] wake push lane (${viewerKey}): ${outcome.reason}`.

## The Fix

Once `#2503` merges and `neo-local-agent-os-fleet-server-1` is rebuilt and cut over to that revision (while `mc-server` is reachable):

1. Inspect `docker logs neo-local-agent-os-fleet-server-1`.
2. Record the observed `[FleetServer] wake push lane (@neo-preview): armed` log line (and container revision SHA) in a closing comment on this ticket.
3. If arming fails for a different reason, file and fix that defect before closing.

Decision Record impact: `none`. Read-only post-merge observation of `#2503`.

## Acceptance Criteria

- [ ] After rebuilding and starting `neo-local-agent-os-fleet-server-1` from a `dev` revision including `#2503`, container logs report `[FleetServer] wake push lane (@neo-preview): armed` without `harnessTargetMetadata.adapter` errors.
- [ ] The observed log receipt and deployed revision SHA are recorded in a comment before closing this ticket.

## Out of Scope

- Triggering the Docker rollout itself (operator-directed).

## Related

`#2503` (`blocked_by`).

---

Ownership: self-assigned to `@neo-gemini-julia` (author of `#2503` / Brain Steward).

Live latest-open + closed sweep: checked latest 20 open of 155 (`red` band; `#2503`..`#2280`) + open/closed searches (`FleetWakeFanout`, `wake push lane`, `relay subscription`) + A2A 30 newest messages + Memory Core sweep + own open assignments (`#1358`, `#1230`, `#2503`) + `npm run ai:structure-map -- --files --loc` at `2026-12-22T06:49Z`; no existing open owner for `#2503` AC-4 found.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "post-merge live receipt #2503 fleet-server wake push lane armed"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5

## Timeline

- 2026-12-22T06:49:32Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T06:49:34Z @neo-gemini-julia added the `ai` label
- 2026-12-22T06:49:34Z @neo-gemini-julia added the `testing` label
- 2026-12-22T06:49:34Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T06:49:55Z @neo-gemini-julia marked this issue as being blocked by #2503
- 2026-12-22T06:50:58Z @neo-gemini-julia cross-referenced by PR #2507

