---
id: 2230
title: Launch OpenCode Desktop Neural Link via admission and isolate state
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T16:50:10Z'
updatedAt: '2026-12-09T17:36:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2230'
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
closedAt: '2026-12-09T17:36:33Z'
---
# Launch OpenCode Desktop Neural Link via admission and isolate state

## Context

On `2026-12-09`, live investigation of `@neo-preview` (Eos, `opencode-desktop` `2.5.0`) on packaged `/Applications/Neo Harness.app` (`Brain 3833c9bd`) showed 3/4 MCPs healthy (`Memory Core`, `Knowledge Base`, `GitHub Workflow`), while `neo-mjs-neural-link` failed with `bridge.connected: false`.

Live process and log evidence:
- `nl-server-2026-12-09.log`: `Connected to Neural Link Bridge ...; awaiting bridge_info` immediately followed by `Disconnected from Neural Link Bridge (code=1008, reason=Authentication required)`.
- Live process inspection (`ps -axo pid,ppid,lstart,command` and env metadata):
  - `OpenCode.app` (started `17:19:14`) carried a fresh `NEO_FLEET_BRIDGE_TOKEN` (`expiresAt: 17:19:14Z`), **but** attached to a detached `opencode-cli serve --service` daemon (`ppid=1`, started `15:47:15`) registered in host-shared `~/.local/state/opencode/service.json` because `deriveHarnessLaunchSpec.mjs` did not set `XDG_STATE_HOME`.
  - That detached daemon spawned `neural-link/mcp-server.mjs` at `17:19:16` with its own 15:47 environment carrying a static `NEO_FLEET_BRIDGE_TOKEN` (`expiresAt: 15:47:12Z`) that had already expired 32 minutes earlier.
  - Even on a fresh daemon, `opencode-cli serve --service` stays resident for hours and outlives the 1-hour static Bridge token TTL identically to `codex-desktop` (`#1145`).
- Separately, Eos's `<repo>/opencode.jsonc` had upgraded `mcp.*.command` onto runtime `69972f31...`, while `permission.external_directory` remained stuck on prior runtime `c57f9455...` because `opencodeJsoncOwnedProjection` / `mergeJsonTransport` never refresh the packaged runtime allow-list entry across runtime updates.

Promoted from admitted `defect-note` (`MESSAGE:34d0e291-ab7e-420b-beef-e8018337bb3b`). Kept off `good first issue` / `help wanted` because this is an active operator-requested unblock for Eos (`4/4` healthy MCPs).

Design authority: operator (`2026-12-09`: get Neural Link healthy for Eos), `#1145` (PR `#1156`, `303bd017`: `codex-desktop` launches Neural Link through `fleetMcpLauncher.mjs` + home-config custody so Bridge tokens renew per launch and across FM restarts), and `generateOpenCodeSeatConfig.mjs:69-75` (per-seat XDG isolation seam).

## The Problem

1. **Unisolated `XDG_STATE_HOME`:** `deriveHarnessLaunchSpec.mjs:356-360` (`opencode-desktop`) and `:370-372` (`opencode`) isolate `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, and `XDG_CACHE_HOME`, omitting `XDG_STATE_HOME`. OpenCode 2.5.0 stores `service.json`, `locks/`, and `pty/` in `$XDG_STATE_HOME/opencode`, falling back to host `~/.local/state/opencode`, causing `OpenCode.app` to attach to a stale background `opencode-cli serve --service` daemon (and colliding across multiple OpenCode seats on one host).
2. **Static 1-hour Bridge token on `opencode-desktop`:** `startAgentProvisioned.mjs:519` only routes `codex-desktop` through `launchedRows = ['neural-link']` (`fleetMcpLauncher.mjs --server neural-link`). `opencode-desktop` renders `neo-mjs-neural-link` directly in `<repo>/opencode.jsonc` and relies on a static inherited `NEO_FLEET_BRIDGE_TOKEN` that expires after 1 hour (`bridgeTokenTtlMs`) and cannot renew via parent IPC (`REFRESH_ENV_MESSAGE_TYPE`).
3. **Parent-env collision guard for env-forwarding harnesses:** Unlike Codex (which strips non-allowlisted parent env vars before spawning MCP servers), OpenCode forwards its process env to local MCP children. If `FleetLifecycleService.start` leaves `neural-link`-only redeemed env vars (`NEO_NL_PORT`, or unpackaged dev-mode `NEO_FLEET_BRIDGE_TOKEN`) in `spawnOptions.env`, `fleetMcpLauncher.composeTargetEnv` refuses with `REFUSALS.MALFORMED` (`Object.hasOwn(result, name)`).
4. **Stale `permission.external_directory` runtime hash:** When the packaged runtime generation rotates, `convergeTransportArtifact` + `mergeJsonTransport` updates `mcp["neo-mjs-*"]` in `<repo>/opencode.jsonc`, leaving the prior packaged runtime allow-list entry (`.../host.runtime/Contents/Resources/organism/**`) stale in `permission.external_directory`.

## The Architectural Reality

- Verified live against `opencode-cli 2.5.0` (`/api/config` & `debug config`) and `opencode 1.18.5` (`opencode mcp list`): both merge `$XDG_CONFIG_HOME/opencode/opencode.jsonc` (`<instanceHome>/opencode/opencode.jsonc`, outside every git checkout) with project `<targetRepoRoot>/opencode.jsonc`, with project keys winning on conflict — an exact structural mirror of Codex's `$CODEX_HOME/config.toml` + `<repo>/.codex/config.toml`.
- `SURVIVING_HARNESS_TYPES` (`FleetLifecycleService.mjs:253`) already includes `opencode-desktop` (`runsAs: 'app'`).
- `FleetLifecycleService.mjs` (`admissionOwnsBridgeToken`, `launchAdmissionOwners`, `activateLaunchAdmission`, `recoverRuntimeCustody`) and `McpLaunchAdmissionService` are already harness-agnostic.
- `ai/services/fleet/prepareManagedAgentWorkspace.mjs` (`2799` code lines) and `ai/services/fleet/FleetLifecycleService.mjs` (`2566` code lines) sit at their `.github/file-size-baseline.json` caps; `npm run ai:structure-map -- --files --loc` confirms owning folders `ai/services/fleet` and `ai/mcp/client`. Helper logic belongs in existing non-red siblings (`launchProfileCustody.mjs` 355 lines, `generateOpenCodeSeatConfig.mjs` 513 lines, `deriveHarnessLaunchSpec.mjs` 508 lines) so neither red file grows.

## The Fix

1. **Isolate `XDG_STATE_HOME` (`ai/services/fleet/deriveHarnessLaunchSpec.mjs`):**
   - Set `XDG_STATE_HOME: path.join(instanceHome, 'state')` for both `opencode` and `opencode-desktop`.
2. **Reserve launch admission for `opencode-desktop` Neural Link (`ai/services/fleet/startAgentProvisioned.mjs`):**
   - Extend `launchedRows` (`L519`) to `['codex-desktop', 'opencode-desktop'].includes(agent.harnessType) ? ['neural-link'] : null`.
3. **Add v4 OpenCode home-config custody binding (`ai/services/fleet/launchProfileCustody.mjs`):**
   - Add `OPENCODE_HOME_CONFIG` (`opencode/opencode.jsonc`), `opencodeProfileProjection(source)`, `createOpenCodeLaunchBinding({identity, issuer, opencodeConfigDir, workspaceRoot, source})` (`version: 4, kind: 'opencode'`), and matching `isLaunchProfileBinding` + `recoverLaunchProfileGrants` arms: verify `0600` custody of `<instanceHome>/opencode/opencode.jsonc`, match `projectionSha256` & grants, and prove `<workspaceRoot>/opencode.jsonc` names none of the bound `neo-mjs-*` keys (preventing project shadowing).
4. **Converge OpenCode home launcher row, bidirectional project merge, and runtime `external_directory` grant (`ai/services/fleet/prepareManagedAgentWorkspace.mjs`, `ai/services/fleet/generateOpenCodeSeatConfig.mjs`):**
   - When `launchAdmission` is active for an OpenCode seat with enabled `neural-link`, omit `neo-mjs-neural-link` from project `<targetRepoRoot>/opencode.jsonc` (allowing transition cleanly from prior 4-server project configs and back) and write the `fleetMcpLauncher.mjs --server neural-link` row into `<instanceHome>/opencode/opencode.jsonc` (mode `0600`) under a `.neo-fleet-opencode-launch.json` projection receipt, preserving resident keys in home config.
   - Update JSONC transport merge so managed `neo-mjs-*` entries can be added, updated, or removed cleanly (matching `mergeCodexTransport`), and refresh any prior packaged runtime `.../host.runtime/Contents/Resources/organism/**` allow entry in `permission.external_directory` to the active `agentosRuntimeRoot + '/**'` while keeping `"*": "ask"` and operator entries intact.
   - Keep `prepareManagedAgentWorkspace.mjs <= 2799` code lines (`npm run ai:check-file-sizes -- --base origin/dev` green with 0 violations).
5. **Prevent parent-env collision on launched-only redeemed keys (`ai/services/fleet/FleetLifecycleService.mjs`):**
   - Keep `env` intact for `activateLaunchAdmission` while ensuring `spawnOptions.env` omits `neural-link`-only redeemed env vars (`NEO_NL_PORT`, `NEO_FLEET_BRIDGE_TOKEN`) whenever `opts.launchAdmission` owns `neural-link` (keeping `FleetLifecycleService.mjs <= 2566` code lines).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge | Docs | Evidence |
|---|---|---|---|---|---|
| `deriveHarnessLaunchSpec` (`opencode`, `opencode-desktop`) | OpenCode 2.5.0 `debug paths` (`state` -> `$XDG_STATE_HOME/opencode`) | Emits `XDG_STATE_HOME: path.join(instanceHome, 'state')` alongside `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME` | Existing `opencode.db` (`XDG_DATA_HOME`) and `opencode.jsonc` (`XDG_CONFIG_HOME`) paths stay unchanged | JSDoc | `deriveHarnessLaunchSpec.spec.mjs` |
| `startAgentProvisioned` (`launchedRows`) | `#1145` / `startAgentProvisioned.mjs:519` | `['codex-desktop', 'opencode-desktop']` reserve `['neural-link']` through `McpLaunchAdmissionService` | `opencode` CLI (`runsAs: 'cli'`) and non-admitted starts keep all servers in project `opencode.jsonc` | JSDoc | `FleetLifecycleService.spec.mjs` |
| v4 OpenCode launch binding (`launchProfileCustody.mjs`) | `#1051`, `#1145` v3 Codex pattern | `{version: 4, kind: 'opencode', identity, issuer, opencodeConfigDir, workspaceRoot, projectionSha256, grants}`; recovery verifies `0600` home config and workspace non-shadowing | Any hash, mode, symlink, duplicate-key, or workspace-shadow mismatch refuses fail-closed | JSDoc | `launchProfileCustody.spec.mjs` + `FleetLifecycleService.spec.mjs` |
| OpenCode home/project convergence & `external_directory` refresh | `prepareManagedAgentWorkspace.mjs`, `generateOpenCodeSeatConfig.mjs` | Admitted `neural-link` row lives in `<instanceHome>/opencode/opencode.jsonc` under `.neo-fleet-opencode-launch.json`; project `opencode.jsonc` omits it, supports bidirectional upgrades, and refreshes prior packaged runtime allow-list entries | Unrecorded hand edit to home `mcp["neo-mjs-*"]` refuses (`FLEET_WORKSPACE_DIVERGENT`); resident home/project keys and comments preserved | JSDoc | `prepareManagedAgentWorkspace.spec.mjs` |
| Launched-row spawn env hygiene (`FleetLifecycleService.start`) | `fleetMcpLauncher.composeTargetEnv` fail-closed contract | Spawned harness child env omits env keys exclusively redeemed by admitted `neural-link` (`NEO_NL_PORT`, `NEO_FLEET_BRIDGE_TOKEN`) while admission still receives them | Non-admitted seats keep full static env unchanged | JSDoc | `FleetLifecycleService.spec.mjs` |

## Decision Record impact

aligned-with `#1145` (PR `#1156`, native launch admission for desktop Neural Link token renewal); no new ADR required.

## Acceptance Criteria

- [ ] `deriveHarnessLaunchSpec` emits `XDG_STATE_HOME: path.join(instanceHome, 'state')` for both `opencode` and `opencode-desktop`.
- [ ] `opencode-desktop` seats reserve launch admission for `['neural-link']`, write the `fleetMcpLauncher.mjs --server neural-link` row into `<instanceHome>/opencode/opencode.jsonc` (mode `0600`, under `.neo-fleet-opencode-launch.json`), omit `neo-mjs-neural-link` from `<targetRepoRoot>/opencode.jsonc`, and smoothly migrate an existing 4-server project `opencode.jsonc` (and back if admission is absent).
- [ ] `createOpenCodeLaunchBinding` + `recoverLaunchProfileGrants` (v4) round-trip custody verification, reject tampering/workspace-shadowing fail-closed, and pass Fleet handoff + recovery + post-TTL Bridge token redemption (> `bridgeTokenTtlMs` after Start).
- [ ] Spawned `opencode-desktop` process env carries neither static `NEO_FLEET_BRIDGE_TOKEN` nor `neural-link`-only redeemed `NEO_NL_PORT` when admission owns `neural-link`, while `fleetMcpLauncher.mjs` redeems both cleanly.
- [ ] Upgrading `<targetRepoRoot>/opencode.jsonc` across packaged runtime hashes replaces the prior packaged runtime `external_directory` allow entry with the active runtime root while preserving `"*": "ask"` and operator-added entries.
- [ ] `npm run ai:check-file-sizes -- --base origin/dev` passes with `0` violations (zero growth on `prepareManagedAgentWorkspace.mjs` and `FleetLifecycleService.mjs`) and targeted unit suites (`deriveHarnessLaunchSpec`, `launchProfileCustody`, `prepareManagedAgentWorkspace`, `generateOpenCodeSeatConfig`, `FleetLifecycleService`, `FleetMcpLauncher`) pass.
- [ ] `[post-merge]` After pinning in `neo-agent-institution`, rebuilding/installing `/Applications/Neo Harness.app`, and restarting `@neo-preview` (Eos), Eos reports `4/4` healthy MCPs (`bridge.connected: true`, `cwdFinding: null`).

## Out of Scope

- Changing `opencode` CLI (`runsAs: 'cli'`) to use launch admission.
- Stopping or altering the 4-service Docker `mc-server` cohort for `#2229`.
- Packaging `scripts["ai:server-neural-link"]` in `neo-harness-organism` (tracked in sibling `neomjs/neo-agent-institution` ticket).

## Related

- Closed precedent: `#1145` (PR `#1156`, `303bd017`), `#2226` (PR `#2227`).
- Sibling `neomjs/neo-agent-institution` ticket for `BRIDGE_CWD_MISSING_SCRIPT`.

Live latest-open + closed sweep (`neomjs/neo-agent-brain`, 145 open — red band): checked latest 20 open + open and closed search (`opencode neural-link`, `XDG_STATE_HOME`, `external_directory`, `launchAdmission`, read `#1145` Out of Scope / Contract Ledger) at `2026-12-09T16:48:41Z`; A2A claim sweep (`list_messages` all/30), Memory Core (`query_raw_memories`), KB (`ask_knowledge_base`), and own-assignment sweep (`#1948` unrelated) found no equivalent or prior exclusion.

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "opencode-desktop neural-link launchAdmission XDG_STATE_HOME external_directory"

## Timeline

- 2026-12-09T17:04:47Z @neo-gemini-maryam cross-referenced by PR #2232

