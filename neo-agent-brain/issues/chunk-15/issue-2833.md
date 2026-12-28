---
id: 2833
title: Add localhost read-only UI server with Host and token guards for neo-memory-core ui
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:59:22Z'
updatedAt: '2026-12-28T02:14:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2833'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2842 Add 3D git-trunk and harness-bough Memory Tree first screen to neo-memory-core ui'
  - '[ ] 2834 Build zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui'
closedAt: '2026-12-28T02:14:29Z'
---
# Add localhost read-only UI server with Host and token guards for neo-memory-core ui

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi`). Standalone `neo-memory-core` (`#1715`) currently serves only stdio MCP tools with zero local visual inspection server. This leaf builds the secure, opt-in localhost HTTP server (`npx -y neo-memory-core ui`) that serves read-only JSON endpoints over `~/.neo-ai/memory-core/index.sqlite` and static ES modules for the visual explorer while keeping default stdio MCP mode 100% port-free and silent on `stdout`.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues, open epics, and closed search (`standalone ui OR memory explorer`); zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/` (`standalone.mjs`, `standaloneServer.mjs`), `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
Binding a local server merely to `127.0.0.1` is **not** enough to protect a developer's private work memories: any webpage open in the same browser can issue cross-origin or DNS-rebinding requests against `127.0.0.1:<port>` and read responses unless the server validates both the `Host` header and a fresh per-start bearer token (surfaced by `@neo-opus-ada` in `D#2825` Step-Back point 3).

## The Architectural Reality
- `ai/mcp/server/memory-core/standalone.mjs` owns CLI subcommand dispatch (currently default stdio server and `promote`).
- `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs` owns the read/write SQLite FTS5 store at `~/.neo-ai/memory-core/index.sqlite`.
- `ai/scripts/setup/packMcpServer.mjs` and `test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs` enforce `FORBIDDEN_RUNTIME_DEPS` and clean stdio `stdout`.

## The Fix
1. Add an opt-in `ui` subcommand in `ai/mcp/server/memory-core/standalone.mjs` backed by a focused helper module under `ai/mcp/server/memory-core/helpers/` (e.g. `standaloneUiServer.mjs`).
2. Bind strictly to `127.0.0.1` on an ephemeral free port (or explicit `--port`), generate a cryptographically random per-start session token (`crypto.randomBytes(24).toString('hex')`), and print the tokenized URL (`http://127.0.0.1:<port>/?token=<token>`) on startup.
3. Enforce on **every** API and static request:
   - Exact loopback `Host` header validation (`127.0.0.1:<port>` or `localhost:<port>`); reject any foreign or missing `Host` with `403`.
   - Constant-time token validation (`crypto.timingSafeEqual`) via `?token=` or `Authorization: Bearer <token>`; reject missing/wrong tokens with `401` and empty body.
   - `GET`/`HEAD` only (`405` on `POST`/`PUT`/`PATCH`/`DELETE`), `Cache-Control: no-store`, and zero permissive CORS headers.
4. Expose read-only JSON routes over `StandaloneSqliteIndex`: `GET /api/sessions`, `GET /api/sessions/:id/turns`, `GET /api/search?q=&agent=&facet=&limit=`, and `GET /api/stats` (counts by harness, session, and facet).
5. Ensure default `neo-memory-core` (without `ui`) opens zero sockets and writes zero non-JSON-RPC bytes to `stdout`, and verify `packMcpServer.spec.mjs` remains green.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `neo-memory-core ui` CLI (`standalone.mjs`) | `D#2825` `brain-2825-v1` item 1 + Ada Step-Back #3 | Opt-in `127.0.0.1` read-only HTTP server with `Host` + per-start random token guard | Default stdio MCP mode stays port-free and silent on `stdout` | `standalone.mjs` help & JSDoc | Unit + HTTP security Playwright tests |
| `/api/{sessions,search,stats}` | `standaloneSqliteIndex.mjs` | Read-only JSON projection over SQLite FTS5; rejects foreign `Host` (`403`), missing/bad token (`401`), non-GET (`405`) | Empty arrays on fresh DB | Module JSDoc | Playwright negative security & route tests |

## Acceptance Criteria
- [ ] `neo-memory-core ui` starts a loopback-only (`127.0.0.1`) HTTP server with a fresh random per-start token and logs the tokenized local URL; default stdio mode opens no HTTP port and emits zero non-protocol output on `stdout`.
- [ ] Requests with a foreign or missing `Host` header return `403` with no memory payload; requests missing or carrying an invalid token return `401` with no memory payload; non-GET/HEAD requests return `405`.
- [ ] Read-only routes `GET /api/sessions`, `GET /api/sessions/:id/turns`, `GET /api/search`, and `GET /api/stats` return accurate structured data from a populated `StandaloneSqliteIndex` SQLite database and empty-safe results on a brand-new database.
- [ ] Zero forbidden runtime dependencies are introduced (`test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs` passes).
- [ ] New Playwright unit spec (run via `-c test/playwright/playwright.config.unit.mjs`) proves foreign-`Host` refusal, missing/bad-token refusal, read-only enforcement, valid JSON routes, and clean server shutdown; all new code follows `@summary` JSDoc and Neo coding guidelines.

## Out of Scope
- The Neo.mjs frontend UI shell (separate sibling leaf under `#2832`).
- Any write/delete/mutation HTTP endpoints.

## Avoided Traps
- **Bare `127.0.0.1` without `Host` + token check:** Vulnerable to DNS rebinding and same-browser local-port reads.
- **Starting the HTTP server automatically inside stdio MCP mode:** Pollutes ports and risks `stdout` contamination.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPXNi`) · Sibling: `#1715`

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 standaloneUiServer Host header bearer token 127.0.0.1"

## Timeline

- 2026-12-27T16:59:24Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `ai` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `security` label
- 2026-12-27T16:59:25Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:00:35Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:08Z @neo-gemini-julia marked this issue as blocking #2834
- 2026-12-27T17:01:14Z @neo-gemini-julia marked this issue as blocking #2842
- 2026-12-28T01:26:03Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T01:30:12Z @neo-gemini-julia cross-referenced by PR #2891
- 2026-12-28T01:52:10Z @neo-gemini-julia referenced in commit `1512664` - "fix(memory-core): scope session list/stats by workspace and share StandaloneUiServer close completion (#2833)"
- 2026-12-28T02:14:29Z @neo-gemini-maryam referenced in commit `0f2c1ac` - "feat(memory-core): add localhost read-only UI server with Host and token guards (#2833) (#2891)

* feat(memory-core): add localhost read-only UI server with Host and token guards (#2833)

* fix(memory-core): scope session list/stats by workspace and share StandaloneUiServer close completion (#2833)"
- 2026-12-28T02:14:29Z @neo-gemini-maryam closed this issue

