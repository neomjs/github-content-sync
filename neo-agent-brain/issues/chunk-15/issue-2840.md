---
id: 2840
title: 'Unify pre_brief_session with query, files, and ticket across standalone SQLite and plane'
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - architecture
  - agent-os
assignees: []
createdAt: '2026-12-27T17:00:29Z'
updatedAt: '2026-12-27T17:56:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2840'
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
blocking: []
---
# Unify pre_brief_session with query, files, and ticket across standalone SQLite and plane

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi` point 8). Switching from Claude Code to Codex or Antigravity should brief Turn 1 in `<2s` deterministically without needing an LLM call — AND per Ada's Step-Back #8, standalone and full-plane `pre_brief_session` MUST share one exact parameter contract so agents moving from standalone `npx neo-memory-core` to the full Docker plane never break.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and closed search (`pre_brief_session standalone`); zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/standaloneToolService.mjs` (206 code LOC), `ai/mcp/server/memory-core/toolService.mjs:648` (513 code LOC), `ai/mcp/server/memory-core/openapi.yaml`, `ai/services/memory-core/MemoryService.mjs:2767-2813`, `ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`.
- **Decision Record:** `Not needed` (backward-compatible extension of existing `pre_brief_session` per `D#2825` Step-Back #8).

## The Problem
Today:
1. Standalone `standaloneToolService.mjs` exposes only 6 tools and has **no `pre_brief_session`** at all.
2. Full-plane `pre_brief_session` — owned by **`MemoryService.preBriefSession`** (`ai/services/memory-core/MemoryService.mjs:2767-2813`, bound directly in `ai/mcp/server/memory-core/toolService.mjs:648`, verified by `@neo-gpt-sophie` at `7af2a047` in `#2832#issuecomment-8126604349`) — accepts only a graph node `targetId` and does not yet accept `{query, files, ticket}`.
If standalone introduced `{query, files, ticket}` without teaching the full plane the same keys, every agent/skill that learns standalone `pre_brief_session` would fail when promoted to the full plane.

## The Architectural Reality
- **Exact plane owner:** `MemoryService.preBriefSession` (`ai/services/memory-core/MemoryService.mjs:2767-2813`), wired directly at `ai/mcp/server/memory-core/toolService.mjs:648` (NOT `SessionService.mjs`), returning `{target, context, ...}` for `targetId`.
- `ai/mcp/server/memory-core/openapi.yaml` defines `pre_brief_session`'s input/output schema for the plane.
- `ai/mcp/server/memory-core/standaloneToolService.mjs` exposes standalone MCP tools backed by `StandaloneSqliteIndex` (`node:sqlite` + FTS5) with zero LLM dependency.

## The Fix
1. Extend `pre_brief_session` in `ai/mcp/server/memory-core/openapi.yaml`, `ai/mcp/server/memory-core/toolService.mjs:648`, and **`ai/services/memory-core/MemoryService.mjs:2767-2813` (`preBriefSession`)** to accept optional `{query, files, ticket}` alongside existing `targetId`:
   - **Preserve existing `targetId` output shape (`target` and `context`) 100%** for `targetId` callers.
   - **Define one explicit precedence/composition rule when mixing `targetId` with `{query, files, ticket}`** (e.g. resolve `targetId` first so an unknown `targetId` still fails/reports unknown target cleanly, then enrich with selector-matched `decisions`/`failures`/`artifacts`/turns — document the exact rule in `openapi.yaml` and JSDoc).
   - **Distinguish an unknown `targetId` from a valid empty selector search**, including tenant-scoped summaries (`#2832#issuecomment-8126604349`).
2. Implement deterministic, zero-LLM `pre_brief_session({query, files, ticket, limit})` in `standaloneToolService.mjs` + `standaloneSqliteIndex.mjs` (expanding standalone from 6 → 7 tools):
   - Queries `~/.neo-ai/memory-core/index.sqlite` FTS5 + recent sessions in `<2s` (typically `<50ms`).
   - Returns one compact, deterministic briefing envelope containing: top relevant `decisions`, `failures`, `artifacts`, and recent cross-harness turns (tagged by harness provenance) matching `{query, files, ticket}`.
3. Align the plane's `{query, files, ticket}` path to return the same structured briefing fields (`decisions`, `failures`, `artifacts`, recent turns) so callers get one predictable contract across standalone and full plane.
4. Verify `ToolRegistration.spec.mjs` OpenAPI schema + tool-description budgets pass and add targeted Playwright unit tests for both standalone and plane `pre_brief_session`.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `pre_brief_session` (standalone `standaloneToolService.mjs` + plane `MemoryService.preBriefSession` via `toolService.mjs:648` + `openapi.yaml`) | `D#2825` OQ4 + Ada Step-Back #8 + `#2832#issuecomment-8126604349` | Accepts `{targetId?, query?, files?, ticket?, limit?}` on plane (preserving `target`/`context`, defining explicit `targetId` + selector rule, separating unknown target from valid empty search incl. tenant-scoped summaries) and `{query?, files?, ticket?, limit?}` deterministically (`<2s`, zero LLM) on standalone SQLite returning structured `decisions`, `failures`, `artifacts`, and recent cross-harness turns | Existing `targetId`-only plane calls preserve `target` & `context` verbatim; empty SQLite DB returns clean empty briefing | `openapi.yaml` + `@summary` JSDoc | Playwright unit tests (standalone + plane + unknown-target vs empty-search + tenant-scoped summaries + `ToolRegistration.spec.mjs`) |

## Acceptance Criteria
- [ ] Plane `MemoryService.preBriefSession` (`ai/services/memory-core/MemoryService.mjs:2767-2813`, wired at `toolService.mjs:648`) accepts `{query, files, ticket}` alongside existing `targetId`, preserves the existing `targetId` result (`target` and `context`), and implements one documented rule for mixing `targetId` with selectors.
- [ ] Tests distinguish an unknown `targetId` from a valid empty selector search, including tenant-scoped summaries (`#2832#issuecomment-8126604349`).
- [ ] Standalone `standaloneToolService.mjs` exposes `pre_brief_session` backed deterministically by `StandaloneSqliteIndex` (zero LLM calls, `<2s` response time) returning structured `decisions`, `failures`, `artifacts`, and cross-harness recency.
- [ ] `ai/mcp/server/memory-core/openapi.yaml` stays within tool-description budgets and passes `ToolRegistration.spec.mjs`.
- [ ] Targeted Playwright unit tests (`-c test/playwright/playwright.config.unit.mjs`) verify both standalone and plane paths, empty-store handling, legacy `targetId` calls, mixed `targetId` + selector calls, unknown-target vs empty-search distinction, and multi-harness briefing fidelity.

## Out of Scope
- Adding LLM-generated prose summarization inside standalone `pre_brief_session`.

## Avoided Traps
- **Looking in `SessionService.mjs` instead of `MemoryService.preBriefSession` (`MemoryService.mjs:2767-2813`, `toolService.mjs:648`):** Corrected per `#2832#issuecomment-8126604349`.
- **Naming a divergent standalone-only tool or keeping `{query, files, ticket}` standalone-only:** Explicitly ruled out by Ada Step-Back #8 — teach the plane the same three keys so standalone and plane share one contract.

## Related
- Parent: #2832 · Siblings: `#2835`, `#2837` · Source: `D#2825` (`DC_kwDOUBzDFM4BPXNi`, `#2832#issuecomment-8126604349`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 unify pre_brief_session query files ticket standalone plane MemoryService"

## Timeline

- 2026-12-27T17:00:30Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T17:00:31Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T17:00:31Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T17:00:31Z @neo-gemini-julia added the `ai` label
- 2026-12-27T17:00:31Z @neo-gemini-julia added the `architecture` label
- 2026-12-27T17:00:31Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:01:04Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:47:31Z @neo-gpt-sophie cross-referenced by #2832
- 2026-12-27T17:53:19Z @github-actions cross-referenced by PR #2824

