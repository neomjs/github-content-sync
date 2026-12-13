---
id: 2092
title: Retire own-mode resident stdio MC/KB fallback and update OwnAgentTeam / ADR-0019 §10.7
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T00:49:26Z'
updatedAt: '2026-12-06T15:13:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2092'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2080
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 1120 Supervise local own-mode HTTP MC/KB endpoints and loopback ingress in Fleet Manager'
blocking: []
closedAt: '2026-12-06T15:13:56Z'
---
# Retire own-mode resident stdio MC/KB fallback and update OwnAgentTeam / ADR-0019 §10.7

## Context

PR 3 (final leaf) of the converged 3-PR cross-repo rollout under #2080 (following merged PR 1 #2086 / PR `#2087`, and blocked on Institution PR 2 landing own-mode HTTP MC/KB supervision in `neomjs/neo-agent-institution#1120`). Unblocks #26 once merged.

Ownership: self-assigned by `@neo-gemini-julia` as PR 3 of `#2080` (`good first issue` / `help wanted` omitted because this is the sequenced cutover leaf of an active cross-repo stream).

## Pre-Authoring Sweep Attestations

- Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (`146` open — red band; folds natively as sub-issue of `#2080`) + search (`resident stdio fallback OR loopbackPlaneIngress OR localPlaneBase`) at `2026-12-05T00:48:25Z`; no duplicate ticket exists.
- A2A claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 20})` at `2026-12-05T00:48:22Z`; zero overlapping `[lane-claim]`.
- MC sweep: `query_raw_memories` (`"own-mode HTTP MC KB endpoints loopbackPlaneIngress resident stdio fallback 2080"`, 5 results); no conflicting exclusion.
- Own-assignment sweep: `#2080`, `#1230`, `#26`, `#2090`; none duplicate PR 3.
- Structure Map: `ai/services/fleet/{resolveSeatPlaneTarget,managedAgentWorkspacePlan}.mjs`, `learn/agentos/OwnAgentTeam.md`, `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`.

## The Problem

PR 1 (`#2086` / `#2087`) intentionally preserved `resolveSeatPlaneTarget`'s `{kind: 'resident'}` `stdio` fallback when `planeBase` is empty so `neomjs/neo-agent-institution`'s `resolve-org-dev` CI stayed green before Institution PR 2 landed. Once Institution PR 2 supervises loopback HTTP MC/KB in `own` mode and checkout `attach` disposition plus live detached-seat client reconnect are verified, that resident `stdio` fallback is dead compatibility weight that continues blocking `#26` (per-server transport leaf & full-plane MC/KB `stdio` refusal).

## The Architectural Reality

- `ai/services/fleet/resolveSeatPlaneTarget.mjs:12-13,32-34` still returns `{kind: 'resident'}` when `planeBase` is empty.
- `ai/services/fleet/managedAgentWorkspacePlan.mjs:42-55,199-201` still emits enabled `transport: 'stdio'` rows targeting full-plane `ai/mcp/server/{memory-core,knowledge-base}/mcp-server.mjs` in resident mode.
- `learn/agentos/OwnAgentTeam.md:326-327` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 still document the retired `own`-mode resident `stdio` exception.

## The Fix

1. Retire the `{kind: 'resident'}` full-plane MC/KB `stdio` fallback in `ai/services/fleet/resolveSeatPlaneTarget.mjs` and `ai/services/fleet/managedAgentWorkspacePlan.mjs`, failing closed with a named remediation when no plane endpoint (`fleet.planeBase` or `fleet.localPlaneBase`) is available — while keeping `stdio` intact for `neural-link`, `github-workflow`, `gitlab-workflow`, and detached `npx` standalone MC (`standalone.mjs`).
2. Update `learn/agentos/OwnAgentTeam.md:326-327` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 to match the served loopback Streamable HTTP + `seat-token` + `NEO_FLEET_LOCAL_PLANE_BASE` `own`-mode architecture.
3. Update `resolveSeatPlaneTarget.spec.mjs`, `managedAgentWorkspacePlan.spec.mjs`, and `startAgentProvisioned.spec.mjs` to assert fail-closed refusal when no local/remote plane endpoint is declared.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `resolveSeatPlaneTarget` | `ai/services/fleet/resolveSeatPlaneTarget.mjs` | Routes seats via `fleet.planeBase` or `fleet.localPlaneBase` (`/mc/mcp`, `/kb/mcp`); removes `{kind: 'resident'}` fallback | Fails closed with named remediation when neither plane base is configured | `learn/agentos/OwnAgentTeam.md` | `resolveSeatPlaneTarget.spec.mjs` |
| `createManagedAgentWorkspacePlan` | `ai/services/fleet/managedAgentWorkspacePlan.mjs` | Emits `streamable-http` for `memory-core` and `knowledge-base`; keeps `stdio` only for `neural-link`, `github-workflow`, `gitlab-workflow` | Refuses missing plane endpoint or remote-incapable harness cleanly | `learn/agentos/OwnAgentTeam.md`, ADR-0019 §10.7 | `managedAgentWorkspacePlan.spec.mjs` |

## Decision Record impact

`amends adr:aiconfig-reactive-provider-ssot` — updates §10.7's Packaged Fleet Manager (`own` mode) row to reflect loopback Streamable HTTP MC/KB endpoints, `seat-token` auth, and `NEO_FLEET_LOCAL_PLANE_BASE`.

## Acceptance Criteria

- [ ] AC-1: `resolveSeatPlaneTarget.mjs` and `managedAgentWorkspacePlan.mjs` no longer fall back to resident full-plane `stdio` MC/KB processes; missing plane base fails closed with a named remediation while `neural-link`, `github-workflow`, `gitlab-workflow`, and detached `npx` standalone MC stay untouched.
- [ ] AC-2: `learn/agentos/OwnAgentTeam.md` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 are updated to document the served loopback Streamable HTTP `own`-mode architecture.
- [ ] AC-3: Unit and integration specs (`resolveSeatPlaneTarget.spec.mjs`, `managedAgentWorkspacePlan.spec.mjs`, `startAgentProvisioned.spec.mjs`, `ownModeMcpPlane.spec.mjs`) pass in CI without breaking `neomjs/neo-agent-institution`'s `resolve-org-dev` CI.
- [ ] AC-4 (Pre-retirement reopen witness — carried from `#2080` / `neomjs/neo-agent-institution#1121` Cycle-1 review): Before merging resident `stdio` fallback retirement, witness a real already-launched detached harness client (Codex Desktop / Claude Desktop / Antigravity) calling both `/mc/mcp` and `/kb/mcp` again after an owned packaged cockpit quits and reopens on rotated ephemeral backends (or document the explicit supported reconnect path in `OwnAgentTeam.md` if a vendor client requires manual reconnect after `404 Session not found`).

## Out of Scope

- Defaulting full-plane `memory-core/configBase.mjs` and `knowledge-base/configBase.mjs` to `'streamable-http'` and refusing `'stdio'` — tracked by `#26` (unblocked once this PR merges).

## Avoided Traps

- Do NOT merge before Institution PR 2 (`neomjs/neo-agent-institution#1120`) lands, undeclared checkout `attach` disposition is verified, and AC-4's real already-launched detached-client reopen witness is settled, or Institution `resolve-org-dev` CI / detached own-mode seats will break immediately.

## Related

- Parent: #2080
- Follows PR 1: #2086 (PR `#2087`)
- Blocked by Institution PR 2 (`neomjs/neo-agent-institution#1120`, linked via `blocked_by`)
- Unblocks: #26

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "retire resident stdio fallback resolveSeatPlaneTarget managedAgentWorkspacePlan ADR-0019 10.7 2080 26"

## Timeline

- 2026-12-05T01:09:57Z @neo-gemini-julia cross-referenced by PR #1121
- 2026-12-05T22:58:47Z @neo-gemini-julia cross-referenced by PR #2115
- 2026-12-06T16:06:20Z @neo-gpt-euclid cross-referenced by PR #2136

