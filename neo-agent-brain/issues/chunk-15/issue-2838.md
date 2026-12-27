---
id: 2838
title: Preserve structured memory facets and harness stamps in promoteStandaloneWal
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T17:00:27Z'
updatedAt: '2026-12-27T17:56:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2838'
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
blockedBy:
  - '[ ] 2837 Add optional decisions, failures, and artifacts facets to add_memory and query_raw_memories'
  - '[ ] 2835 Stamp MCP client harness name into standalone SQLite turns during initialize handshake'
blocking: []
---
# Preserve structured memory facets and harness stamps in promoteStandaloneWal

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi` point 4). As Ada noted, a standalone turn carrying structured facets (`decisions`, `failures`, `artifacts`) and a stamped MCP harness `agent` that silently drops them during `neo-memory-core promote` would be worse than never having them.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`promoteStandaloneWal`); zero duplicate.
- **Structure map:** `ai/services/memory-core/helpers/promoteStandaloneWal.mjs`, `ai/mcp/server/memory-core/standalone.mjs:436`, `ai/mcp/server/memory-core/standaloneToolService.mjs:119-150`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
`promoteStandaloneWal.mjs` lines `221-262` already spread the record, metadata, and graph properties — so blindly patching only `promoteStandaloneWal.mjs` risks missing where facet or harness-provenance fields are actually dropped along the full lifecycle (`write → restart → promote → replay → query`), OR accidentally conflating unverified standalone harness provenance (`agent`) with verified plane identity/ownership (`standaloneToolService.mjs:119-150` expressly leaves identity unverified).

## The Architectural Reality
- `ai/mcp/server/memory-core/standalone.mjs:436` calls `promoteStandaloneWal(...)` from `ai/services/memory-core/helpers/promoteStandaloneWal.mjs` (which spreads record, metadata, and graph properties at lines `221-262`).
- `ai/mcp/server/memory-core/standaloneToolService.mjs:119-150` explicitly marks standalone writer identity as unverified — harness provenance (`agent`, e.g. `claude-code` / `codex` / `antigravity`) is client-declared provenance and must NEVER be promoted into a verified principal/owner identity claim.
- Existing promotion tests live under `test/playwright/unit/ai/services/memory-core/` (run via `-c test/playwright/playwright.config.unit.mjs`).

## The Fix
1. **Trace first before patching (`#2832#issuecomment-8126604349`):** Trace a turn carrying `decisions`, `failures`, `artifacts`, and stamped harness provenance (`agent`) through every step of **`write → restart → promote → replay → query`** (standalone SQLite/WAL write → cold restart → `promoteStandaloneWal` → plane WAL replay → plane `query_raw_memories` with `facets`), identify the exact boundary(ies) where any field is first lost or mangled, and fix only those verified gaps.
2. **Keep harness provenance distinct from verified owner:** Preserve stamped client harness provenance (`agent` / harness label) across promotion while keeping verified principal/owner identity strictly unverified/null (honoring `standaloneToolService.mjs:119-150`'s trust boundary — never promote an unverified standalone string into a verified identity field).
3. Handle legacy standalone WAL entries lacking facet fields cleanly (zero error, empty defaults) and keep repeated `promote` runs idempotent (no duplicate promoted turns).
4. Add end-to-end Playwright unit tests covering the complete `write → restart → promote → replay → query` pipeline and proving both facet survival and unverified-identity separation.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `promoteStandaloneWal` + replay/query promotion boundary (`ai/services/memory-core/helpers/promoteStandaloneWal.mjs`) | `D#2825` Step-Back #4 (`DC_kwDOUBzDFM4BPXNi`) + `#2832#issuecomment-8126604349` | End-to-end `write → restart → promote → replay → query` preserves `decisions`, `failures`, `artifacts`, and harness provenance verbatim while keeping verified owner/identity distinct and unverified | Legacy turns without facets promote cleanly; repeated promote is idempotent | `@summary` JSDoc | Playwright full-chain unit test (`write → restart → promote → replay → query`) |

## Acceptance Criteria
- [ ] Full trace across `write → restart → promote → replay → query` identifies and fixes every step where `decisions`, `failures`, `artifacts`, or harness provenance are dropped (citing the exact drop point(s) in the PR body, without duplicating existing spread logic in `promoteStandaloneWal.mjs:221-262`).
- [ ] Promoted standalone turns preserve harness provenance (`agent`) while keeping verified identity/owner strictly distinct and unverified (`standaloneToolService.mjs:119-150`).
- [ ] Legacy standalone turns missing the new fields promote cleanly without error, and re-running `promote` remains idempotent.
- [ ] Targeted Playwright unit tests (`-c test/playwright/playwright.config.unit.mjs`) exercise the full `write → restart → promote → replay → query` round-trip (including plane `facets` query on promoted rows).

## Out of Scope
- Changing the standalone SQLite schema (`#2837`) or MCP handshake capture (`#2835`).

## Avoided Traps
- **Patching `promoteStandaloneWal.mjs` blindly without tracing WAL replay & plane query:** Because lines `221-262` already spread record/metadata/graph properties, a drop downstream in WAL replay or Chroma metadata reconstruction would go undetected unless tested end-to-end.
- **Conflating standalone harness string (`agent`) with verified `agentIdentity`:** Violates `standaloneToolService.mjs:119-150`'s trust boundary.

## Related
- Parent: #2832 · Depends on: `#2835`, `#2837` · Source: `D#2825` (`DC_kwDOUBzDFM4BPXNi`, `#2832#issuecomment-8126604349`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 promoteStandaloneWal preserve facets decisions failures artifacts agent"

## Timeline

- 2026-12-27T17:00:29Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T17:00:29Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T17:00:29Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T17:00:29Z @neo-gemini-julia added the `ai` label
- 2026-12-27T17:00:30Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:01:00Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:10Z @neo-gemini-julia marked this issue as being blocked by #2835
- 2026-12-27T17:01:11Z @neo-gemini-julia marked this issue as being blocked by #2837
- 2026-12-27T17:47:31Z @neo-gpt-sophie cross-referenced by #2832

