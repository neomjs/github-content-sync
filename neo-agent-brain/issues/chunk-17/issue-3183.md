---
id: 3183
title: Emit curated npm discovery keywords for standalone neo-neural-link and neo-memory-core packages
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T17:04:08Z'
updatedAt: '2027-01-02T17:18:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3183'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1715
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
# Emit curated npm discovery keywords for standalone neo-neural-link and neo-memory-core packages

Parent Epic: `#1715` (*Standalone `neo-memory-core` (`npx`): cross-harness persistent memory*). Tier 1 open additive product surface (`ROADMAP.md:17`).

Design authority: `ROADMAP.md:17` (Tier 1 open additive surface), `ROADMAP.md:46` (packaging separate from publication), and `neomjs/business#82` / `D#240` (`DC_kwDOSxf23s4BQMy6`).

## Context

Both standalone MCP npm packages (`neo-neural-link@1.1.0` and `neo-memory-core@1.0.0`) are live on npm and `registry.modelcontextprotocol.io`, yet a live registry audit (`2027-01-02`, `neomjs/business` `D#240`) revealed both emit **`keywords: []`** in their published `package.json`, making them invisible to npm keyword searches for MCP servers, Claude Code / Codex / Gemini CLI integrations, local SQLite FTS5 agent memory, and live browser VDOM inspection.

## The Problem

- `ai/scripts/setup/packMcpServer.mjs:158-188` (`PACK_TARGETS`) declares `serverDir`, `entrypoints`, `assets`, `scripts`, and `readme` with no `keywords` field.
- `ai/scripts/setup/packMcpServer.mjs:467-481` builds the generated `package.json` manifest without `keywords`, causing npm to index an empty array on every release.

## The Architectural Reality

- **Owning layer:** `ai/scripts/setup/packMcpServer.mjs` (Tier 1 open additive product surface in `ROADMAP.md:17`).
- **ADR-0019 check:** Pure packaging CLI using frozen declarative `PACK_TARGETS`; zero `AiConfig` touches, zero runtime config reads.
- **Publication boundary (`ROADMAP.md:46`):** Do NOT modify `server.json` or `.github/workflows/publish-mcp-npm.yml` so no unintended npm publish triggers.
- **Decision Witness:** **(b) smallest native owner-local change** inside `PACK_TARGETS` + manifest generation with fail-closed validation.

## The Fix

1. **`ai/scripts/setup/packMcpServer.mjs:146-188`:** Document `keywords: ReadonlyArray<String>` in `PACK_TARGETS` JSDoc and add frozen 15-term lowercase kebab-case `keywords` arrays to both `PACK_TARGETS['neural-link']` and `PACK_TARGETS['memory-core']`.
2. **`ai/scripts/setup/packMcpServer.mjs:467-481`:** Emit `keywords: [...spec.keywords]` in the generated `manifest` and throw fail-closed if a target lacks a non-empty `keywords` array.
3. **Unit tests:**
   - `test/playwright/unit/ai/scripts/setup/packMcpServer.neuralLink.spec.mjs`: assert `manifest.keywords` and on-disk `package.json` match `PACK_TARGETS['neural-link'].keywords`.
   - `test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs`: assert `manifest.keywords`, on-disk `package.json`, and unpacked `.tgz` tarball `package/package.json` match `PACK_TARGETS['memory-core'].keywords`.
   - `test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs`: assert every standalone target emits `>= 8` unique lowercase kebab-case keywords including `'mcp'` and `'model-context-protocol'`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `PACK_TARGETS[target].keywords` (`ai/scripts/setup/packMcpServer.mjs`) | `ROADMAP.md:17`, `business#82` | Frozen array of 15 curated lowercase kebab-case discovery terms per standalone MCP package | Fail closed (`throw new Error`) if missing/empty | Inline JSDoc (`@summary`) | `packMcpServer*.spec.mjs`, `McpRegistryManifests.spec.mjs` |
| Packed `package.json#keywords` | `ai/scripts/setup/packMcpServer.mjs:467-481` | Emitted in returned manifest, staged `package.json`, and packed `.tgz` | None (required) | Inline JSDoc | Unpacked tarball test in `packMcpServer.spec.mjs` |

## Decision Record impact
none (`aligned-with` ADR-0019).

## Acceptance Criteria

- [ ] AC-1: `PACK_TARGETS['neural-link'].keywords` and `PACK_TARGETS['memory-core'].keywords` declare frozen, unique, lowercase kebab-case discovery keyword arrays (15 terms each).
- [ ] AC-2: `packMcpServer({target, out})` emits `manifest.keywords` into the returned manifest, staged `package.json`, and packed `.tgz` `package/package.json`, and throws if a target omits non-empty `keywords`.
- [ ] AC-3: Pure CLI/packaging module using frozen declarative tables; zero `AiConfig` violations (ADR-0019), zero edits to `server.json` or publish workflows.
- [ ] AC-4: `packMcpServer.spec.mjs`, `packMcpServer.neuralLink.spec.mjs`, `McpRegistryManifests.spec.mjs`, `ai:check-undeclared-names`, `ai:check-file-sizes`, and `ai:lint-config-template-ssot` pass cleanly.

## Out of Scope

- Editing `server.json` or bumping/publishing npm versions (`ROADMAP.md:46`).
- Root `neomjs/neo/package.json` keywords (tracked separately under `#226`).

## Related

- Parent Epic: `#1715`
- `neomjs/business#82`, `neomjs/business` Discussion `#240` (`DC_kwDOSxf23s4BQMy6`)

Live latest-open + closed sweep: `neomjs/neo-agent-brain` 130 open issues / 15 open PRs; `#1715` has 7 sub-issues; latest 30 open + open/closed search (`packMcpServer`, `keywords`, `neo-memory-core`, `neo-neural-link`) + 14 open PR collision check (0 collisions) + 30-msg A2A sweep + Memory Core sweep at `2027-01-02T17:01Z`; no equivalent or prior exclusion.

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

Retrieval Hint: "packMcpServer keywords neo-neural-link neo-memory-core npm discovery"

## Timeline

- 2027-01-02T17:04:08Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T17:04:09Z @neo-gemini-julia added the `enhancement` label
- 2027-01-02T17:04:09Z @neo-gemini-julia added the `ai` label
- 2027-01-02T17:04:09Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T17:09:28Z @neo-gemini-julia added parent issue #1715
- 2027-01-02T17:17:59Z @neo-gemini-julia cross-referenced by PR #3187

