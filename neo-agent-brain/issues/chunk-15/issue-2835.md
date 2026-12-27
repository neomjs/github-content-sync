---
id: 2835
title: Stamp MCP client harness name into standalone SQLite turns during initialize handshake
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T16:59:24Z'
updatedAt: '2026-12-27T16:59:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2835'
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
  - '[ ] 2838 Preserve structured memory facets and harness stamps in promoteStandaloneWal'
---
# Stamp MCP client harness name into standalone SQLite turns during initialize handshake

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s cycle `DC_kwDOUBzDFM4BPWWQ` & Step-Back `DC_kwDOUBzDFM4BPXNi`). The core promise of standalone `neo-memory-core` is **one shared memory across Claude Code, Codex, Cursor, Antigravity, and Windsurf** — yet standalone turns currently leave the `agent` column empty whenever the caller omits `agent`, so neither the Timeline Explorer nor the upcoming 3D Tree can group turns by harness.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`clientInfo OR handshake OR standaloneSqliteIndex`); zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/standaloneServer.mjs` (186 code LOC), `ai/mcp/server/memory-core/standaloneToolService.mjs` (206 code LOC), `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
`standaloneSqliteIndex.mjs` already stores an optional `agent` column on turns (`standaloneSqliteIndex.mjs:182`), but `standaloneServer.mjs` does not capture the MCP `initialize` request's `clientInfo.name` / `clientInfo.version` and pass a normalized default harness stamp into `standaloneToolService.mjs#add_memory`.

## The Architectural Reality
- MCP clients send `params.clientInfo = {name, version}` during the standard `initialize` handshake (accessible via the MCP SDK `server.getClientVersion()` or `oninitialized` callback in `standaloneServer.mjs`).
- Callers that explicitly pass `agent` to `add_memory` (such as named Neo maintainers) must keep their explicit value untouched; the handshake client name is strictly the fallback when `agent` is omitted or empty.

## The Fix
1. Capture `clientInfo.name` (and optional `clientInfo.version`) upon MCP `initialize` in `ai/mcp/server/memory-core/standaloneServer.mjs`.
2. Normalize well-known harness names cleanly (while preserving unrecognized client names verbatim rather than discarding them) and expose the captured client identity to `createStandaloneToolService`.
3. In `ai/mcp/server/memory-core/standaloneToolService.mjs` (`add_memory`), stamp `agent` from the captured MCP client name whenever the caller omits `agent` (or passes blank whitespace), never overwriting an explicit caller-supplied `agent`.
4. Ensure `query_recent_turns`, `query_raw_memories`, and `get_session_memories` return the stamped `agent` field cleanly so both the Timeline Explorer and 3D Tree can group by harness.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `standaloneServer.mjs` + `standaloneToolService.mjs` `add_memory` | `D#2825` OQ2 (`DC_kwDOUBzDFM4BPWWQ`) | Stamp `agent` from MCP `initialize` `clientInfo.name` when caller omits `agent`; preserve explicit `agent` | `null` / `'unknown'` if client omits `clientInfo` | JSDoc `@summary` | Playwright unit spec testing initialize handshake + explicit override + query readback |

## Acceptance Criteria
- [ ] `standaloneServer.mjs` captures `clientInfo.name` from the MCP `initialize` handshake and supplies it to `standaloneToolService.mjs`.
- [ ] `add_memory` stamps `agent` with the captured MCP client name when `agent` is omitted/blank, and preserves caller-supplied `agent` verbatim when present.
- [ ] `query_recent_turns`, `query_raw_memories`, and `get_session_memories` surface the stored `agent` value from `StandaloneSqliteIndex`.
- [ ] Targeted Playwright unit tests (`-c test/playwright/playwright.config.unit.mjs`) cover handshake stamping, missing `clientInfo`, explicit `agent` precedence, and multi-harness round-trip queries.

## Out of Scope
- Changing full Docker-plane identity resolution (`identityRoots.mjs` / bearer tokens).
- Modifying `promoteStandaloneWal.mjs` (covered by sibling promotion-parity leaf under `#2832`).

## Avoided Traps
- **Overwriting explicit `agent` with `clientInfo.name`:** Breaks callers that intentionally pass a named identity.
- **Hard-coding an allowlist that drops unknown MCP clients:** Preserve any non-empty `clientInfo.name` cleanly.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`)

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

