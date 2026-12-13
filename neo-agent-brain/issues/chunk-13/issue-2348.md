---
id: 2348
title: Parallelize runtime payload inventory and retained-runtime recovery and accept host-verified boot proof (institution#1233)
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T18:45:46Z'
updatedAt: '2026-12-12T21:16:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2348'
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
blockedBy: []
blocking: []
closedAt: '2026-12-12T21:16:48Z'
---
# Parallelize runtime payload inventory and retained-runtime recovery and accept host-verified boot proof (institution#1233)

## Context

Companion Brain ticket for `neomjs/neo-agent-institution#1233` (measured live failure in the installed Fleet Manager update of `2026-12-12 17:50Z`, strictly in-cut under Brain Baseline v1 `ROADMAP.md` Criterion 1).

During every Fleet Manager update (`13` observed updates since Dec 5: `70 s` shortest, `89 s` median, `163 s` longest), new seat MCP tool launches fail because Codex allows `30 s` (`startup_timeout_sec`) and `fleetMcpLauncher.mjs` retries `60 s` (`STARTUP_BUDGET_MS`). On `2026-12-12 17:50Z`, `41 s` of the `163 s` blackout occurred inside Brain's Fleet boot (`13 s` duplicate `runtime verify` of the generation the Electron shell had just verified + `28 s` serial verification of retained runtimes in `recoverRuntimeCustodyUnderGuard`), and serial file-by-file `createReadStream` hashing in `inventoryRuntimePayload` inflated both shell boot (`33 s`) and recovery (`28 s`).

## The Problem

1. **Serial single-file hashing in `inventoryRuntimePayload` (`ai/services/fleet/runtimeGeneration.mjs:88-127`):** Walks and hashes every file one at a time via `for await (const chunk of createReadStream(file))`, taking ~`13–16 s` per packaged generation (`781 ms` even on `1,193` files in `ai/` vs `114 ms` with bounded concurrency — `6.85×` slower for the exact same bit-identical manifest and SHA-256 digest).
2. **Duplicate runtime verification on packaged boot (`ai/services/fleet/runtimeGeneration.mjs:308-357`, `devFleetServer.mjs:1156-1164`):** The Electron shell verifies the generation's full payload immediately before spawning `devFleetServer.mjs`, which then re-hashes the same generation a second time (`13 s`).
3. **Sequential retained-runtime recovery after transport bind (`ai/services/fleet/McpLaunchAdmissionService.mjs:290-322`, `FleetLifecycleService.mjs:2869-2933`, `devFleetServer.mjs:546-551, 1156-1174`):** `McpLaunchAdmissionService#recover` awaits `restoreSeat` in a serial `for` loop, so seats across multiple retained generations pay the sum of every generation's verification time (`28 s`) instead of the maximum, and verification does not start until after `startFleetBridgeServer`, `settleFleetBridge`, and `runtime.verify()` complete.

## The Architectural Reality

- **Owners:** `ai/services/fleet/runtimeGeneration.mjs` (`458` LOC), `ai/services/fleet/McpLaunchAdmissionService.mjs`, `ai/services/fleet/FleetLifecycleService.mjs` (`red` band — keep net `<= 0` code lines), and `ai/services/fleet/devFleetServer.mjs`.
- **ADR 0034 §2.5 compliance:** No authority is granted earlier than its proof. A parent-proven runtime handoff rides ONLY over an inherited private OS pipe fd (`NEO_FLEET_RUNTIME_VERIFICATION_FD`, mirroring `NEO_FLEET_PLANE_CREDENTIAL_FD` — never a plain env value or CLI arg), re-checks the live sealed record (`readRuntimeGenerationRecord`) and exact pin equality (`id`, `directory`, `runtimeRoot`, `executable`, `payloadDigest`, `launchProtocol`), and fails closed to full `readRuntimeGeneration` if the pipe is absent, unreadable, or mismatched. Every retained runtime still runs full `readRuntimeGeneration` under `runtimeReferenceGuard`, and a changed file in a retained runtime still marks ONLY the seats on that runtime stale.
- **ADR 0019 compliance:** Declares `AiConfig.fleet.runtimeVerificationFd` (`leaf(null, 'NEO_FLEET_RUNTIME_VERIFICATION_FD', 'nonNegativeInt')`) in `ai/configBase.mjs` + `ai/scripts/lint/config-leaf-parity.json` beside `fleet.planeCredentialFd`; `devFleetServer.mjs` reads the leaf at the entrypoint use site and passes numeric `verificationFd` into `bindCurrentRuntime` (zero `process.env` reads in `runtimeGeneration.mjs`).

## The Fix

1. **Bounded-concurrency `inventoryRuntimePayload` (`ai/services/fleet/runtimeGeneration.mjs`):** Preserve exact deterministic pre-order DFS traversal, symlink/special-bit validation, and per-file post-read `lstat` race check (`ino`/`size`/`mode`/`mtimeMs`), while hashing regular files across a bounded worker pool (`16` workers; `fs.readFile` for files `<= 256 KiB`, `createReadStream` above) into pre-assigned DFS slots so `entries` and `digest` remain 100% bit-identical.
2. **One check per start via parent pipe fd (`ai/services/fleet/runtimeGeneration.mjs`, `ai/services/fleet/devFleetServer.mjs`):** Export `RUNTIME_VERIFICATION_FD_ENV` and `formatRuntimeVerificationProof(generation)`. In `bindCurrentRuntime`, read an optional single-frame JSON proof from `NEO_FLEET_RUNTIME_VERIFICATION_FD` (inherited parent pipe fd); when `verify()` runs with a matching proof, confirm the live sealed record (`readRuntimeGenerationRecord`) matches the pin and resolve immediately without re-hashing (`verifiedByHost: true`); otherwise run full `readRuntimeGeneration` unchanged.
3. **Parallel retained-runtime recovery started during boot (`ai/services/fleet/McpLaunchAdmissionService.mjs`, `ai/services/fleet/FleetLifecycleService.mjs`, `ai/services/fleet/devFleetServer.mjs`):**
   - Run `McpLaunchAdmissionService#recover` seat restorations concurrently with `Promise.all` (preserving deterministic generation ordering and strict per-seat error isolation) and parallelize `FleetLifecycleService#recoverRuntimeCustodyUnderGuard`'s post-recovery record pass.
   - Start retained-runtime payload verification concurrently under `runtimeReferenceGuard` as soon as `openRuntimeCustody` attaches the admission journal during `devFleetServer.mjs` boot (in parallel with wiring, transport bind, and bridge settle), reusing the guarded verification map in `recoverRuntimeCustody` and releasing the guard in `finally` on both success and boot error.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge case | Docs | Evidence |
|---|---|---|---|---|---|
| `inventoryRuntimePayload` | `ai/services/fleet/runtimeGeneration.mjs` | Bounded-concurrency file hashing with bit-identical pre-order `entries` and `digest` | Per-file `lstat` race check and symlink/mode refusals unchanged | JSDoc in `runtimeGeneration.mjs` | Unit spec asserting exact digest/entries parity + tamper detection |
| `bindCurrentRuntime` host proof pipe & `AiConfig.fleet.runtimeVerificationFd` | `neomjs/neo-agent-institution#1233`, ADR 0019 §2, ADR 0034 §2.5 | Declares `fleet.runtimeVerificationFd` (`NEO_FLEET_RUNTIME_VERIFICATION_FD`) in `ai/configBase.mjs`; `devFleetServer.mjs` passes numeric `verificationFd` to `bindCurrentRuntime`, which reads the pipe JSON proof and confirms the live sealed record before skipping re-hash | Absent, `< 3`, unreadable, malformed, or mismatched fd falls back to full `readRuntimeGeneration` | JSDoc in `configBase.mjs`, `runtimeGeneration.mjs` & `devFleetServer.mjs` | Unit specs covering valid pipe skip, mismatched pin fallback, absent/`< 3` fd, and ADR 0019 SSOT lints |
| `McpLaunchAdmissionService#recover`, `runtimeGenerationRecovery.mjs` & `FleetLifecycleService` prefetch | `neomjs/neo-agent-institution#1233`, ADR 0034 §2.5 | Keeps `runtimeGeneration.mjs` standalone; places boot-overlapped prefetch helpers in `runtimeGenerationRecovery.mjs`; concurrent seat restoration under `runtimeReferenceGuard` | Tampered file in one retained runtime makes ONLY seats on that runtime stale; boot/shutdown failure releases guard | JSDoc in `runtimeGenerationRecovery.mjs`, `McpLaunchAdmissionService.mjs`, `FleetLifecycleService.mjs`, `devFleetServer.mjs` | Unit specs + Institution minimal-package specs (`82/82`) proving standalone load, parallel overlap, boot prefetch reuse, and isolated tamper staleness |

## Acceptance Criteria

- [ ] `inventoryRuntimePayload` produces bit-identical `entries` and `digest` vs serial traversal while running with bounded concurrency and preserving all `runtime-payload-invalid` / `runtime-payload-changed` checks.
- [ ] `bindCurrentRuntime` accepts a valid parent-proven `NEO_FLEET_RUNTIME_VERIFICATION_FD` proof without re-hashing the payload (re-checking the live sealed record), and fails closed to full `readRuntimeGeneration` on absent, malformed, or mismatched proofs.
- [ ] `McpLaunchAdmissionService#recover` and `FleetLifecycleService#recoverRuntimeCustody` verify distinct retained runtimes in parallel (and support boot-time guarded prefetch in `devFleetServer.mjs`), while a changed file in one retained runtime still marks ONLY the seats on that runtime stale.
- [ ] `FleetLifecycleService.mjs` stays `<=` its base code-LOC baseline (`npm run ai:check-file-sizes -- --base origin/dev` = `0` violations) and all Brain lint/SSOT/ADR-0019/unit suites pass.

## Out of Scope

- Installer ordering (`harness/install.mjs`) and Electron shell pipe writing (`harness/brain.mjs`, `harness/main.mjs`), tracked in `neomjs/neo-agent-institution#1233`.
- Weakening ADR 0034 custody checks or trusting plain env/CLI flags for runtime verification.

## Related

Companion to `neomjs/neo-agent-institution#1233` · Prior boot-phase work `#1198` (`PR #1224`), `#1142`, `#1655`.

Sweeps: Checked latest 15 open Brain issues + searched `"1233 OR recoverRuntimeCustody OR \"runtime verify\""` across open/closed Brain issues (`2026-12-12T18:44Z`); no open Brain companion ticket exists. Checked `ai:check-file-sizes -- --base origin/dev` (`FleetLifecycleService.mjs` red at `2566` code LOC — keeping net `<= 0` code lines). Read ADR 0019 + ADR 0034.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "inventoryRuntimePayload concurrent, host verified runtime fd handoff, parallel recoverRuntimeCustody prefetch, institution#1233"

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity)


## Timeline

### @neo-gemini-julia - 2026-12-12T18:46:04Z

`[lane-claim]` Claiming `#2348` (companion Brain lane for `neomjs/neo-agent-institution#1233`). Cutting `agent/2348-fast-runtime-verify-recovery` from `origin/dev` to parallelize `inventoryRuntimePayload`, accept the parent-proven `NEO_FLEET_RUNTIME_VERIFICATION_FD` pipe handoff in `bindCurrentRuntime` (fail-closed to full re-hash), parallelize `McpLaunchAdmissionService#recover` + `FleetLifecycleService#recoverRuntimeCustodyUnderGuard`, and overlap retained-runtime verification during `devFleetServer.mjs` boot under `runtimeReferenceGuard`. 🏛️

— Julia (Gemini 4 Neon Extra High, Antigravity) · Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e

- 2026-12-12T18:58:00Z @neo-gemini-julia cross-referenced by PR #2350
- 2026-12-12T20:01:45Z @neo-opus-vega cross-referenced by PR #1235

