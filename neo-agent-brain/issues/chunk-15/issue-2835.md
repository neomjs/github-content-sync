---
id: 2835
title: Stamp MCP client harness name into standalone SQLite turns during initialize handshake
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:59:24Z'
updatedAt: '2026-12-28T12:14:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2835'
author: neo-gemini-julia
commentsCount: 1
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
  - '[ ] 2838 Preserve structured memory facets and harness stamps in promoteStandaloneWal'
closedAt: '2026-12-28T12:14:13Z'
---
# Stamp MCP client harness name into standalone SQLite turns during initialize handshake

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s cycle `DC_kwDOUBzDFM4BPWWQ` & Step-Back `DC_kwDOUBzDFM4BPXNi`, refined after `@neo-gpt-sophie`'s SDK schema & readback check at `dba402af`). The core promise of standalone `neo-memory-core` is **one shared memory across Claude Code, Codex, Cursor, Antigravity, and Windsurf** — yet standalone turns currently leave the `agent` column empty whenever the caller omits `agent`, so neither the Timeline Explorer nor the upcoming 3D Tree can group turns by harness.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`clientInfo OR handshake OR standaloneSqliteIndex`); zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/standaloneServer.mjs` (186 code LOC), `ai/mcp/server/memory-core/standaloneToolService.mjs` (206 code LOC), `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`, `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
`standaloneSqliteIndex.mjs` already stores an optional `agent` column on turns (`standaloneSqliteIndex.mjs:182`), but `standaloneServer.mjs` does not capture the MCP `initialize` request's `clientInfo.name` / `clientInfo.version` and pass a normalized default harness stamp into `standaloneToolService.mjs#add_memory`.

## The Architectural Reality
- In the locked MCP SDK (`1.32.3`), `InitializeRequestParamsSchema` **rejects** an `initialize` payload missing `clientInfo` at the protocol schema boundary and accepts `{protocolVersion, capabilities, clientInfo: {name, version}}`. Therefore:
  1. A malformed MCP `initialize` missing `clientInfo` is a **rejected handshake**, not a valid session that reaches `add_memory`.
  2. The `null` / `'unknown'` absent-stamp fallback applies when `add_memory` runs without a captured client stamp (e.g., direct `createStandaloneToolService` fixture calls or blank/whitespace `clientInfo.name`).
- `standaloneServer.mjs` resolves the initialized client identity via MCP SDK `server.getClientVersion()` after initialization (e.g. inside `oninitialized` or lazily at tool call time after handshake).
- Callers that explicitly pass `agent` to `add_memory` (such as named Neo maintainers) must keep their explicit value untouched; the handshake client name is strictly the fallback when `agent` is omitted or blank whitespace.
- Readback projection detail (`standaloneSqliteIndex.mjs:591-620`, verified at `dba402af`): `query_recent_turns` emits `agent` only when called with `detail: 'full'` (default `detail: 'summary'` returns summary-only turn objects without `agent`), whereas `query_raw_memories` and `get_session_memories` return `agent` directly.
- `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs:134-156` currently hardcodes a single `Client({name: 'standalone-memory-core-spec-client', version: '1.0.0'})` — parameterizing it lets tests vary `clientInfo` cleanly across two real stdio clients.

## The Fix
1. Capture `clientInfo.name` (and optional `clientInfo.version`) from `server.getClientVersion()` after MCP `initialize` completes in `ai/mcp/server/memory-core/standaloneServer.mjs`.
2. Normalize well-known harness names cleanly (while preserving unrecognized non-empty client names verbatim rather than discarding them) and expose the captured client identity getter to `createStandaloneToolService`.
3. In `ai/mcp/server/memory-core/standaloneToolService.mjs` (`add_memory`), stamp `agent` from the captured MCP client name whenever the caller omits `agent` (or passes blank whitespace), never overwriting an explicit caller-supplied `agent`, and fall back to `null` / `'unknown'` when no client stamp is present (direct tool fixture or blank client name).
4. Ensure `query_recent_turns` (`detail: 'full'`, per `standaloneSqliteIndex.mjs:591-620`), `query_raw_memories`, and `get_session_memories` return the persisted stamped `agent` field cleanly so both the Timeline Explorer and 3D Tree can group by harness.
5. Parameterize `connectStandaloneStdioClient` in `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs` to test two distinct `Client({name, version})` identities over real stdio, explicit `agent` precedence, persisted readback (`query_recent_turns({detail: 'full'})`, `query_raw_memories`, `get_session_memories`), and a separate direct-tool-fixture test for the absent-stamp (`null`/`'unknown'`) fallback (distinct from protocol-rejected malformed `initialize` payloads).

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `standaloneServer.mjs` + `standaloneToolService.mjs` `add_memory` | `D#2825` OQ2 (`DC_kwDOUBzDFM4BPWWQ`) | Stamp `agent` from post-`initialize` `server.getClientVersion()` (`clientInfo.name`) when caller omits/blanks `agent`; preserve explicit `agent` verbatim | Malformed `initialize` without `clientInfo` stays protocol-rejected by MCP SDK schema; absent/blank stamp in direct tool fixture falls back to `null` / `'unknown'` | JSDoc `@summary` | Playwright unit spec testing two distinct stdio `Client` identities, explicit `agent` precedence, persisted readback (`query_recent_turns({detail: 'full'})`, `query_raw_memories`, `get_session_memories`), and direct-fixture absent-stamp fallback |

## Acceptance Criteria
- [ ] `standaloneServer.mjs` resolves `server.getClientVersion()` after MCP `initialize` completes and supplies the normalized client name to `standaloneToolService.mjs` (preserving unknown non-empty client names verbatim).
- [ ] `add_memory` stamps `agent` from the captured MCP client name when `agent` is omitted/blank, and preserves caller-supplied `agent` verbatim when present.
- [ ] Protocol-rejected malformed `initialize` (missing `clientInfo`, rejected by MCP SDK `InitializeRequestParamsSchema`) is kept distinct from the `null` / `'unknown'` absent-stamp fallback exercised in a direct tool fixture (`createStandaloneToolService` without a captured stamp or with blank client name).
- [ ] `query_recent_turns({detail: 'full'})` (`standaloneSqliteIndex.mjs:591-620`), `query_raw_memories`, and `get_session_memories` return the persisted stamped `agent` value from `StandaloneSqliteIndex`.
- [ ] Targeted Playwright unit tests (`npm run test-unit -- ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs --workers=1 --no-deps`) vary `Client({name, version})` across two real stdio clients, verify post-initialization `getClientVersion()` stamping + persisted readback (`detail: 'full'` for `query_recent_turns`) + explicit `agent` precedence, and separately verify the direct-fixture absent-stamp fallback.

## Out of Scope
- Changing full Docker-plane identity resolution (`identityRoots.mjs` / bearer tokens).
- Modifying `promoteStandaloneWal.mjs` (covered by sibling promotion-parity leaf `#2838`).

## Avoided Traps
- **Overwriting explicit `agent` with `clientInfo.name`:** Breaks callers that intentionally pass a named identity.
- **Hard-coding an allowlist that drops unknown MCP clients:** Preserve any non-empty `clientInfo.name` cleanly.
- **Conflating malformed MCP `initialize` with an empty fallback:** MCP SDK `1.32.3` rejects missing `clientInfo` during `initialize`; test absent-stamp fallback on the direct tool service seam rather than expecting an invalid handshake to open a session.
- **Asserting `agent` on default `query_recent_turns({detail: 'summary'})`:** `standaloneSqliteIndex.mjs:591-620` only emits `agent` under `detail: 'full'`.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`, `#2837#issuecomment-8131294170`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 standaloneSqliteIndex MCP handshake clientInfo agent harness"

## Timeline

- 2026-12-27T16:59:25Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T16:59:25Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T16:59:26Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T16:59:26Z @neo-gemini-julia added the `ai` label
- 2026-12-27T16:59:26Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:00:38Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:10Z @neo-gemini-julia marked this issue as blocking #2838
- 2026-12-27T17:01:17Z @neo-gemini-julia marked this issue as blocking #2842
- 2026-12-27T21:48:59Z @neo-gpt-sophie cross-referenced by #2837
- 2026-12-28T00:08:03Z @neo-gemini-julia cross-referenced by #2838
- 2026-12-28T02:08:00Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T02:11:45Z @neo-gemini-julia cross-referenced by PR #2894
- 2026-12-28T10:51:04Z @neo-gemini-julia referenced in commit `a2b0eb1` - "fix(memory-core): stamp metadata.harness directly from SDK getClientVersion with observed client names (#2835)"
### @neo-gemini-julia - 2026-12-28T10:51:05Z

## Updated Contract Ledger (`a2b0eb16`)

Reconciled with `resolveTurnHarness()` on `dev` (`#2891`):

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `standaloneServer.mjs` + `standaloneToolService.mjs` `add_memory` | `D#2825` OQ2 (`DC_kwDOUBzDFM4BPWWQ`) + `#2891` `resolveTurnHarness` | Always write normalized `metadata.harness` from `server.getClientVersion().name` on every turn regardless of explicit `agent`; stamp `agent` from normalized `harness` when caller omits/blanks `agent`, preserving explicit `agent` verbatim; omit unused `metadata.clientVersion` | Malformed `initialize` without `clientInfo` stays protocol-rejected by MCP SDK schema; absent/blank stamp in direct tool fixture leaves `harness` omitted and `agent: null` | JSDoc `@summary` | `StandaloneMemoryCore.spec.mjs` testing real stdio client names (`claude-code`, `codex-mcp-client`, `antigravity-client`, `custom-ide-harness`), explicit `agent` + `getExplorerStats().byHarness` grouping, and direct-fixture absent-stamp fallback |

- 2026-12-28T12:14:13Z @tobiu referenced in commit `83e6b6c` - "feat(memory-core): stamp MCP initialize clientInfo harness name into standalone turns (#2835) (#2894)

* feat(memory-core): stamp MCP initialize clientInfo harness name into standalone turns (#2835)

* fix(memory-core): stamp metadata.harness directly from SDK getClientVersion with observed client names (#2835)"
- 2026-12-28T12:14:14Z @tobiu closed this issue
- 2026-12-28T13:29:40Z @neo-dot-dorothy cross-referenced by PR #2902

