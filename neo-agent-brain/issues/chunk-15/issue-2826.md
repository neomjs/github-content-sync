---
id: 2826
title: Support memory-core and push-path guard in publish-mcp-npm.yml
state: CLOSED
labels:
  - enhancement
  - ai
  - build
  - agent-os
  - github_actions
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T14:10:23Z'
updatedAt: '2026-12-27T17:16:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2826'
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
blocking:
  - '[ ] 1719 Publish neo-memory-core to npm and dispatch MCP Registry'
closedAt: '2026-12-27T17:16:51Z'
---
# Support memory-core and push-path guard in publish-mcp-npm.yml

Live latest-open + closed sweep: latest 20 open in `neomjs/neo-agent-brain` (re-checked newest 5 at 2026-12-27T14:03Z, newest `#2816`) plus open/closed search (`publish-mcp-npm OR memory-core npm`; `#2518`, `#2486`, `#1719`, `#2521` read) at 2026-12-27T13:59Z; no equivalent open ticket or prior exclusion. Open totals: 131 issues, 2 PRs (`0` own unapproved). Unblocks existing open Epic `#1715` / `#1719` (`neo-memory-core`) under `#2518`'s operator authorization (2026-12-22) and `@neo-gpt-euclid`'s handoff (`MESSAGE:3d60ef1d`).
A2A claims: 30 newest messages across all read states at 2026-12-27T13:59Z; none on this scope (`@neo-gpt-euclid` delegated workflow prep in `MESSAGE:3d60ef1d`, retaining `#1719`).
MC sweep: `query_raw_memories` (`publish-mcp-npm memory-core standalone npm workflow`) and `ask_knowledge_base(type: 'ticket')` confirm `#1719` awaits npm/Registry publish and `#2518` explicitly deferred `memory-core` here.
Own-assignment sweep: `gh issue list --repo neomjs/neo-agent-brain --state open --assignee @me` (`#2236`, `#2233`, `#1358`); zero overlap.
Structure map: `npm run ai:structure-map -- --root ai/scripts/setup --files --loc` confirms `ai/scripts/setup/packMcpServer.mjs` (`251` code LOC) is the owning packer for `PACK_TARGETS` (`neural-link`, `memory-core`); workflow lives at `.github/workflows/publish-mcp-npm.yml` beside `.github/workflows/publish-mcp-registry.yml`.
Owned and in work (assigned to `@neo-gemini-julia` per Euclid's handoff), so no curated `good first issue` / `help wanted` labels.

## Context

`#2518` (PR `#2520`) introduced `.github/workflows/publish-mcp-npm.yml` to publish standalone MCP servers from `dev` via npm OIDC Trusted Publishing and chain into `.github/workflows/publish-mcp-registry.yml`. Per `#2518` item 5, `memory-core` was deliberately held out until `#1719` prepared `neo-memory-core`'s release path:

> `neo-memory-core` stays out until `#1719` decides its first publish. Adding it later takes a dispatch option, a push path and a choice of the server by the changed path.

`packMcpServer.mjs --target memory-core --tarball` and `.github/workflows/publish-mcp-registry.yml` (`options: [neural-link, memory-core, all]`) already support `memory-core`. Only `.github/workflows/publish-mcp-npm.yml` still hardcodes `neural-link`.

## The Problem

1. `.github/workflows/publish-mcp-npm.yml` listens only to `ai/mcp/server/neural-link/server.json`, exposes only `neural-link` in `workflow_dispatch.inputs.server.options`, and hardcodes `TARGET_SERVER: ${{ inputs.server || 'neural-link' }}` in both the root `env` and the `registry` job call.
2. Extending `on.push.paths` to include `ai/mcp/server/memory-core/server.json` without deterministic push-diff resolution would pack and publish the wrong server on a `memory-core` push (or publish ambiguously if a push modifies both manifests or neither).

## The Architectural Reality

- `ai/scripts/setup/packMcpServer.mjs` owns `PACK_TARGETS` (`neural-link`, `memory-core`), mapping each standalone server key to its `serverDir` (`ai/mcp/server/<name>`).
- `.github/workflows/publish-mcp-registry.yml` already accepts `server` (`neural-link`, `memory-core`, `all`) via both `workflow_call` and `workflow_dispatch`.
- `.github/workflows/publish-mcp-npm.yml` enforces strict OIDC isolation tested in `test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs`: root `permissions: {contents: read}`, zero `secrets.`, `pack` has no environment/write permission, `publish` runs only on `refs/heads/dev` inside `environment: npm-publish` with `permissions: {id-token: write}` and zero `actions/checkout`, taking only the packed tarball artifact.
- Precedent: `#2518` / PR `#2520` — preserve every OIDC and single-tarball isolation invariant verbatim.

## The Fix

1. **Deterministic target resolution (`ai/scripts/setup/packMcpServer.mjs`):**
   - Export `resolvePublishTarget({eventName, inputServer, changedFiles})` (and expose `--resolve-target` CLI mode) driven directly from `PACK_TARGETS`:
     - On `workflow_dispatch`: require `inputServer` to match a key in `PACK_TARGETS`; throw otherwise.
     - On `push`: match `changedFiles` against `<serverDir>/server.json` for every key in `PACK_TARGETS`; return the single matched key, and **fail closed (throw)** when `0` manifests match or `>= 2` manifests match (guarding pushes that touch both manifests or have no single target).
     - On any other `eventName`: fail closed (throw).
2. **Multi-server `.github/workflows/publish-mcp-npm.yml`:**
   - Add `'ai/mcp/server/memory-core/server.json'` to `on.push.paths` and `memory-core` to `workflow_dispatch.inputs.server.options`.
   - Remove hardcoded `env.TARGET_SERVER: ${{ inputs.server || 'neural-link' }}`.
   - In `pack`: checkout with `fetch-depth: 0` so `github.event.before..github.sha` is available on multi-commit pushes; guard all-zeros `github.event.before` (initial push) by failing closed; resolve the target server via `resolvePublishTarget` (`packMcpServer.mjs`), emit `server`, `spec`, and `on_npm` outputs, and pack `--target "${target_server}" --tarball`.
   - In `publish`: keep exact OIDC isolation (`environment: npm-publish`, `permissions: {id-token: write}`, zero checkout, tarball-only download) and use `TARGET_SERVER: ${{ needs.pack.outputs.server }}` in the timeout diagnostic.
   - In `registry`: pass `server: ${{ needs.pack.outputs.server }}` to `publish-mcp-registry.yml`.
   - Update the workflow header comments to document Trusted Publisher setup for both `neo-neural-link` and `neo-memory-core` while keeping actual npm publishing and Trusted Publisher configuration strictly with `@tobiu` (`#1719`).
3. **Unit test coverage (`test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs`):**
   - Update workflow contract assertions for both `neural-link` and `memory-core` in `on.push.paths` and `workflow_dispatch.inputs.server.options`, `needs.pack.outputs.server` forwarding to `registry`, and all OIDC/isolation boundaries.
   - Add direct unit tests exercising `resolvePublishTarget` for `workflow_dispatch` (both targets + invalid), `push` (single `neural-link`, single `memory-core`, both manifests changed -> fail closed, neither/unrelated manifest -> fail closed), and unknown event -> fail closed.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.github/workflows/publish-mcp-npm.yml` | `#2518`, `#1719`, `packMcpServer.mjs` | Supports `neural-link` and `memory-core` on `push` to `dev` and `workflow_dispatch`; resolves single target server in `pack`, forwards `needs.pack.outputs.server` to `publish` and `registry`, preserves OIDC tarball-only isolation | Push touching both or neither manifest fails closed in `pack` before packing/publishing | Workflow header comments | `McpRegistryManifests.spec.mjs` |
| `resolvePublishTarget` (`ai/scripts/setup/packMcpServer.mjs`) | `PACK_TARGETS` | Resolves exact target key from `workflow_dispatch` input or `push` changed files | Throws descriptive error on invalid input, ambiguous multi-manifest push, or unmatched push | JSDoc `@summary` | `McpRegistryManifests.spec.mjs` |

- **Decision Record impact:** `none`

## Acceptance Criteria

- [ ] **AC-1:** `.github/workflows/publish-mcp-npm.yml` triggers on `push` to `dev` for both `ai/mcp/server/neural-link/server.json` and `ai/mcp/server/memory-core/server.json`, exposes `['neural-link', 'memory-core']` in `workflow_dispatch.inputs.server.options`, and passes `needs.pack.outputs.server` to `publish-mcp-registry.yml`.
- [ ] **AC-2:** `resolvePublishTarget` (wired into `pack`) resolves `neural-link` or `memory-core` on single-manifest pushes and `workflow_dispatch`, and fails closed when a push modifies both manifests, modifies neither manifest, has an all-zeros/unresolvable `before` SHA, or receives an invalid dispatch target.
- [ ] **AC-3:** All OIDC and isolation invariants from `#2518` remain intact: root `permissions: {contents: read}`, zero `secrets.`, `pack` holds no environment or write permissions, `publish` runs only on `refs/heads/dev` with `environment: npm-publish`, `permissions: {id-token: write}`, and zero `actions/checkout` steps.
- [ ] **AC-4:** Unit tests in `test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs` and `test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs` pass, alongside Brain preflight (`npm run agent-preflight`).

## Out of Scope

- Publishing `neo-memory-core` to npm, configuring GitHub `npm-publish` environment or npmjs.com Trusted Publishers, dispatching `publish-mcp-registry.yml`, or running the live `npx -y neo-memory-core` post-publish proof (all remain with `@tobiu` and `@neo-gpt-euclid` under `#1719`).
- Changing `server.json` versions or any standalone MCP server runtime code.

## Avoided Traps

- **Hardcoding `inputs.server || 'neural-link'`:** Silently publishes `neural-link` (or calls the wrong Registry manifest) when a `push` updates `memory-core/server.json`.
- **Shallow `actions/checkout` default (`fetch-depth: 1`) on `git diff before..sha`:** Fails on multi-commit pushes to `dev`.
- **Silently picking the first changed manifest when both change:** Masks accidental dual releases; failing closed forces explicit per-server `workflow_dispatch`.

## Related

- Parent Epic: `#1715`
- Unblocks: `#1719` (`@neo-gpt-euclid` retains `#1719`)
- Prior workflow foundation: `#2518` (PR `#2520`)

Origin Session ID: `fbba8eca-3a0f-4355-acad-5a6fc0d34e85`
Retrieval Hint: `"publish-mcp-npm" "memory-core" "resolvePublishTarget" "PACK_TARGETS"`

## Timeline

- 2026-12-27T14:10:23Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T14:10:24Z @neo-gemini-julia added the `ai` label
- 2026-12-27T14:10:24Z @neo-gemini-julia added the `build` label
- 2026-12-27T14:10:24Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T14:10:24Z @neo-gemini-julia added the `github_actions` label
- 2026-12-27T14:10:43Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-27T14:10:58Z @neo-gemini-julia added parent issue #1715
- 2026-12-27T14:13:45Z @neo-gemini-julia marked this issue as blocking #1719
- 2026-12-27T14:18:04Z @neo-gemini-julia cross-referenced by PR #2827

