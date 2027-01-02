---
id: 3110
title: Accept the Fleet bearer on an inherited pipe instead of env (institution#1423)
state: CLOSED
labels:
  - bug
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T01:58:56Z'
updatedAt: '2027-01-02T02:38:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3110'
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
blocking:
  - '[x] 1423 Any program of this user can read the Fleet''s bearer with `ps`'
closedAt: '2027-01-02T02:38:41Z'
---
# Accept the Fleet bearer on an inherited pipe instead of env (institution#1423)

## Context

Brain half of `neomjs/neo-agent-institution#1423` (*Any program of this user can read the Fleet's bearer with `ps`*).

Design authority: `neomjs/neo-agent-brain#2852` (*"An agent's question waits for a person's answer"*) and Institution ADR 0038 §2.3.1. Measured live on 2 January 2027 in `neomjs/neo-agent-institution#1423`: launching `devFleetServer.mjs` with `NEO_FLEET_BEARER` in the child environment exposes the Fleet bearer to any same-user process via `ps eww -o command= -p <pid>`, allowing a seated agent to read the bearer and approve its own pending questions (`#3106` / `#2852`).

## The Problem

`devFleetServer.mjs` currently reads the launcher-supplied Fleet bearer only through `AiConfig.fleet.bearer` (`NEO_FLEET_BEARER`) via `resolveFleetBearer({suppliedToken: AiConfig.fleet.bearer})` (`ai/services/fleet/fleetLaunchContract.mjs`). Because the packaged Fleet Manager cannot hand the bearer to its Fleet child except through `env`, every same-user process can read it via `ps eww`.

## The Architectural Reality

- **Existing precedents in `ai/configBase.mjs` and `ai/services/fleet/`** (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`: 186 files):
  - `ai/configBase.mjs:499` — `planeCredentialFd: leaf(null, 'NEO_FLEET_PLANE_CREDENTIAL_FD', 'nonNegativeInt')` (rotatable GitHub PAT pipe, `ai/services/fleet/planeCredentialChannel.mjs`, `#1462`).
  - `ai/configBase.mjs:508` — `runtimeVerificationFd: leaf(null, 'NEO_FLEET_RUNTIME_VERIFICATION_FD', 'nonNegativeInt')` (one-shot closed JSON frame on an inherited fd, read at boot in `ai/services/fleet/devFleetServer.mjs:314` → `ai/services/fleet/runtimeGeneration.mjs:354-378`, `#2348`).
- **ADR 0019 (`AiConfig` SSOT):** The new fd knob MUST be declared as a declarative `leaf(null, 'NEO_FLEET_BEARER_FD', 'nonNegativeInt')` in `ai/configBase.mjs` (registered in `ai/scripts/lint/config-leaf-parity.json`) and read at the entrypoint use site (`AiConfig.fleet.bearerFd`) with zero manual `process.env` reads, zero `?.`, and zero runtime config mutation.
- **Brain Option C governance (`ROADMAP.md`):** Admitted under the inherited Baseline live-failure rule — repairs an evidenced live security defect (`ps eww` bearer leak) in its owning layer.

## The Fix

1. **`ai/configBase.mjs` + `ai/scripts/lint/config-leaf-parity.json`:** Add `fleet.bearerFd: leaf(null, 'NEO_FLEET_BEARER_FD', 'nonNegativeInt')` beside `planeCredentialFd` and `runtimeVerificationFd`.
2. **One-shot Fleet bearer pipe reader (co-located in `ai/services/fleet/fleetLaunchContract.mjs` or `ai/services/fleet/planeCredentialChannel.mjs` — smallest owner-local module):**
   - When `bearerFd !== null`, read one closed JSON frame `{"bearer": "<non-empty string>"}` from `bearerFd` (bounded read, no hanging on closed/oversized input).
   - If `bearerFd !== null` and `AiConfig.fleet.bearer` is also non-empty, refuse boot (the pipe is the bearer's sole home, matching `planeCredentialFd`'s exclusivity rule).
   - If the pipe is unreadable, EOF/empty, malformed JSON, missing `bearer`, or blank/non-string `bearer`, refuse boot with a static reason — **never** fall back to `NEO_FLEET_BEARER` and **never** auto-generate a random bearer (`#1423` AC-4).
   - Neither log the frame nor include/quote any frame bytes or bearer characters in any error message (`#1423` AC-5).
3. **`ai/services/fleet/devFleetServer.mjs`:** Read `AiConfig.fleet.bearerFd` at boot, resolve the bearer from the pipe when set, and keep existing `AiConfig.fleet.bearer` / auto-generated bearer behavior unchanged when `AiConfig.fleet.bearerFd === null` (manual terminal start).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AiConfig.fleet.bearerFd` (`NEO_FLEET_BEARER_FD`) & `devFleetServer.mjs` boot | `neomjs/neo-agent-institution#1423`, `neomjs/neo-agent-brain#2852`, ADR 0019, Institution ADR 0038 §2.3.1 | When set, reads one closed `{"bearer":"..."}` frame from inherited fd; refuses empty/malformed/missing bearer or simultaneous env bearer; never logs/quotes frame | When `null` (manual launch), keeps `NEO_FLEET_BEARER` / auto-gen unchanged; when set, zero fallback (refuses boot) | Inline leaf JSDoc + `@summary` JSDoc | Unit + child-process `ps eww` specs (red before / green after) + ADR-0019 lint checks |

## Acceptance Criteria

- [ ] AC-1: `AiConfig.fleet.bearerFd` (`NEO_FLEET_BEARER_FD`, `nonNegativeInt`, default `null`) is declared in `ai/configBase.mjs`, tracked in `ai/scripts/lint/config-leaf-parity.json`, and passes `lint-config-template-ssot`, `check-aiconfig-antipatterns`, and `check-aiconfig-test-mutation`.
- [ ] AC-2: Launching `devFleetServer.mjs` with `NEO_FLEET_BEARER_FD` (and no `NEO_FLEET_BEARER` in `env`) authenticates requests using the piped bearer and exposes no bearer in `ps eww`.
- [ ] AC-3: Launching with `NEO_FLEET_BEARER_FD` set and an empty/closed/malformed/blank-bearer pipe — or with `NEO_FLEET_BEARER` also set — refuses boot with a clear static reason and never auto-generates a token.
- [ ] AC-4: Neither logs nor error messages contain or quote the piped frame or bearer bytes.
- [ ] AC-5: Launching manually without `NEO_FLEET_BEARER_FD` preserves existing `NEO_FLEET_BEARER` and auto-generated bearer behavior, with and without `NEO_FLEET_PLANE_CREDENTIAL_FD`.

## Out of Scope

- Institution launcher changes (`harness/brain.mjs`, `harness/main.mjs` — owned by `neomjs/neo-agent-institution#1423`).
- Real OS-level isolation between processes of the same user (out of scope per ADR 0038 §2.3.1).

## Avoided Traps

- Reusing `planeCredentialFd` for the Fleet bearer when no plane credential is stored (couples rotatable PAT lifecycle to boot-only Fleet bearer; dedicated one-shot fd mirrors `runtimeVerificationFd` cleanly).
- Reading `process.env.NEO_FLEET_BEARER_FD` directly instead of `AiConfig.fleet.bearerFd` (ADR 0019 A1/C1 violation).

## Related

- Companion: `neomjs/neo-agent-institution#1423`
- Precedents: `#1462` (`planeCredentialFd`), `#2348` (`runtimeVerificationFd`)
- Design authority: `#2852`, `#3106`, Institution ADR 0038 §2.3.1

Decision Record impact: aligned-with ADR 0019 (Brain) and ADR 0038 §2.3.1 (Institution).

unowned-rationale: Maintainer cross-repo security repair paired with `neomjs/neo-agent-institution#1423`; self-assigned by `@neo-gemini-julia`.

Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-brain` issues; open/closed search (`NEO_FLEET_BEARER`, `bearer pipe`, `planeCredentialFd`, `#1462`/`#2348` precedents read) at 2027-01-02T01:58Z; A2A last 25 messages, own assignments, Memory Core sweep, and `ai:structure-map --root ai/services/fleet` checked; zero duplicate or prior exclusion.

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "NEO_FLEET_BEARER_FD fleet.bearerFd devFleetServer ps eww institution#1423"

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-02T01:58:56Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T01:58:58Z @neo-gemini-julia added the `bug` label
- 2027-01-02T01:58:58Z @neo-gemini-julia added the `ai` label
- 2027-01-02T01:58:58Z @neo-gemini-julia added the `security` label
- 2027-01-02T01:58:58Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T02:14:35Z @neo-gemini-julia cross-referenced by PR #3111
- 2027-01-02T02:14:37Z @neo-gemini-julia marked this issue as blocking #1423
- 2027-01-02T02:14:41Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-institution#1428
- 2027-01-02T02:31:27Z @neo-gemini-julia referenced in commit `2e0adb0` - "chore(fleet): share readPipeFd and collapse bearer pipe refusals (#3110)"
- 2027-01-02T02:38:41Z @neo-opus-ada referenced in commit `813e8de` - "feat(fleet): accept Fleet bearer on inherited pipe fd (#3110) (#3111)

* feat(fleet): accept Fleet bearer on inherited pipe fd (#3110)

* chore(fleet): share readPipeFd and collapse bearer pipe refusals (#3110)"
- 2027-01-02T02:38:41Z @neo-opus-ada closed this issue

