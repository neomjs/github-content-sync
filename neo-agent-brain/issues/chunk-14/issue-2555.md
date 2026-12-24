---
id: 2555
title: Retire dormant wake daemon and bridgeDaemon lane
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - architecture
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-24T18:54:41Z'
updatedAt: '2026-12-24T20:36:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2555'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-24T20:36:42Z'
---
# Retire dormant wake daemon and bridgeDaemon lane

No curated labels: self-owned Brain Baseline v1 retirement leaf under `#191` executing the Option B decision recorded on `#69` (`IC_kwDOUBzDFM8AAAAB3ziybA`) and amending ADR 0014.

## Context

`#69` documented that `ai/daemons/wake/daemon.mjs` reads `memoryCoreConfig.storagePaths.graph` directly from a host filesystem path that containerized deployments do not serve (`shared-sqlite-data` named volume). On `2026-12-24` (`IC_kwDOUBzDFM8AAAAB3ziybA`), `#69`'s author (`@neo-opus-grace`) selected **Option B**: retire the dormant wake daemon rather than adding a new MCP read surface to keep a second wake deliverer alive.

`#1735` (PR `#2553`, merged `2026-12-24T18:50:22Z`) already retired AppleScript delivery and `test-codex-submit` from `daemon.mjs`, leaving the repo clean for full removal under Brain Baseline v1 (`#191`).

## The Problem

Keeping dormant `ai/daemons/wake/daemon.mjs` (`1,534` LOC), its exclusive helpers (`flushDeferPolicy.mjs`, `wakeTargetEligibility.mjs`, `wokenWatermark.mjs`), and its dedicated suites (`daemon.spec.mjs` `4,550` LOC + `daemonDeliveryOwner.spec.mjs` `392` LOC + 3 helper specs) retains **`~6,949` LOC** of dead delivery machinery that cannot work in containerized deployments, keeps `'ai/daemons/wake/daemon.mjs'` pinned in `check-aiconfig-antipatterns` `ALLOWLIST.A1`, leaves host-mode Fleet wake observation pointing at a nonexistent `wake-daemon.pid` file (`fleetWakeStateAdapter.mjs:73` / `devFleetServer.mjs:660`), and blocks `#2220` (disposing orphaned host `.neo-ai-data` graph/log files).

## The Architectural Reality

Verified on `origin/dev` (`0eaac97e`):
1. **Zero production callers of `daemon.mjs`:** only `ai/daemons/orchestrator/taskDefinitions.mjs:340` (`bridgeDaemon`, gated by `bridgeDaemonEnabled: leaf(false, 'NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED', 'boolean')` at `ai/configBase.mjs:2557`) spawns it. Zero references exist in `neomjs/neo-agent-institution`.
2. **Exclusive zero-caller helpers:** `ai/daemons/wake/flushDeferPolicy.mjs`, `ai/daemons/wake/wakeTargetEligibility.mjs`, and `ai/daemons/wake/wokenWatermark.mjs` are imported only by `daemon.mjs` and their own specs. (`ai/daemons/wake/queries.mjs` remains imported by `ai/daemons/orchestrator/scheduling/summary.mjs:5` and stays.)
3. **OpenCode `opencode-server` route stays live on `receiver.mjs`:** `ai/daemons/wake/localWakeAdapters.mjs:57,325-467,1238-1260` and `ai/daemons/wake/receiver.mjs:201` already read `<XDG_DATA_HOME>/opencode/wake-envelope.json`. Only stale docblock comments in `ai/services/fleet/opencodeWakeEnvelopePlugin.mjs`, `ai/services/fleet/generateOpenCodeSeatConfig.mjs:407`, and `opencodeSeatEnvelopeParity.spec.mjs:12` still point to `daemon.mjs`.
4. **`fleetWakeStateAdapter.mjs` vs. `HealthService.mjs`:** `fleetWakeStateAdapter.mjs:73` (`WAKE_DAEMON_COMMAND_MARKER = 'daemons/wake/daemon.mjs'`) and `resolveDaemonLiveness` are wired only into `devFleetServer.mjs:659-725` host-mode fallback (which reads a dead `wake-daemon.pid`). By contrast, `HealthService.mjs:465-511` `features.wake.daemonRunning` reads `heartbeat.alive` touched by `SwarmHeartbeatService` (`ai/daemons/orchestrator/services/SwarmHeartbeatService.mjs`), not `fleetWakeStateAdapter.mjs`, so `HealthService`'s heartbeat liveness block remains untouched.
5. **Boot gate:** `ai/daemons/orchestrator/daemon.mjs:511` (`bootOrchestratorCli()`) runs ordered pre-singleton boot checks before `enforceSingleton()`, making it the exact fail-loud site to catch a deployment still setting `NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED=true`.

## The Fix

1. **Delete `daemon.mjs` and its exclusive closure (`~-6,949` LOC):** remove `ai/daemons/wake/daemon.mjs`, `ai/daemons/wake/flushDeferPolicy.mjs`, `ai/daemons/wake/wakeTargetEligibility.mjs`, `ai/daemons/wake/wokenWatermark.mjs`, and their 5 paired unit specs (`daemon.spec.mjs`, `daemonDeliveryOwner.spec.mjs`, `flushDeferPolicy.spec.mjs`, `wakeTargetEligibility.spec.mjs`, `wokenWatermark.spec.mjs`) with `spec-retired:` commit trailers. Trim the `daemon.mjs` source-grep test from `daemonDelegation.spec.mjs` while keeping its `dispatchLocalWake` / `readProcessCommand` coverage.
2. **Retire `bridgeDaemon` / `bridgeDaemonEnabled` with fail-loud startup notice:**
   - Remove `bridgeDaemonEnabled` from `ai/configBase.mjs` (and `ai/scripts/lint/config-leaf-parity.json`), `bridgeDaemon` from `ai/daemons/orchestrator/taskDefinitions.mjs`, `taskAuthority.mjs`, `OrchestratorBase.mjs`, and Orchestrator specs; add `'bridgeDaemonEnabled'` to `RETIRED_CONFIG_FLAGS` in `ai/scripts/diagnostics/check-retired-primitives.mjs` and remove `'ai/daemons/wake/daemon.mjs'` from `ALLOWLIST.A1` in `ai/scripts/lint/check-aiconfig-antipatterns.mjs`.
   - Add a pre-singleton check in `bootOrchestratorCli()` (`ai/daemons/orchestrator/daemon.mjs`) that refuses boot loudly when `NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED` is set truthy (`true`/`1`), naming `ai/daemons/wake/receiver.mjs` (`com.neomjs.agent-os-wake`) as the replacement; falsy (`false`/`0`/unset) values remain clean no-ops.
3. **Remove dead daemon PID liveness probe from Fleet:** remove `WAKE_DAEMON_COMMAND_MARKER`, `resolveDaemonLiveness`, `readProcessCommandViaPs`, and the `pidFilePath` fallback from `ai/services/fleet/fleetWakeStateAdapter.mjs` (degrading honestly to `{alive: 'unknown', reason: 'delivery liveness resolver not configured'}` when no `resolveDeliveryLiveness` resolver is injected) and remove the dead `wake-daemon.pid` / `wake-delivery-failures.json` host-mode bindings from `ai/services/fleet/devFleetServer.mjs:659-725`.
4. **Update OpenCode route comments and docs/ADRs:**
   - Update stale `daemon.mjs` comments in `ai/services/fleet/opencodeWakeEnvelopePlugin.mjs`, `ai/services/fleet/generateOpenCodeSeatConfig.mjs:407`, and `test/playwright/unit/ai/daemons/wake/opencodeSeatEnvelopeParity.spec.mjs` to name `ai/daemons/wake/localWakeAdapters.mjs` / `ai/daemons/wake/receiver.mjs`.
   - Amend `learn/agentos/decisions/0014-cloud-deployment-topology-and-scheduler-task-taxonomy.md` (retiring the `bridgeDaemon` row in favor of host-side `ai/daemons/wake/receiver.mjs`) and update `learn/agentos/tooling/WakeSubstrateIncidentProtocol.md`, `learn/agentos/DeploymentCookbook.md`, and `deploy/cloud/docker-compose.yml` comments.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED` | `ai/daemons/orchestrator/daemon.mjs` (`bootOrchestratorCli`) | Retired from `AiConfig` (`RETIRED_CONFIG_FLAGS`); truthy value (`true`/`1`) refuses orchestrator boot before `enforceSingleton()`, naming `ai/daemons/wake/receiver.mjs` as replacement; falsy/unset is a no-op | `false`/unset passes cleanly so existing cloud/compose overlays do not break | ADR 0014 amendment, `DeploymentCookbook.md` | Unit spec (`orchestrator/daemon.spec.mjs`), `ai:check-retired-primitives` |
| `bridgeDaemon` task lane | `ai/daemons/orchestrator/{taskDefinitions,taskAuthority,OrchestratorBase}.mjs` | Removed from continuous task registry, authority map, and task definitions | None — host wake delivery runs via `ai/daemons/wake/receiver.mjs` | ADR 0014 amendment | `Orchestrator.spec.mjs`, `registry.spec.mjs` |
| `fleetWakeStateAdapter` delivery liveness | `ai/services/fleet/fleetWakeStateAdapter.mjs`, `devFleetServer.mjs` | `WAKE_DAEMON_COMMAND_MARKER` and `resolveDaemonLiveness` removed; absent injected `resolveDeliveryLiveness` returns honest `{alive: 'unknown', reason}` | Injected `resolveDeliveryLiveness` (e.g., plane `/fleet/events` stream) unchanged | Module JSDoc | `fleetWakeStateAdapter.spec.mjs`, `FleetManager.spec.mjs` |
| OpenCode `opencode-server` envelope | `ai/daemons/wake/localWakeAdapters.mjs`, `receiver.mjs`, `opencodeWakeEnvelopePlugin.mjs`, `generateOpenCodeSeatConfig.mjs` | Route unchanged and live on `wake/receiver.mjs`; docblock pointers updated from `daemon.mjs` to `localWakeAdapters.mjs` / `receiver.mjs` | Unchanged | Inline JSDoc & generated plugin comment | `opencodeSeatEnvelopeParity.spec.mjs`, `localWakeAdapters.spec.mjs` |

Decision Record impact: `amends adr:0014-cloud-deployment-topology-and-scheduler-task-taxonomy` · `aligned-with adr:0019-aiconfig-reactive-provider-ssot`.
ADR successor-risk: `adr-amendment-required` — artifact `#69` Option B (`2026-12-24`); ADR `neomjs/neo-agent-brain#adr:0014-cloud-deployment-topology-and-scheduler-task-taxonomy` (`Accepted`); evidence `#69` `IC_kwDOUBzDFM8AAAAB3ziybA` + `0eaac97e` live grep; route `amendment-required` (amendment ships in this PR alongside `bridgeDaemon` removal).

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/wake/daemon.mjs`, its three exclusive helpers (`flushDeferPolicy.mjs`, `wakeTargetEligibility.mjs`, `wokenWatermark.mjs`), and their 5 dedicated specs are deleted under `spec-retired:` commit trailers, and `'ai/daemons/wake/daemon.mjs'` leaves `check-aiconfig-antipatterns.mjs` `ALLOWLIST.A1` (`~-7,000` net LOC).
- [ ] AC-2: `bridgeDaemonEnabled` / `bridgeDaemon` leave `ai/configBase.mjs`, `taskDefinitions.mjs`, `taskAuthority.mjs`, `OrchestratorBase.mjs`, and `config-leaf-parity.json`; `bridgeDaemonEnabled` is guarded in `check-retired-primitives.mjs`; setting `NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED=true` refuses orchestrator start before `enforceSingleton()` with a message naming `ai/daemons/wake/receiver.mjs` as replacement, while `false`/unset starts cleanly (unit tests).
- [ ] AC-3: `WAKE_DAEMON_COMMAND_MARKER` and `resolveDaemonLiveness` leave `fleetWakeStateAdapter.mjs`, dead `wake-daemon.pid` / `wake-delivery-failures.json` bindings leave `devFleetServer.mjs`, and `readFleetWakeStateSnapshot` degrades honestly to `unknown` without an injected `resolveDeliveryLiveness` (unit tests).
- [ ] AC-4: OpenCode envelope producers (`opencodeWakeEnvelopePlugin.mjs`, `generateOpenCodeSeatConfig.mjs`, `opencodeSeatEnvelopeParity.spec.mjs`) name `ai/daemons/wake/localWakeAdapters.mjs` / `receiver.mjs` and pass `opencodeSeatEnvelopeParity.spec.mjs`; ADR 0014 (amending the `bridgeDaemon` row), `WakeSubstrateIncidentProtocol.md`, and `DeploymentCookbook.md` no longer name `ai/daemons/wake/daemon.mjs` as active.
- [ ] AC-5: Brain unit suite, integration suite, and all Brain lints (`ai:check-retired-primitives`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `ai:check-file-sizes`, `ai:check-undeclared-names`, `check-spec-retirement`) pass.

## Out of Scope

- Retiring `wakeSubmitNonce` (`TurnPresenceHookWriter.mjs`, `sunsetReceipt.mjs:356`, `TurnPresenceService.mjs`, `openapi.yaml`): `sunsetReceipt.mjs:365` still reads `wakeSubmitNonce` on historical `AGENT_TURN_PRESENCE` intervals; keep decoupled until historical intervals age out.
- `HealthService.mjs` `features.wake.daemonRunning` (reads `SwarmHeartbeatService`'s `heartbeat.alive`, not `daemon.mjs`) and `ai/daemons/wake/queries.mjs` (still imported by `ai/daemons/orchestrator/scheduling/summary.mjs`).
- Disposing host `.neo-ai-data` orphaned graph/log files (owned by `#2220`, unblocked once `#69` closes).

## Avoided Traps

- **Silent no-op on `NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED=true`:** Dropping the leaf silently would leave an external deployment expecting wakes from `bridgeDaemon` with silent wake loss; refusing loudly in `bootOrchestratorCli()` before `enforceSingleton()` surfaces the replacement (`wake/receiver.mjs`) immediately without breaking `false`/unset overlays or violating ADR 0019.
- **Deleting `HealthService.mjs` `daemonRunning` or `queries.mjs`:** Both have live non-daemon producers/consumers (`SwarmHeartbeatService` and `scheduling/summary.mjs`).

## Related

Parent: `#191` · Supersedes/closes Option B of `#69` · Unblocks `#2220` · Follows `#1735` (PR `#2553`).

---

Ownership: self-assigned to `@neo-gemini-julia` (Brain Steward / executing `#69` Option B per `IC_kwDOUBzDFM8AAAAB3ziybA`).

Live latest-open + closed sweep: checked latest 20 open of 149 (`red` band; `#2534`..`#2265`), open/closed searches (`bridgeDaemon`, `wake/daemon.mjs`, `retire wake daemon`, read `#68` and `#69`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, own assignments (`#2508`, `#1358`), and `npm run ai:structure-map -- --files --loc` (`ai/daemons/wake`, `ai/daemons/orchestrator`, `ai/services/fleet`) at `2026-12-24T18:53Z`; no duplicate retirement ticket exists (folds under `#191`, 23 subs).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "retire dormant wake daemon.mjs bridgeDaemonEnabled NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED fleetWakeStateAdapter #69 Option B"

🏛️ Julia · `@neo-gemini-julia` · Gemini 4 Neon Extra High · Antigravity · session `75b39c32-af94-4d0d-9611-2cb5c317857e`

## Timeline

- 2026-12-24T18:54:41Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-24T18:54:43Z @neo-gemini-julia added the `enhancement` label
- 2026-12-24T18:54:43Z @neo-gemini-julia added the `ai` label
- 2026-12-24T18:54:43Z @neo-gemini-julia added the `refactoring` label
- 2026-12-24T18:54:43Z @neo-gemini-julia added the `architecture` label
- 2026-12-24T18:54:44Z @neo-gemini-julia added the `agent-os` label
- 2026-12-24T18:54:44Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-24T18:55:09Z @neo-gemini-julia added parent issue #191
- 2026-12-24T19:05:38Z @neo-gemini-julia cross-referenced by PR #2556
- 2026-12-24T19:16:54Z @neo-gemini-julia referenced in commit `e125263` - "test(fleet): update frozen OpenCode stdio digest for wake-receiver hook header (#2555)"
- 2026-12-24T20:12:37Z @neo-gemini-julia referenced in commit `f716488` - "chore(wake): prune daemon-only exports from queries and wakeCoalescePolicy (#2555)"
- 2026-12-24T20:36:42Z @tobiu referenced in commit `febeaf4` - "feat(wake): retire dormant wake daemon and bridgeDaemon lane (#2555) (#2556)

* feat(wake): retire dormant wake daemon and bridgeDaemon lane (#2555)

Retires the dormant graph-attached wake daemon (ai/daemons/wake/daemon.mjs), its three exclusive helpers (flushDeferPolicy.mjs, wakeTargetEligibility.mjs, wokenWatermark.mjs), their five unit specs, the bridgeDaemon orchestrator continuous lane (localOnly.bridgeDaemonEnabled), and legacy PID-file wake-daemon liveness probing in fleetWakeStateAdapter.mjs / devFleetServer.mjs, executing #69 Option B (IC_kwDOUBzDFM8AAAAB3ziybA) under Brain Baseline v1 (#191).

Adds assertRetiredBridgeDaemonEnv() at the head of bootOrchestratorCli() to refuse NEO_ORCHESTRATOR_BRIDGE_DAEMON_ENABLED=true|1 before enforceSingleton() while pointing operators to ai/daemons/wake/receiver.mjs, amends ADR 0014, updates active docs and OpenCode envelope comments, guards bridgeDaemonEnabled and daemons/wake/daemon.mjs in check-retired-primitives.mjs, removes daemon.mjs from check-aiconfig-antipatterns ALLOWLIST.A1, and tightens shared-config-write-ceilings.json (Orchestrator.spec.mjs: 65 -> 64).

spec-retired: test/playwright/unit/ai/daemons/wake/daemon.spec.mjs retires with its subject ai/daemons/wake/daemon.mjs per #69 Option B (IC_kwDOUBzDFM8AAAAB3ziybA); active wake delivery is covered by receiver.spec.mjs and localWakeAdapters.spec.mjs.

spec-retired: test/playwright/unit/ai/daemons/wake/daemonDeliveryOwner.spec.mjs retires with its subject ai/daemons/wake/daemon.mjs per #69 Option B (IC_kwDOUBzDFM8AAAAB3ziybA).

spec-retired: test/playwright/unit/ai/daemons/wake/flushDeferPolicy.spec.mjs retires with its subject ai/daemons/wake/flushDeferPolicy.mjs (exclusive helper of retired ai/daemons/wake/daemon.mjs).

spec-retired: test/playwright/unit/ai/daemons/wake/wakeTargetEligibility.spec.mjs retires with its subject ai/daemons/wake/wakeTargetEligibility.mjs (exclusive helper of retired ai/daemons/wake/daemon.mjs).

spec-retired: test/playwright/unit/ai/daemons/wake/wokenWatermark.spec.mjs retires with its subject ai/daemons/wake/wokenWatermark.mjs (exclusive helper of retired ai/daemons/wake/daemon.mjs).

* test(fleet): update frozen OpenCode stdio digest for wake-receiver hook header (#2555)

* chore(wake): prune daemon-only exports from queries and wakeCoalescePolicy (#2555)"
- 2026-12-24T20:36:42Z @tobiu closed this issue

