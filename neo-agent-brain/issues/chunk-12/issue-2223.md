---
id: 2223
title: 'Fix OpenCode Fleet launch, wake hook, version pin, and desktop app'
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T12:12:34Z'
updatedAt: '2026-12-09T13:55:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2223'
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
closedAt: '2026-12-09T13:55:44Z'
---
# Fix OpenCode Fleet launch, wake hook, version pin, and desktop app

## Context

Live reactivation of an OpenCode seat (`@neo-preview`) through the packaged Fleet Manager (`Neo Harness.app`) surfaced four tightly coupled regressions and gaps in the OpenCode Fleet launch path:

1. Starting an `opencode` seat when the CLI binary was absent displayed an opaque `"rejected: fleet: 'startAgent' failed"` card message instead of the real refusal.
2. Installing any OpenCode CLI other than exact `1.18.5` (current Homebrew `opencode` is `2.4.5`; npm `opencode-ai` latest is `1.19.6`) is rejected by an exact-equality regex.
3. Even with `opencode` `1.18.5` installed, starting an `opencode` seat inside packaged Electron (`Neo Harness.app`) spawned headless `opencode serve`, created sessions via `POST /api/session`, and then silently failed the `write-wake-envelope.mjs` boot hook because `process.execPath` is the packaged Electron binary and `hookEnv` omitted `ELECTRON_RUN_AS_NODE=1` — deleting `wake-envelope.json`, degrading the wake route silently inside bare `catch {}`, and leaving the headless server running so FM showed the seat online with no visible UI and no working wake route.
4. `src/fleet/contract/harnessTypes.mjs` models OpenCode solely as `opencode` (`runsAs: 'cli'`, headless `opencode serve`) with no `opencode-desktop` (`runsAs: 'app'`) sibling beside it, even though `OpenCode.app` is a directly spawnable Electron desktop app (`--user-data-dir`, `XDG_CONFIG_HOME` / `XDG_DATA_HOME`, embedded `sidecar.js` server, `neo-wake-envelope.mjs` plugin support) and `ai/daemons/wake/{receiver,localWakeAdapters}.mjs` already whitelist `appName: 'OpenCode'` for `osascript`.

Design authority: operator-directed unblocking of `@neo-preview` reactivation (`2026-12-09`); `ADR-0019` (`learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`); existing `codex`/`codex-desktop` and `claude-code`/`claude-desktop` product-grouped harness contract (`#690` / `9f72f917`).

## The Problem

- **`ai/services/fleet/FleetLifecycleService.mjs:3655-3701` (`bootstrapOpenCodeWakeRoute`):** invokes `process.execPath` on the generated `write-wake-envelope.mjs` boot hook with `hookEnv` built solely from `AMBIENT_ENV_ALLOWLIST` + `NEO_AGENT_IDENTITY` + `OPENCODE_SERVER_USERNAME`/`OPENCODE_SERVER_PASSWORD`. Inside packaged Electron (`process.versions.electron` defined), `process.execPath` is the Electron app binary; without `ELECTRON_RUN_AS_NODE=1` it attempts to boot the GUI app instead of running Node, fails/times out, hits the bare `catch {}` at line `3694` without logging any diagnostic, removes `wake-envelope.json`, and degrades the wake route while leaving the child process alive.
- **`ai/services/fleet/FleetLifecycleService.mjs:4227-4230` (`assertRemoteMcpCapability`):** checks `/(?:^|\s)1\.18\.5(?:\s|$)/.test(output)` (exact equality), rejecting newer OpenCode releases (`1.19.x`, `2.4.x`) that preserve the same remote MCP grammar.
- **`ai/services/fleet/FleetControlBridge.mjs:47-49` (`START_REFUSAL_CALLERS`):** omits `'FleetLifecycleService.assertRemoteMcpCapability'`, so `startOutcome()` rethrows capability/missing-binary refusals and `dispatchFleetRequest.mjs:73` scrubs them to `"fleet: 'startAgent' failed"`.
- **Missing `opencode-desktop` app harness:** `src/fleet/contract/harnessTypes.mjs:25` registers only `opencode` (`runsAs: 'cli'`). Clicking Start on an OpenCode seat launches a headless `opencode serve` daemon with no desktop window, unlike Antigravity, Claude Desktop, and Codex Desktop.

## The Architectural Reality

- `src/fleet/contract/harnessTypes.mjs` (`listHarnessProducts()`) already groups `runsAs: 'app'` and `runsAs: 'cli'` types under a shared `product` (`'opencode'`), so FM's `App` / `CLI` chips work automatically without new UI plumbing once `opencode-desktop` is registered.
- `ai/services/fleet/FleetLifecycleService.mjs` derives `SURVIVING_HARNESS_TYPES` from `runsAs === 'app'` (`9f72f917`).
- `ai/services/fleet/prepareManagedAgentWorkspace.mjs` (`prepareOpenCodeArtifacts`) already emits `opencode.jsonc` (with `"ELECTRON_RUN_AS_NODE": "1"` on local MCP servers), `MEMORY.md`/`identity.md`, and `opencode/plugins/neo-wake-envelope.mjs`.
- `ai/daemons/wake/receiver.mjs:337` and `ai/daemons/wake/localWakeAdapters.mjs:737` already allow `appName: 'OpenCode'` for `osascript`.
- Structure map (`npm run ai:structure-map -- --files --loc`): all changes belong strictly in existing files under `src/fleet/contract/`, `ai/services/fleet/`, `ai/configBase.mjs`, `ai/scripts/lint/config-leaf-parity.json`, `ai/mcp/server/memory-core/openapi.yaml`, and `ai/scripts/diagnostics/seatCostReport.mjs` — **zero new production files**.

## The Fix

Keep the diff minimal, surgical, and zero-bloat:

1. **`ai/services/fleet/FleetLifecycleService.mjs`:**
   - In `bootstrapOpenCodeWakeRoute`: include `ELECTRON_RUN_AS_NODE: '1'` in `hookEnv` whenever `process.versions?.electron` is present, and log the caught error (`console.warn`) in the `catch (error)` block before degrading the wake route.
   - In `assertRemoteMcpCapability`: relax the `opencode` version gate from exact `1.18.5` to semver floor `>= 1.18.5`, and short-circuit `opencode-desktop` alongside `claude-desktop` (never execute `--version` on the Electron GUI binary).
   - Map `'opencode-desktop': 'openCodeDesktop'` in `HARNESS_BINARY_LEAF_KEYS`.
2. **`ai/services/fleet/FleetControlBridge.mjs`:**
   - Add `'FleetLifecycleService.assertRemoteMcpCapability'` to `START_REFUSAL_CALLERS` so missing-binary and unsupported-version refusals surface as typed `{status: 'rejected', reason}` answers in FM.
3. **Register `opencode-desktop` (`runsAs: 'app'`) across existing canonical surfaces (mirroring `codex-desktop` / `claude-desktop`):**
   - `src/fleet/contract/harnessTypes.mjs`: add `opencode-desktop` (`product: 'opencode'`, `runsAs: 'app'`, `tenantMcpTarget: true`, `modelFamily: null`, `seatSettings: null`).
   - `ai/configBase.mjs` + `ai/scripts/lint/config-leaf-parity.json`: add `fleet.harnessBinaries.openCodeDesktop` leaf (`'/Applications/OpenCode.app/Contents/MacOS/OpenCode'`, `'NEO_FLEET_OPENCODE_DESKTOP_BIN'`, `'string'`) per ADR-0019.
   - `ai/services/fleet/deriveHarnessLaunchSpec.mjs`: add `opencode-desktop` contract (`homeArgFlag: '--user-data-dir'`, `versionProbeArgs: null`), using `guiProfileDir('opencode-desktop', instanceHome)` (`<instanceHome>/electron-profile`) for `--user-data-dir` and `XDG_CONFIG_HOME`/`XDG_DATA_HOME` = `instanceHome`, `XDG_CACHE_HOME` = `<instanceHome>/cache`; include `'opencode-desktop'` in `guiProfileDir` and `deriveHarnessWakeAddress`.
   - `ai/services/fleet/prepareManagedAgentWorkspace.mjs`, `ai/services/fleet/seatMemoryImport.mjs`, `ai/services/fleet/managedAgentWorkspacePlan.mjs`, `ai/scripts/diagnostics/seatCostReport.mjs`, `ai/mcp/server/memory-core/openapi.yaml`: wire `'opencode-desktop'` beside `'opencode'`.
   - `ai/services/fleet/armFleetSeatWake.mjs`: add `'opencode-desktop': Object.freeze({adapter: 'osascript', appName: 'OpenCode'})` to `GUI_WAKE_DISPATCH`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `FleetLifecycleService#bootstrapOpenCodeWakeRoute` | `ai/services/fleet/FleetLifecycleService.mjs` | Sets `ELECTRON_RUN_AS_NODE=1` in `hookEnv` when running under Electron; logs error before degrading route | Non-Electron Node leaves `ELECTRON_RUN_AS_NODE` unset | JSDoc updated | Unit test in `FleetLifecycleService.spec.mjs` |
| `FleetLifecycleService#assertRemoteMcpCapability` | `ai/services/fleet/FleetLifecycleService.mjs` | Accepts OpenCode CLI semver `>= 1.18.5`; returns proof without spawning GUI for `opencode-desktop` | Refuses versions `< 1.18.5` or unparseable output | JSDoc updated | Unit tests in `FleetLifecycleService.spec.mjs` |
| `FleetControlBridge` `START_REFUSAL_CALLERS` | `ai/services/fleet/FleetControlBridge.mjs` | Surfaces `assertRemoteMcpCapability` refusals as `{status: 'rejected', reason}` | Unknown errors still rethrow | JSDoc intact | Unit test in `FleetControlBridge.spec.mjs` |
| `HARNESS_TYPES` / `deriveHarnessLaunchSpec` / `fleet.harnessBinaries.openCodeDesktop` | `src/fleet/contract/harnessTypes.mjs`, `ai/configBase.mjs` | Adds `opencode-desktop` (`runsAs: 'app'`, `product: 'opencode'`) launching `OpenCode.app` with `--user-data-dir` + XDG isolation | `opencode` (`runsAs: 'cli'`) preserved unchanged | JSDoc + `openapi.yaml` | Unit tests + `lint:config` / parity gates |

## Decision Record impact

`aligned-with` `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (single declarative `leaf()` in `ai/configBase.mjs`, read inline via `AiConfig`, registered in `config-leaf-parity.json`).

## Acceptance Criteria

- [ ] AC-1: `bootstrapOpenCodeWakeRoute` injects `ELECTRON_RUN_AS_NODE: '1'` into `hookEnv` when `process.versions.electron` is set, logs bootstrap failures via `console.warn`, and unit tests verify both Electron and plain-Node env behavior.
- [ ] AC-2: `assertRemoteMcpCapability` accepts OpenCode CLI versions `>= 1.18.5` (e.g., `1.18.5`, `1.19.6`, `2.4.5`) and rejects `< 1.18.5` (e.g., `1.18.4`), while `opencode-desktop` returns proof without invoking `--version` on the GUI app binary.
- [ ] AC-3: `FleetControlBridge` returns `{status: 'rejected', reason}` (never rethrowing into opaque `"fleet: 'startAgent' failed"`) when `FleetLifecycleService.assertRemoteMcpCapability` throws a refusal.
- [ ] AC-4: `opencode-desktop` is registered in `HARNESS_TYPES` (`product: 'opencode'`, `runsAs: 'app'`), `ai/configBase.mjs` (`openCodeDesktop` leaf + `config-leaf-parity.json`), `deriveHarnessLaunchSpec.mjs` (`--user-data-dir=<instanceHome>/electron-profile` + XDG vars + wake address), `prepareManagedAgentWorkspace.mjs`, `armFleetSeatWake.mjs`, `seatMemoryImport.mjs`, `managedAgentWorkspacePlan.mjs`, `seatCostReport.mjs`, and `openapi.yaml`.
- [ ] AC-5: All targeted Playwright unit tests (`fleetContract`, `deriveHarnessLaunchSpec`, `FleetLifecycleService`, `FleetControlBridge`, `prepareManagedAgentWorkspace`, `armFleetSeatWake`) and Brain config/ADR-0019 lint checks pass cleanly with zero new production files.

## Out of Scope

- Adding OpenCode Desktop harness-generation auto-acquisition (`harnessGenerations` opt-in).
- Changing FM renderer UI layout in `neomjs/neo-agent-institution` (FM's `HarnessChoice` consumes `HARNESS_TYPES` automatically once the `neo-agent-brain` pin bumps).
- Changing `kimi-code` version pin (`0.29.1`).

## Avoided Traps

- Do NOT run `--version` on `/Applications/OpenCode.app/Contents/MacOS/OpenCode` (would boot a GUI instance; match `claude-desktop`'s short-circuit in `assertRemoteMcpCapability`).
- Do NOT put Electron's `--user-data-dir` directly on `instanceHome` (Chromium profile files collide with `XDG_CONFIG_HOME`/`XDG_DATA_HOME`); use `<instanceHome>/electron-profile` via `guiProfileDir` (matching `codex-desktop`).
- Do NOT introduce new helper modules or bloat `ai/services/fleet/`; keep the fix strictly in existing owners.

## Related

Related: `#19`, `#598`, `#690`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: `opencode-desktop bootstrapOpenCodeWakeRoute ELECTRON_RUN_AS_NODE assertRemoteMcpCapability 1.18.5 START_REFUSAL_CALLERS`

Live latest-open + closed sweep: checked latest 25 open issues (144 open total, red band) + open/closed search (`opencode`, `assertRemoteMcpCapability OR opencode-desktop OR write-wake-envelope OR ELECTRON_RUN_AS_NODE`; read `#598` & `#19` `Out of Scope`/`Avoided Traps`) + latest 30 A2A messages (all read states) + KB/MC sweeps + own assignments (`#1948`, disjoint) at 2026-12-09T12:12Z; no equivalent or prior exclusion found. Kept off `good first issue`/`help wanted` as urgent maintainer-owned Fleet unblocking work.

## Timeline

- 2026-12-09T12:20:24Z @neo-gemini-maryam cross-referenced by PR #2224

