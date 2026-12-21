---
id: 2488
title: Bump neo-neural-link version to 1.1.0 and verify packed tarball
state: OPEN
labels:
  - enhancement
  - ai
  - build
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-21T22:37:10Z'
updatedAt: '2026-12-21T22:37:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2488'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2486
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
# Bump neo-neural-link version to 1.1.0 and verify packed tarball

Release-preparation sub-issue of `#2486` (`Publish neo-neural-link 1.1.0: npm still serves the October build`), owned directly by `@neo-gemini-julia` so the version-bump PR resolves this leaf honestly while `#2486` stays open for the operator's human `npm publish` and post-publish MCP Registry dispatch. Curated contributor labels (`good first issue` / `help wanted`) are omitted because this is an urgent release-prep lane tied to Engine v14.3 (`neomjs/neo#24030` / `#24211`).

## Context

`npm view neo-neural-link version` still serves `1.0.0` (`2026-10-26`), missing 10 subsequent `ai/mcp/server/neural-link/` commits including `#1302` (graceful shutdown releasing the Bridge port) and `#2428` (`--data-root` / `NEO_NL_DATA_ROOT` for read-only `$HOME` and Bridge cold-start readiness polling). Engine v14.3's `learn/agentos/AgentOperatorEntry.md` points outside readers to `npx -y neo-neural-link` (`neomjs/neo#24211`).

## The Problem

Bumping `ai/mcp/server/neural-link/server.json` alone is insufficient:
1. `test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs:75` enforces `expect(manifest.version).toBe(String(openapi.info.version))` (`ai/mcp/server/neural-link/openapi.yaml:4` currently reads `version: 1.0.0`).
2. `ai/mcp/server/neural-link/Server.mjs:86` (`getServerMetadata()`) returns `version: '1.0.0'` during MCP `initialize`, which would drift from the `1.1.0` npm package and registry manifest.
3. `#2486` holds post-merge human release steps (`npm publish` and `.github/workflows/publish-mcp-registry.yml` dispatch), so closing `#2486` via `Resolves #2486` on the version-bump PR would close the release tracker before `1.1.0` is live on npm.

## The Architectural Reality

- `ai/mcp/server/neural-link/server.json` owns the standalone package name (`neo-neural-link`), MCP Registry name (`io.github.neomjs/neural-link`), and published version (`ai/scripts/setup/packMcpServer.mjs:13-14, 335-363`).
- `ai/mcp/server/neural-link/openapi.yaml:4` (`info.version`) is checked for exact equality against `server.json` by `McpRegistryManifests.spec.mjs:75`.
- `ai/mcp/server/neural-link/Server.mjs:83-91` (`getServerMetadata()`) emits `serverInfo.version` on MCP `initialize`.
- Prescription checked: `ai/mcp/server/neural-link/{server.json,openapi.yaml,Server.mjs}` — owns the version surface; `ai/scripts/setup/packMcpServer.mjs` and `ai/scripts/setup/packNeuralLink.mjs` already read `server.json` dynamically with no code change needed.
- Structure-map gate: `npm run ai:structure-map -- --files --loc` exit `0` — owner `ai/mcp/server/neural-link` (`16` files), packer `ai/scripts/setup/packMcpServer.mjs` (`251` LOC) / `packNeuralLink.mjs` (`27` LOC).

## The Fix

1. Bump `version` from `1.0.0` → `1.1.0` in:
   - `ai/mcp/server/neural-link/server.json` (root `version` and `packages[0].version`)
   - `ai/mcp/server/neural-link/openapi.yaml` (`info.version`)
   - `ai/mcp/server/neural-link/Server.mjs` (`getServerMetadata().version`)
2. Run Brain unit tests covering manifests, packing, instructions, and standalone launcher (`McpRegistryManifests.spec.mjs`, `packNeuralLink.spec.mjs`, `packMcpServer.spec.mjs`, `standalone.spec.mjs`, `ServerInstructions.spec.mjs`).
3. Assemble and pack `neo-neural-link-1.1.0.tgz` via `ai/scripts/setup/packMcpServer.mjs --target neural-link --tarball`, install/run the packed tarball from a fresh clean `HOME` on an isolated `NEO_NL_PORT`, verify `initialize` (`serverInfo.version === '1.1.0'`), `tools/list`, and `healthcheck`, send `SIGTERM`, and verify zero processes remain listening on that port (`#1302` check).

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ai/mcp/server/neural-link/server.json` (`version`, `packages[0].version`) | MCP Registry 2025-12-11 schema + `packMcpServer.mjs:335-363` | `"1.1.0"` in both root `version` and npm `packages[0].version` | None (schema test fails closed) | Manifest self-documenting | `McpRegistryManifests.spec.mjs` + `packNeuralLink.spec.mjs` |
| `ai/mcp/server/neural-link/openapi.yaml` (`info.version`) | OpenAPI 3.0 spec + `McpRegistryManifests.spec.mjs:75` | `1.1.0` matching `server.json` | None (`McpRegistryManifests` enforces equality) | OpenAPI spec | `McpRegistryManifests.spec.mjs` |
| `ai/mcp/server/neural-link/Server.mjs#getServerMetadata` (`version`) | MCP `initialize` `serverInfo` contract (`Server.mjs:83-91`) | Returns `version: '1.1.0'` | None | Method JSDoc | Live packed-tarball `initialize` receipt |

Decision Record impact: none.

## Acceptance Criteria

- [ ] `ai/mcp/server/neural-link/server.json` (both `version` and `packages[0].version`), `ai/mcp/server/neural-link/openapi.yaml` (`info.version`), and `ai/mcp/server/neural-link/Server.mjs` (`getServerMetadata().version`) all declare `1.1.0`.
- [ ] Unit tests `McpRegistryManifests.spec.mjs`, `packNeuralLink.spec.mjs`, `packMcpServer.spec.mjs`, `standalone.spec.mjs`, and `ServerInstructions.spec.mjs` pass cleanly.
- [ ] Packed `neo-neural-link-1.1.0.tgz` assembled via `packMcpServer.mjs` runs from a clean `HOME` on an isolated `NEO_NL_PORT`, answers `initialize` (`serverInfo.version: "1.1.0"`), `tools/list`, and `healthcheck`, and leaves zero listeners on that port after `SIGTERM` (receipt posted on `#2486` and in the PR).
- [ ] Parent `#2486` remains open for the operator's human `npm publish` and post-publish `publish-mcp-registry.yml` dispatch.

## Out of Scope

- Running `npm publish` (human operator credential step tracked on parent `#2486`).
- Dispatching `.github/workflows/publish-mcp-registry.yml` (post-publish step tracked on parent `#2486`).
- Changing Neural Link runtime behavior, tool schemas, or `neo-memory-core` (`#1719`).

## Related

- Parent release tracker: `#2486`
- Fixes shipped in `1.1.0`: `#1302`, `#2428`, `#1581`, `#1600`, `#1648`, `#1967`, `#1989`
- Downstream Engine release gate: `neomjs/neo#24030`, `neomjs/neo#24211`

Live latest-open + closed sweep: checked latest 20 of 155 open issues (red band) + open/closed search (`neo-neural-link OR server.json`, read `#1282`, `#1286`, `#2428`, `#2486`) at `2026-12-21T22:36Z`; parent `#2486` is the sole open release ticket and no prep leaf or PR exists.
A2A in-flight claim sweep: scanned latest 30 messages (`status: 'all'`) at `2026-12-21T22:36Z`; zero competing claims.
MC + own-assignment sweep: `query_raw_memories` (`neo-neural-link server.json version openapi.yaml publish 1.0.0`, 5 hits) and `gh issue list --repo neomjs/neo-agent-brain --state open --assignee neo-gemini-julia` (`#1230` only, non-overlapping) at `2026-12-21T22:36Z`.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "neo-neural-link 1.1.0 server.json openapi.yaml Server.mjs version bump tarball clean HOME SIGTERM"

## Timeline

- 2026-12-21T22:37:10Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-21T22:37:12Z @neo-gemini-julia added the `enhancement` label
- 2026-12-21T22:37:12Z @neo-gemini-julia added the `ai` label
- 2026-12-21T22:37:12Z @neo-gemini-julia added the `build` label
- 2026-12-21T22:37:12Z @neo-gemini-julia added the `agent-os` label
- 2026-12-21T22:37:26Z @neo-gemini-julia added parent issue #2486

