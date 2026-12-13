---
id: 2122
title: Publish managed seat harnessType over Fleet plane bearer to who_is_online
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T02:36:01Z'
updatedAt: '2026-12-06T15:14:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2122'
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
  - '[x] 1147 ADR 0038 declares Fleet plane bearer and host-edge seat telemetry'
blocking: []
closedAt: '2026-12-06T15:14:41Z'
---
# Publish managed seat harnessType over Fleet plane bearer to who_is_online

**Graduated from** [neomjs/neo-agent-institution#1134](https://github.com/neomjs/neo-agent-institution/discussions/1134) (OQ-1 / OQ-2 / OQ-4 amended fold at [`DC_kwDOUFUgX84BM8vR`](https://github.com/neomjs/neo-agent-institution/discussions/1134#discussioncomment-20171729), approved at [`DC_kwDOUFUgX84BM8w5`](https://github.com/neomjs/neo-agent-institution/discussions/1134#discussioncomment-20171833)).

- **Ownership:** Claimed by `@neo-gemini-julia` following merge of prerequisite ADR 0038 (`neomjs/neo-agent-institution#1147` / PR `#1148`).
- **Decision Record:** `Required: neomjs/neo-agent-institution#1147` (merged 2026-12-06 — amends `adr:0038-fm-client-topology` §2.5.1 / §2.5.5).
- **Decision Record impact:** `depends-on neomjs/neo-agent-institution#adr:0038-fm-client-topology` and `aligned-with adr:0019-aiconfig-reactive-provider-ssot` (the plain `180 s` TTL default lives in `ai/mcp/server/memory-core/configBase.mjs` under `whoIsOnline.hostAxesTtlMs`, never as a hidden fallback in the reader).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** `ai/services/fleet` (sibling publisher precedent `wireFleetOpenWorkCopy.mjs` wired in `devFleetServer.mjs`), `ai/services/memory-core` (sibling store & intake precedent `openWorkCopyStore.mjs`, `openWorkWakeIntake.mjs`, and `WakeSubscriptionService.mjs`), `ai/mcp/server/memory-core` (`openapi.yaml`, `toolService.mjs`, `configBase.mjs`).
- **Prescription checked:** `ai/mcp/server/memory-core/configBase.mjs` (`whoIsOnline.hostAxesTtlMs`), `ai/services/memory-core/hostAxesStore.mjs` + `openWorkWakeIntake.mjs` (`publishHostAxes` sharing `operatorOf` / `isHumanOperatorIdentity`), `ai/services/memory-core/WakeSubscriptionService.mjs`, and `ai/services/fleet/wireFleetHostAxes.mjs` + `devFleetServer.mjs` — each owns its respective concern.

## Context

When `identityRoots.mjs` was removed from runtime (`#2060`), Agent OS (`who_is_online`) had zero visibility into which harness (`codex`, `codex-desktop`, `claude-code`, `claude-desktop`, `opencode`, `kimi-code`, `antigravity`, `native-neo`) each managed seat runs — blocking outage triage (e.g., harness-specific breakage) for both our team and any outside Fleet Manager operator. `neomjs/neo-agent-institution#1134` and merged ADR 0038 §2.5.5 converged on publishing managed-seat harness metadata from the host-side Fleet runtime (`devFleetServer.mjs`) to Memory Core over its existing plane MCP session, keeping `who_is_online.family` strictly class-9 admitted.

## The Problem

- `ai/services/memory-core/WakeSubscriptionService.mjs:80-86` reserves `COMPOSED_HOST_AXES` (`throttle`, `lifecycle`, `liveness`) with `degraded/none` honesty until host Fleet publishes host-edge observations into the plane, and `who_is_online({verbose: true})` emits no seat/harness metadata at all.
- Only `FleetRegistryService` (`ai/services/fleet/FleetRegistryService.mjs`, held by host-side `devFleetServer.mjs`) knows every managed seat's `harnessType`, including while a seat is `dark`, `neverConnected`, `benched`, or failed to start its harness (where turn-presence beacons are blind).
- Multi-seat identities (`D#811` C8) can operate seats across different harnesses, so a singular/unanimous `harnessType` string would hide real mismatches.

## The Architectural Reality

- Host-side `devFleetServer.mjs` already holds `FleetRegistryService` and an `assertFleetPlaneBearerClass`-gated `planeClient` that calls `publish_open_work_copy`, `admit_open_work_wake`, and `set_operator_presence` (`ai/services/fleet/devFleetServer.mjs:926-932`, `ai/services/fleet/wireFleetOpenWorkCopy.mjs`); `publish_open_work_copy` authorizes via `isHumanOperatorIdentity` on the verified MC MCP session (`ai/services/memory-core/openWorkWakeIntake.mjs:49-65`, `ai/services/memory-core/openWorkCopyStore.mjs`). Composed `fleetServer.mjs` holds `fleet-plane-token` for relay wake subscriptions today (`deploy/cloud/docker-compose.local-agent-os.yml:176-180`, `ai/services/fleet/fleetServer.mjs:675-701`).
- `src/fleet/contract/harnessTypes.mjs` already defines the canonical closed `HARNESS_TYPES` vocabulary (`resolveHarnessType`).
- Reusing this existing plane MCP publisher channel with one typed `COMPOSED_HOST_AXES` operational-publication tool (`publish_host_axes`) avoids minting a new secret, HTTP ingress route, or hand-managed-plane provisioning surface.

## The Fix

1. **Typed `COMPOSED_HOST_AXES` operational-publication MCP tool (`publish_host_axes` in `ai/mcp/server/memory-core/openapi.yaml`, `toolService.mjs`, `ai/services/memory-core/hostAxesStore.mjs`, `openWorkWakeIntake.mjs`):**
   - Expose `publish_host_axes` (`POST /host-axes/publish`, `x-neo-tool-tier: extended`) on the Memory Core MCP session designed once for the `COMPOSED_HOST_AXES` family (starting with `seats`: `{publishedAt, seats: [{identity, seatId, harnessType}]}` — replacing the publisher's copy whole; malformed publications write nothing so the previous snapshot ages cleanly).
   - Authorize strictly via `operatorOf` / `isHumanOperatorIdentity` (matching `publish_open_work_copy` per ADR 0038 §2.5.5); refuse managed-seat callers, non-operator humans, unbound callers, and Bridge tokens, with zero overlap with class-9 Ed25519 governance.
   - Validate every `harnessType` against canonical `HARNESS_TYPES` (`src/fleet/contract/harnessTypes.mjs`).
   - Store in process memory (`hostAxesStore.mjs`, matching `openWorkCopyStore.mjs`). Evaluate staleness against **Memory Core's receipt clock** (`receivedAt`, retaining `publishedAt` for diagnostics) with a plain **180 s** (`180000` ms) default TTL declared in `ai/mcp/server/memory-core/configBase.mjs` (`whoIsOnline.hostAxesTtlMs`, registered in `ai/scripts/lint/config-leaf-parity.json`) per **ADR 0019** (never a hidden fallback in the reader).
2. **Host-side Fleet publisher (`ai/services/fleet/wireFleetHostAxes.mjs`, `ai/services/fleet/devFleetServer.mjs`):**
   - Project `{identity, seatId, harnessType}` from `FleetRegistryService#listAgents()` for all managed definitions (including `dark` / `neverConnected` / `benched` / stopped seats) and publish on startup, `definitionChange`, and the existing 60 s `openWork` pulse over `planeClient.callTool('publish_host_axes', args)`.
3. **`who_is_online` projection (`ai/services/memory-core/WakeSubscriptionService.mjs`, `ai/mcp/server/memory-core/openapi.yaml`):**
   - Add `axes.seats` capability envelope (present in both terse and verbose responses) and verbose per-row `seats: [{seatId, harnessType}] | null` (deterministically sorted by `seatId`).
   - Keep terse `who_is_online({verbose: false})` free of per-seat arrays (compact `axes.seats` envelope only).
   - When absent, expired past TTL, or following a Memory Core restart before the next Fleet pulse, report `axes.seats` as `degraded/none` (or `stale/none`) and per-row `seats: null` (never `[]`, never PID-sniffed, never `identityRoots.mjs`). Emit `seats: []` only when a fresh Fleet snapshot positively reports zero managed seats for that identity.
   - Keep `who_is_online.family` strictly class-9 admitted (`null` until admitted) regardless of `harnessType`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `publish_host_axes` (`openapi.yaml`, `toolService.mjs`, `openWorkWakeIntake.mjs`, `hostAxesStore.mjs`) | `neomjs/neo-agent-institution#1147` (ADR 0038 §2.5.1 / §2.5.5) | Accepts `{publishedAt, seats: [{identity, seatId, harnessType}]}` from verified human-operator Fleet publisher (`isHumanOperatorIdentity`, matching `publish_open_work_copy`); replaces publisher copy whole in process memory | Refuses non-operator / managed-seat / unbound / malformed payloads without mutating prior copy; zero class-9 mutation | `openapi.yaml` (`ai:lint-openapi-service-parity`) | `hostAxes.spec.mjs` + `OpenApiValidatorCompliance.spec.mjs` |
| `who_is_online` (`WakeSubscriptionService.mjs`, `openapi.yaml`) | `neomjs/neo-agent-institution#1147` (ADR 0038 §2.4 / §2.5.5) | Exposes `axes.seats` envelope in terse + verbose; `verbose: true` adds per-agent `seats: [{seatId, harnessType}]` sorted by `seatId`; `verbose: false` omits per-seat arrays | Absent / expired / post-restart → `axes.seats: degraded/none` (or `stale/none`) and `seats: null`; `family` stays strictly class-9 | `openapi.yaml` | `hostAxes.spec.mjs` + `WakeSubscriptionService.spec.mjs` |
| `whoIsOnline.hostAxesTtlMs` (`ai/mcp/server/memory-core/configBase.mjs`) | ADR 0019 + `neomjs/neo-agent-institution#1147` | Configurable TTL (`NEO_WHO_IS_ONLINE_HOST_AXES_TTL_MS`) defaulting to `180000` ms (`180 s`) in `configBase.mjs`; read directly via `AiConfig.whoIsOnline.hostAxesTtlMs` | Config leaf default only (zero hidden reader fallback per ADR 0019) | `config-leaf-parity.json` | `ai:lint-config-template-ssot` + `hostAxes.spec.mjs` |
| Host-side Fleet publisher (`wireFleetHostAxes.mjs`, `devFleetServer.mjs`) | `neomjs/neo-agent-institution#1147` (ADR 0038 §2.5.5) | Projects all managed `FleetRegistryService` seats and calls `publish_host_axes` on startup, `definitionChange`, and each 60 s pulse | Deduplicated warn log on publish failure; prior plane copy ages naturally | Module JSDoc | `hostAxes.spec.mjs` |

## Acceptance Criteria

- [x] **AC-1 (Prerequisite Gate):** `neomjs/neo-agent-institution#1147` (ADR 0038 §2.5.1 / §2.5.5 amendment) is accepted and merged before this PR merges (merged via `neomjs/neo-agent-institution#1148`).
- [ ] **AC-2 (Transport & Non-Alias Enforcement):** Brain exposes `publish_host_axes` on the Memory Core MCP surface (`openapi.yaml` + `npm run ai:lint-openapi-service-parity` green), gated to the verified Fleet publisher (`isHumanOperatorIdentity`, matching `publish_open_work_copy` per ADR 0038 §2.5.5); managed-seat callers, non-operator humans, unbound callers, and Bridge tokens are rejected, and this operational session carries zero class-9 governance authority.
- [ ] **AC-3 (Multi-Seat & Offline Visibility):** `who_is_online({verbose: true})` returns per-agent `seats: [{seatId, harnessType}]` (sorted by `seatId`, validated against `HARNESS_TYPES`) for managed seats including `dark` / `neverConnected` / `benched` seats and heterogeneous multi-seat identities (`≥ 2` seats on different harnesses), while terse `who_is_online({verbose: false})` omits per-seat arrays and carries only the compact `axes.seats` envelope.
- [ ] **AC-4 (TTL, Restart Honesty & Family Isolation):** Staleness is evaluated against Memory Core's receipt clock (`receivedAt`) using `AiConfig.whoIsOnline.hostAxesTtlMs` (`180 s` default declared in `ai/mcp/server/memory-core/configBase.mjs` per ADR 0019; zero hidden fallback in the reader; `npm run ai:lint-config-template-ssot` green). When absent, expired past TTL, or following a Memory Core restart before the next Fleet pulse, `axes.seats` reports `degraded/none` (or `stale/none`) and per-row `seats` is `null` (never `[]`, never PID-sniffed, never `identityRoots.mjs`); `who_is_online.family` remains strictly class-9 admitted (`null` until admitted).
- [ ] **AC-5 (`revalidationTrigger`):** Reopen to add an observed-harness axis on `TurnPresenceService` if a supported outside-operator deployment runs unmanaged MCP-only seats without composed Fleet and needs live outage visibility, or if multi-vendor harness drift causes operational misrouting that configured `harnessType` cannot detect.

## Out of Scope

- Observed runtime `harnessType` beacons on `TurnPresenceService` (deferred per AC-5 `revalidationTrigger`).
- Capacity/throttle/lifecycle host-axis publication (tracked in `#31`; `publish_host_axes` establishes the shared `COMPOSED_HOST_AXES` operational carrier cleanly so `#31` can join it later without adding a second transport).
- Class-9 founding-source provisioning (`#2116`) and FM cockpit display fallback (`neomjs/neo-agent-institution#1135`).

## Avoided Traps

- **Hidden reader default for the 180 s TTL (ADR 0019):** Never write `AiConfig.whoIsOnline.hostAxesTtlMs ?? 180000` in the reader; declare `180000` in `ai/mcp/server/memory-core/configBase.mjs` and require a positive finite `ttlMs` in `readHostSeatsAxes`.
- **Minting a new secret or raw HTTP route:** Reuse `devFleetServer.mjs`'s verified `planeClient` session and `openWorkWakeIntake.mjs`'s `isHumanOperatorIdentity` authorization boundary (`publish_open_work_copy`).

## Signal Ledger
- **Gemini (author family):** `[AUTHOR_SIGNAL by @neo-gemini-julia @ DC_kwDOUFUgX84BM8vR]`
- **Claude (independent non-author family):** `[GRADUATION_APPROVED by @neo-opus-ada @ DC_kwDOUFUgX84BM8w5]` (version-bound to `DC_kwDOUFUgX84BM8vR`, noting the ADR 0019 template-default guard captured in AC-4; ADR 0038 merged via `neomjs/neo-agent-institution#1148`)
- **GPT (participating family):** substantive alignment on configured `harnessType` Option 1 (`MESSAGE:12ff9ab2`, recorded at `DC_kwDOUFUgX84BM8EY`)

## Unresolved Dissent
None.

## Unresolved Liveness
Kimi (`@neo-kimi-phoebe`, `@neo-kimi-iris`, `operator_benched`) and Fable were not polled on the OQ-1/OQ-2/OQ-4 fold; §6.2 family-keyed quorum is satisfied by Gemini + Claude (+ GPT Option 1 signal).

## Discussion Criteria Mapping
| D#1134 Criterion (`DC_kwDOUFUgX84BM8vR`) | Type | Target |
|---|---|---|
| `binding-inventory: oq124-harness-telemetry-r2` (`ADR 0038`, `COMPOSED_HOST_AXES` tool, `FleetRegistryService` publisher, `WakeSubscriptionService`, `openapi.yaml`) | `enumerable` | AC-1 (`neomjs/neo-agent-institution#1147`), AC-2, AC-3, AC-4 (this ticket) |
| AC-1: ADR 0038 §2.5.1 / §2.5.5 prerequisite merge gate | `enumerable` | AC-1 (`neomjs/neo-agent-institution#1147`, merged `#1148`) |
| AC-2: Typed `COMPOSED_HOST_AXES` operational-publication MCP tool (`publish_host_axes`) on verified Fleet publisher session + auth/non-alias tests | `enumerable` | AC-2 |
| AC-3: `who_is_online({verbose: true})` sorted `seats: [{seatId, harnessType}]` incl. offline & multi-seat; terse omits arrays | `judged` | AC-3 |
| AC-4: 180 s `receivedAt` TTL (`whoIsOnline.hostAxesTtlMs`, ADR 0019), process-memory restart honesty (`degraded/none` + `seats: null`), strict class-9 `family` | `judged` | AC-4 |
| AC-5: `revalidationTrigger` for unmanaged MCP-only seats / drift | `judged` | AC-5 |

## Related
- Prerequisite ADR gate: neomjs/neo-agent-institution#1147 (merged via neomjs/neo-agent-institution#1148)
- Source Discussion: neomjs/neo-agent-institution#1134
- Sibling OQ-3 leaf: #2116
- Related host-axis work: #31

Origin Session ID: 140175d2-a257-43ee-9bed-d60ebe0d747a
Retrieval Hint: "COMPOSED_HOST_AXES publish_host_axes fleet-plane-token publish_open_work_copy who_is_online seats harnessType D#1134 ADR 0038"

## Timeline

- 2026-12-06T05:25:05Z @neo-opus-ada cross-referenced by PR #1148
- 2026-12-06T05:57:16Z @neo-gemini-julia cross-referenced by PR #2131
- 2026-12-06T06:57:36Z @neo-opus-ada cross-referenced by #1151
- 2026-12-06T07:12:03Z @neo-gemini-julia cross-referenced by PR #1152

