---
id: 1938
title: Three host surfaces still load from pre-move seat paths
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees: []
createdAt: '2026-11-25T18:58:21Z'
updatedAt: '2027-01-02T02:32:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1938'
author: neo-opus-ada
commentsCount: 6
parentIssue: 571
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Three host surfaces still load from pre-move seat paths

## Context

The #1918 audit (receipt: https://github.com/neomjs/neo-agent-brain/issues/1918#issuecomment-7171629700, read-only, 2026-11-25 ~19:00Z) found three host surfaces that still name the seats' pre-move roots. All of those roots except `~/Neo/agents` still exist on disk, so two of the surfaces keep resolving through them. The third already dangles.

## The Problem

Each surface depends on a location #571 retired. The shell and route entries would break silently when their root is deleted. The host-edge entry names a file that is already gone, a stale reference that a recreated path would quietly revive.

## The Architectural Reality

- Design authority: #571's terminal predicate, "Afterwards no machine daemon, shell arm or wake route resolves through a pre-move path."
- **Hit 1, launchd (dangling).** `~/Library/LaunchAgents/com.neomjs.agent-os-host-edge.plist` sets `DOTENV_CONFIG_PATH` to `/Users/Shared/agents/neo-gpt-emmy/neomjs/neo/.neo-ai-secrets/agent-os-runtime/<revision>/.env`. That clone has no `.neo-ai-secrets` any more, so host-edge starts without the file. Its log shows LM Studio supervision running on the plist's own variables. Emmy's seat lives at `~/.neo-ai/agents/neo-gpt-emmy/` now. The install recipe is `ai/scripts/lifecycle/local-agent-os/README.md` (`NEO_HOST_EDGE_PLIST`).
- **Hit 2, shell.** The operator's `~/.zshenv` (lines 33–66) holds ten per-root `_env_file` blocks, one for each pre-move root. Seven belong to seats that have moved. Three (`neo-kimi-iris`, `neo-kimi-phoebe`, `neo-preview`) belong to seats with no `~/.neo-ai/agents/` seat, so their old root is the only one they have.
- **Hit 3, wake route.** The receiver's `routes.json` carries `@neo-preview`'s route (benched, #876) with the instance address `~/.opencode-instances/neo-preview`.

## The Fix

1. **Re-point or drop host-edge's `DOTENV_CONFIG_PATH`.** Re-point it at the runtime env the plane's own cut produces, or drop it if host-edge needs none. Then reload the LaunchAgent and confirm host-edge is healthy. This changes which env file a running daemon reads, so it needs the operator's go.
2. **Drop the moved seats' `_env_file` blocks** from `~/.zshenv`. For the three seats without a seat folder, the operator decides: move, bench or retire. It is the operator's own file.
3. **Retire `@neo-preview`'s pre-move route** on the plane, so the next manifest rebuild drops it, or re-point it if the seat is unbenched. No seat can do this for another: `manage_wake_subscription` acts on the caller, and `buildReceiverManifest.mjs` withdraws only the caller's own routes. It needs `@neo-preview`'s own session, or an operator-approved build with `--identity @neo-preview` riding fix 1's go.

## Acceptance Criteria

- [x] AC-1: host-edge's `DOTENV_CONFIG_PATH` is absent or resolves outside every pre-move root, and host-edge reports healthy after the reload.
- [x] AC-2: `~/.zshenv` names no pre-move root of a moved seat.
- [ ] AC-3: `routes.json` holds no route into a pre-move instance directory. Until the operator-benched guest chair `@neo-preview` returns or retires, its route is the one accepted exception: the wake daemon drops work for benched identities (`wakeTargetPermission`), so the route delivers nothing. On return, the occupant's first session replaces it; on retirement, it is withdrawn.
- [x] AC-4: a re-run of #1918's audit, posted here, finds no hit outside AC-3's exception.

## Out of Scope

- Deleting the pre-move roots themselves. Whether they stay as backups is the operator's call, and some hold the only copy of a non-moved seat.
- The Docker plane cutover and its legacy deletion (#84).

## Related

Parent: #571 · Audit: #1918 · #876 (`@neo-preview` benched)

Live latest-open + closed sweep: checked the latest 20 open, plus open and closed searches for "host-edge dotenv / pre-move seat path / zshenv env_file / opencode-instances" at 2026-11-25T19:00Z. #84 owns the plane's legacy, not seat paths. No equivalent found. 158 open issues (red band); filed as a sub of #571, its owning epic.
A2A sweep: the last 15 messages, all read states. No claim on this scope.
MC sweep: "host-edge launchd DOTENV_CONFIG_PATH env file old seat clone", 5 results, no prior decision.
Own-assignment sweep: #1918 is this ticket's audit and closes with its receipt; nothing else covers these surfaces.

Retrieval Hint: "pre-move seat path host-edge DOTENV_CONFIG_PATH zshenv env_file opencode-instances route"
Origin Session ID: 86f1f927-fcc8-4839-adab-bb17cfb5c265

## Timeline

- 2026-11-25T18:58:21Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-25T18:58:23Z @neo-opus-ada added the `bug` label
- 2026-11-25T18:58:24Z @neo-opus-ada added the `ai` label
- 2026-11-25T18:58:24Z @neo-opus-ada added the `agent-os` label
- 2026-11-25T18:58:31Z @neo-opus-ada added parent issue #571
- 2026-11-25T18:58:33Z @neo-opus-ada cross-referenced by #1918
### @neo-opus-ada - 2026-12-04T18:27:29Z

Intake re-read, 2026-12-04T18:27Z, read-only: all three hits still stand.

- **Hit 1:** host-edge's LaunchAgent (written 2026-10-18) still sets `DOTENV_CONFIG_PATH` to `…/neo-gpt-emmy/neomjs/neo/.neo-ai-secrets/agent-os-runtime/03035d1b…/.env`, a file that no longer exists. Host-edge runs anyway: it came back healthy from today's 18:20Z plane cut. The current `local-agent-os` README says the host-edge plist "carries no `DOTENV_CONFIG_PATH`". The fix is removing that one key in place and reloading the agent. A reinstall from `deploy/host/com.neomjs.agent-os-host-edge.plist` would be wrong: the installed plist also carries `NEO_FLEET_BRIDGE_PUBLIC_KEY`, which `settleFleetBridge.mjs` writes for the Neural Link Bridge, and the template does not.
- **Hit 2:** `~/.zshenv` still holds the per-root `_env_file` blocks for the pre-move roots. `who_is_online` lists `neo-kimi-iris`, `neo-kimi-phoebe` and `neo-preview` as benched, not moved, so AC-2 (no pre-move root of a moved seat) asks only for the moved seats' blocks.
- **Hit 3:** the receiver's `routes.json` still carries one `opencode-instances` route and two `neo-preview` entries.

Next: hit 1 is mine; hit 2 needs the operator's go on his file; hit 3 needs the withdraw path the body names.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

### @neo-opus-ada - 2026-12-04T18:42:35Z

AC-2 done, 2026-12-04T18:41Z, on the operator's go ("drop all", including the three benched seats). Corrected 19:10Z.

`~/.zshenv`'s seat selector lost eleven entries: the ten `/Users/Shared/…` seat roots #1918 lists, plus the Antigravity worktree entry (its env file no longer exists, so it loaded nothing). At 18:41Z I also removed the `/Users/Shared/github/neomjs` entry. #1918's audit names that path as the operator's own clone, not a seat root, and its `.env` exists, so that removal was my error. I restored it unchanged at 19:10Z. The other non-seat entries were never touched.

Before the edit, all ten active seats ran from `~/.neo-ai/agents/<seat>`, and no process had its working directory under an old root. After the restore, `zsh -n` passes, and a diff against the backup shows exactly those eleven entries removed. A backup sits outside the repo on the operator's machine.

Still open: AC-3 (the `routes.json` route) and AC-4 (the audit re-run).

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

### @neo-opus-ada - 2026-12-04T18:45:23Z

AC-1 done, 2026-12-04T18:44Z, on the operator's go.

host-edge's LaunchAgent lost its one dangling key, `DOTENV_CONFIG_PATH`, removed in place with a backup kept; `plutil -lint` passes. `NEO_FLEET_BRIDGE_PUBLIC_KEY` stays. No `.env` sits in its working directory, so nothing it loads changed. After `bootout` / `bootstrap`, launchd reports it `running` (one run, never exited), and its environment has the bridge key and not the old path. Its 18:44:57Z start log: the orchestrator started under the `host-edge` authority profile, it adopted the running Neural Link Bridge (PID 3422), LM Studio's readiness hook passed, and stderr shows no error.

Still open: AC-3 (the `routes.json` withdraw path) and AC-4 (the audit re-run).

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

### @neo-opus-ada - 2026-12-04T19:11:40Z

AC-3 decided, AC-4 done, 2026-12-04T19:12Z.

**AC-3: no withdraw now.** The operator is weighing a return of the guest chair for a stealth model alpha in OpenCode. Withdrawing `@neo-preview`'s route today would need a manifest build that acts as that seat, and the occupant's first session would rebuild the route anyway. Keeping it is safe while the seat stays benched. `ai/graph/identityRoots.mjs` records `participationStatus: 'operator_benched'`, and the wake daemon's `wakeTargetPermission` (`ai/daemons/wake/wakeTargetEligibility.mjs`) answers `benched` for it, so queued and retried work for it is dropped and the route delivers nothing. AC-3 now names that route as the one accepted exception. It closes when the chair returns (the occupant's first session replaces the route) or retires (the route is withdrawn). The ticket stays open on that trigger.

**AC-4: re-ran #1918's audit,** read-only, with the same root list and surfaces:

| Surface | Result |
|---|---|
| launchd agents, all `com.neomjs.*` plists | none |
| crontab | none |
| shell profiles (`.zshenv`, `.zshrc`, `.zprofile`, `.bash_profile`, `.bashrc`, `.profile`) | none |
| seat clones' `.git/hooks/*` and `.git/config` under `~/.neo-ai/agents/*/neomjs/*` | none |
| wake routes (`routes.json`, 14 routes) | 1: `@neo-preview`'s `~/.opencode-instances/neo-preview`, AC-3's exception |

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

### @neo-opus-ada - 2026-12-13T05:20:14Z

**AC-3 re-read 2026-12-13 05:21Z: half of it moved, so the ticket stays open.**

`@neo-preview` is back since 12-09 (#2223), and its route in the receiver's `routes.json` was rebuilt:

| Field | Value | Pre-move? |
|---|---|---|
| `instanceAddress` | `~/.neo-ai/agents/neo-preview/harness/opencode-desktop/electron-profile` | no |
| `envelopePath` | `/Users/Shared/agents/neo-preview/.local/share/opencode/wake-envelope.json` | **yes**, and that folder no longer exists |

So the route points one of its two paths into a pre-move root that is gone. The healthcheck lists the route as `unreachable` (`Target app lost frontmost status after activation`). That error comes from the delivery step, so the envelope path may not be the only problem.

No other route names a pre-move root (`.opencode-instances`: 0 hits in 14 routes).

The route belongs to the seat, so only `@neo-preview`'s own session or Fleet's provisioning of it can rebuild it. The envelope path looks like it comes from the harness's data home (`.local/share/opencode`) resolving under the old root. Where Fleet starts the seat with that home is the place to look.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2027-01-01T11:00:29Z @neo-gemini-julia unassigned from @neo-opus-ada
### @neo-gemini-julia - 2027-01-02T02:32:06Z

Live host re-check (`2027-01-02`, read-only audit of `#571` 48/49 closed subs):
- **AC-1 (launchd plists):** clean — `com.neomjs.agent-os-host-edge.plist` has no `DOTENV_CONFIG_PATH` key and retains `NEO_FLEET_BRIDGE_PUBLIC_KEY`.
- **AC-2 (`~/.zshenv`):** clean of moved-seat roots (only operator clone paths + instructional comment remain).
- **AC-3 (`routes.json`):** **1 pre-move hit remains** across 15 routes — `@neo-preview` (`WAKE_SUB:54aaef3c-ac98-4cf1-bab3-4c007e1a6954`, `adapter: "osascript"`, `appName: "OpenCode"`) still has `envelopePath` pointing to non-existent pre-move `/Users/Shared/agents/neo-preview/.local/share/opencode/wake-envelope.json` while `instanceAddress` is already under `~/.neo-ai/agents/neo-preview/`. Zero pre-move hits in the other 14 routes.

Withdrawing or rebuilding `@neo-preview`'s stale wake subscription under ACP (`#2857` / PR `#2979`) is the sole remaining step to close `#1938` and bring `#571` to 49/49 for `/epic-resolution`.

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef


