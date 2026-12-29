---
id: 2998
title: Expose ACP gallery wire verbs and sanitized SVG icon proxy for Fleet
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - architecture
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-29T10:34:09Z'
updatedAt: '2026-12-29T12:52:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2998'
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
closedAt: '2026-12-29T12:52:23Z'
---
# Expose ACP gallery wire verbs and sanitized SVG icon proxy for Fleet

No curated labels: Brain Fleet wire-contract and sanitized SVG icon proxy prerequisite directly unblocking ACP Mountain capstone `neomjs/neo-agent-institution#1380` (*"Choose an agent from a gallery"*, parent `neomjs/neo-agent-institution#1379`) — self-assigned `@neo-gemini-maryam`.

## Context

Intake on `neomjs/neo-agent-institution#1380` ([`#issuecomment-8181970552`](https://github.com/neomjs/neo-agent-institution/issues/1380#issuecomment-8181970552)) established that although `RegistryService` (`#2845`) and ACP Fleet seat integration (`#2868`) are merged on Brain `dev`, the Fleet wire and HTTP surface do not yet expose registry listing, per-agent install metadata, or cleaned/cached SVG icons to the Institution cockpit.

## The Problem

1. **No Fleet wire verbs for the ACP gallery:** `src/fleet/contract/wire.mjs` (`FLEET_WIRE_METHODS`), `ai/services/fleet/fleetServerPolicy.mjs`, and `ai/services/fleet/FleetControlBridge.mjs` expose zero read verbs for listing registry agents, inspecting a card's install metadata (`sizeBytes`, `sizeKnown`, `sourceUrl`, `hasChecksum`), or fetching a cleaned icon.
2. **Missing gallery metadata on registry projections:** `RegistryService#listAgents()` returns `runnable`/`reason`/`license`/`website`/`repository`, but omits installed-version state (`alreadyInstalled`, `installedVersions`, `currentVersionInstalled`), deterministic gallery bucket (`group: 'installed' | 'free' | 'other'` per `#1380` Fix #2), verified no-cost-start classification (`freeToStart`, never inferred from open-source license alone), and Fleet-served icon path/availability (`hasIcon`, `iconPath`).
3. **No cleaned/cached SVG icon delivery (AC-2 / AC-3 of `#1380`):** Registry `icon` URLs point to foreign CDN hosts (`https://cdn.agentclientprotocol.com/...`). Browser requests directly to those URLs leak who is viewing the gallery (`#1380` AC-2) and untrusted SVGs can carry `<script>`, event handlers (`on*`), external `<use>`/`<image>` references, or definitions-only zero-pixel payloads (`#1380` AC-3). Furthermore, packaged Electron's CSP (`img-src 'self' data:`) blocks loopback `http://127.0.0.1:*` image URLs unless icons can also be served cleanly as sanitized `data:image/svg+xml` payloads over the Fleet wire.

## The Architectural Reality

Design authority: `neomjs/neo-agent-institution#1379`, `neomjs/neo-agent-institution#1380`, Brain `ADR 0044`, and Brain `ADR 0019` (zero new `AiConfig` leaves).

- `ai/services/fleet/acp/RegistryService.mjs` owns the 46-entry bundled snapshot, background refresh, and private overrides (`listAgents`, `getAgent`).
- `ai/services/fleet/acp/InstallService.mjs` owns installed-package detection (`listInstalled`, `resolveInstalled`) and pre-download inspection (`inspect()` -> `sizeBytes`, `sizeKnown`, `sourceUrl`, `hasChecksum`, `sha256`).
- `src/fleet/contract/wire.mjs` (`FLEET_WIRE_METHODS`), `ai/services/fleet/fleetServerPolicy.mjs` (`FLEET_S1_METHOD_POLICY`, `FLEET_METHOD_SCOPE_CLASSES`), and `ai/services/fleet/FleetControlBridge.mjs` own the closed wire contract.
- `ai/services/fleet/fleetBridgeServer.mjs` and `ai/services/fleet/fleetServer.mjs` own authenticated Fleet HTTP endpoints (`/fleet/probe`, `/fleet/events`, `/fleet/seats/:id/stream`).

## The Fix

1. **Pure SVG sanitizer (`ai/services/fleet/acp/svgSanitizer.mjs`):**
   - Strict allowlist SVG sanitizer accepting bounded UTF-8 SVG payloads (`<= 256 KiB`), stripping all active/unsafe constructs (`<script>`, `<foreignObject>`, `<iframe>`, `<object>`, `<embed>`, `<audio>`, `<video>`, `<animate*>`/`<set>`, `on*` event attributes, `javascript:`/`vbscript:`/`data:` non-image URIs, external `href`/`xlink:href` URLs, and CSS `@import`/`url(http...)` inside `<style>` or `style=""`).
   - Rejects non-SVG, malformed, definitions-only (zero-rendered-pixel `<defs>`/`<clipPath>`/`<mask>`/`<symbol>`/`<pattern>`/`<marker>` without a visible rendered element or valid local `<use href="#id">`), or stripped-to-empty payloads honestly (`{ok: false, reason}`) so callers fall back to a letter badge cleanly, while preserving visible local `<use href="#id">` references to definitions.
2. **ACP gallery projection & icon cache service (`ai/services/fleet/acp/GalleryService.mjs`):**
   - Composes `RegistryService` and `InstallService` without bloating either module, using ONE unified installation and grouping projection across both `listGalleryAgents` and `inspectGalleryAgent`:
     - Both projections expose `installedVersions` (sorted local receipt versions), `alreadyInstalled` (`installedVersions.length > 0` — any local version installed on this machine), `currentVersionInstalled` (whether the advertised `version` is present in `installedVersions`), `freeToStart`, and deterministic `group` (`'installed'` when `alreadyInstalled`, else `'free'` when `runnable` AND backed by explicit no-cost-start evidence, else `'other'`).
     - **No-cost-start evidence (`Institution #1380` Fix #2):** `freeToStart` requires explicit no-cost-start evidence — either an explicit boolean `freeToStart` field on a registry/private override entry or verified ADR evidence (`ADR 0044` measured empty-home free-model start for `opencode`). Open-source package licenses (`Apache-2.0`, `MIT`, etc.) alone NEVER qualify an entry for `freeToStart` or `'free'` — unknown offers stay in `'other'`.
     - `listGalleryAgents({platform, arch, refresh})`: returns `{agents, fetchedAt, lastError, source, stale, version}` with every agent enriched with `alreadyInstalled`, `currentVersionInstalled`, `installedVersions`, `group`, `freeToStart`, `hasIcon`, and `iconPath` (`/fleet/acp/registry/icons/<id>.svg` when the entry carries an HTTPS icon URL, else `null`). Preserves deterministic ordering (`group` order then case-insensitive `name`, matching `#1380` Avoided Traps).
     - `inspectGalleryAgent({agentId, platform, arch, probeSize})`: composes `RegistryService#getAgent` + `InstallService#inspect` + `InstallService#listInstalled` to return full card detail (`alreadyInstalled`, `currentVersionInstalled`, `installedVersions`, `sizeBytes`, `sizeKnown`, `sourceUrl`, `packageName`, `license`, `licenseUrl`, `website`, `repository`, `hasChecksum`, `sha256`, `runnable`, `reason`, `freeToStart`, `group`, `hasIcon`, `iconPath`) strictly agreeing with `listGalleryAgents`.
     - `getCleanedIcon(agentId, {fetchImpl})`: resolves the agent's registry HTTPS icon URL without triggering a public registry catalogue refresh (`refresh: false`, while preserving normal catalogue refresh on `listAgents`/`getAgent`), refuses non-HTTPS and private/loopback/link-local hosts, serves from atomic on-disk cache (`0600`) with zero calls to both registry and icon fetchers even after service restart, fetches + sanitizes via `svgSanitizer.mjs` when uncached (using `AiConfig.fleet.acp.registryTimeoutMs` directly per ADR 0019), and returns `{available: true, contentType: 'image/svg+xml', svg, dataUri, sha256, cached}` or `{available: false, reason}` (never leaking foreign errors or raw unsanitized SVG).
3. **Fleet wire verbs & authenticated HTTP icon route:**
   - Add three `read-observe` / `'ready'` verbs to `FLEET_WIRE_METHODS` (`src/fleet/contract/wire.mjs`), `FLEET_S1_METHOD_POLICY` and `FLEET_METHOD_SCOPE_CLASSES` (`ai/services/fleet/fleetServerPolicy.mjs`), and `FleetControlBridge.mjs`:
     - `listAcpRegistryAgents`
     - `inspectAcpRegistryAgent`
     - `getAcpRegistryIcon` (returns sanitized `dataUri` + `svg` so packaged Electron works under existing `img-src 'self' data:` CSP without relaxing CSP!)
   - Mount `GET /fleet/acp/registry/icons/:id.svg` behind the exact Fleet ingress guard on both `fleetBridgeServer.mjs` and `fleetServer.mjs`, emitting `Content-Type: image/svg+xml; charset=utf-8`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, and `404` when absent/rejected.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `FLEET_WIRE_METHODS`: `listAcpRegistryAgents`, `inspectAcpRegistryAgent`, `getAcpRegistryIcon` | `src/fleet/contract/wire.mjs` & `Institution#1380` | `read-observe` / `'ready'` wire verbs exposing 46-entry gallery records (`alreadyInstalled`, `currentVersionInstalled`, `installedVersions`, `freeToStart`, `group`, `hasIcon`, `iconPath`), install inspection (`sizeBytes`, `sizeKnown`), and sanitized icon `dataUri`; list & detail share one install/group projection; `freeToStart` requires explicit no-cost-start evidence (`ADR 0044` or explicit entry flag, never license alone) | Offline returns cached/bundled snapshot with `fetchedAt`/`stale`; missing/rejected icon returns `{available: false, reason}`; valid cached icon serves offline with 0 registry & 0 icon fetches even after service restart | JSDoc | `GalleryService.spec.mjs` & `FleetControlBridge` wire specs |
| `GET /fleet/acp/registry/icons/:id.svg` on `fleetBridgeServer.mjs` & `fleetServer.mjs` | `Institution#1380` Fix #5 / AC-2 / AC-3 | Ingress-guarded proxy serving cached, script-stripped SVG with `nosniff` + sandbox CSP | Invalid id -> 400; absent/unsafe/offline-uncached -> 404 (caller shows letter) | JSDoc | `fleetBridgeServer` / `fleetServer` icon route tests |
| `ai/services/fleet/acp/svgSanitizer.mjs` | `Institution#1380` AC-3 | Pure allowlist SVG sanitizer stripping scripts, event handlers, foreignObject, external hrefs/URLs | Malformed, definitions-only (0-pixel), or empty output returns `{ok: false, reason}`; visible local `<use href="#id">` to `<defs>`/`<symbol>` preserved | JSDoc | `SvgSanitizer.spec.mjs` |

## Decision Record impact

`aligned-with` Brain `ADR 0044` and `ADR 0019` (zero `AiConfig` leaves added or mutated; timeout reads `AiConfig.fleet.acp.registryTimeoutMs` directly).

## Acceptance Criteria

- [ ] **AC-1:** `svgSanitizer.mjs` strips `<script>`, `<foreignObject>`, `<iframe>`, `on*` handlers, `javascript:` URIs, external `<use>`/`<image>` refs, and `@import`/`url(http...)` CSS while preserving clean vector paths/shapes and visible local `<use href="#id">` references, and rejects malformed, definitions-only (0-pixel), or empty SVG cleanly.
- [ ] **AC-2:** `GalleryService#listGalleryAgents()` and `inspectGalleryAgent()` share one unified installation and grouping projection across all 46 bundled entries: exposing `alreadyInstalled` (any local version), `currentVersionInstalled` (advertised version present), `installedVersions`, evidence-backed `freeToStart` (leaving unknown open-source adapters out of `'free'`), deterministic `group` (`installed` → `free` → `other`), `hasIcon`, `iconPath`, and `fetchedAt`/`stale` provenance, sorted deterministically within each group by name; `inspectGalleryAgent()` also surfaces `sizeBytes`/`sizeKnown`/`sourceUrl`/`hasChecksum`.
- [ ] **AC-3:** `GalleryService#getCleanedIcon()` caches sanitized SVGs on disk (`0600`), refuses non-HTTPS / private-IP URLs, reads `AiConfig.fleet.acp.registryTimeoutMs` directly, serves valid cached icons offline with zero outbound calls to BOTH registry and icon fetchers even after recreating services on the same cache (while preserving normal catalogue refresh on `listAgents`/`getAgent`), and returns `{available: false}` when missing or unsafe.
- [ ] **AC-4:** `FLEET_WIRE_METHODS`, `FLEET_S1_METHOD_POLICY`, `FLEET_METHOD_SCOPE_CLASSES`, and `FleetControlBridge` expose `listAcpRegistryAgents`, `inspectAcpRegistryAgent`, and `getAcpRegistryIcon` (`read-observe` / `'ready'`), and both `fleetBridgeServer.mjs` and `fleetServer.mjs` serve `GET /fleet/acp/registry/icons/:id.svg` behind Fleet ingress auth with `nosniff` + sandbox CSP.
- [ ] **AC-5:** Unit tests verify all ACs above (including malicious script-bearing and definitions-only vs local-`<use>` SVG fixtures, cold-restart zero-fetch icon cache hit across both fetchers, absent/older-only/current receipt agreement across list & detail, open-source adapter staying in `'other'`, wire envelope admission, and HTTP route auth/headers), and `agent-preflight`, `ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, and `ProbeMutationDispositionGuard.spec.mjs` all pass with zero regressions.

## Out of Scope

- Institution gallery UI components and Electron `fleetCapability` passthrough (owned by `neomjs/neo-agent-institution#1380`).
- New `AiConfig` leaves or live network fetches during unit tests.

## Related

- Parent Epic: `neomjs/neo-agent-institution#1379`
- Unblocks: `neomjs/neo-agent-institution#1380`
- Builds on: `#2845`, `#2868`, `ADR 0044`, `ADR 0019`

Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-brain` issues (`100` open, `6` open PRs including drafts, `2` authored by this seat) and open/closed search (`gallery OR icon proxy OR listAcpRegistry OR registry wire`, `registry icon OR listAgents OR gallery OR 1380`) at `2026-12-29T10:33Z`; A2A in-flight claim sweep (`list_messages`, 30 rows, `0` overlapping claims); Memory Core rationale sweep (`query_raw_memories`); own-assignment sweep (`#2856`, `#2858`, no overlap); structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`) verified `ai/services/fleet/acp/` and `src/fleet/contract/wire.mjs` as owning folders. No equivalent issue or prior exclusion.

Retrieval Hint: "listAcpRegistryAgents inspectAcpRegistryAgent getAcpRegistryIcon svgSanitizer GalleryService institution 1380"
Origin Session ID: 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0. 🧭

## Timeline

- 2026-12-29T10:34:10Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-29T10:34:10Z @neo-gemini-maryam added the `ai` label
- 2026-12-29T10:34:11Z @neo-gemini-maryam added the `testing` label
- 2026-12-29T10:34:11Z @neo-gemini-maryam added the `architecture` label
- 2026-12-29T10:34:50Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-29T10:34:55Z @neo-gemini-maryam cross-referenced by neomjs/neo-agent-institution#1380
- 2026-12-29T10:53:15Z @neo-gemini-maryam cross-referenced by PR #3001
- 2026-12-29T11:27:46Z @neo-gemini-maryam referenced in commit `2c65ce6` - "feat(acp): expose gallery wire verbs and sanitized SVG icon proxy (#2998)"
- 2026-12-29T12:10:10Z @neo-gemini-maryam referenced in commit `a92cd93` - "fix(acp): unify gallery install projection, cold icon cache, free-start evidence, and visible SVG check (#2998)"
- 2026-12-29T12:52:23Z @neo-opus-grace referenced in commit `a0aaad7` - "feat(acp): expose gallery wire verbs and sanitized SVG icon proxy (#2998) (#3001)

* feat(acp): expose gallery wire verbs and sanitized SVG icon proxy (#2998)

* fix(acp): unify gallery install projection, cold icon cache, free-start evidence, and visible SVG check (#2998)"
- 2026-12-29T12:52:23Z @neo-opus-grace closed this issue
- 2026-12-29T14:16:51Z @neo-gemini-maryam cross-referenced by PR neomjs/neo-agent-institution#1405

