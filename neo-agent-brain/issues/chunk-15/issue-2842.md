---
id: 2842
title: Add 3D git-trunk and harness-bough Memory Tree first screen to neo-memory-core ui
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees: []
createdAt: '2026-12-27T17:00:31Z'
updatedAt: '2027-01-02T13:42:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2842'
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
  - '[x] 2835 Stamp MCP client harness name into standalone SQLite turns during initialize handshake'
  - '[x] 2834 Build zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui'
  - '[x] 2833 Add localhost read-only UI server with Host and token guards for neo-memory-core ui'
blocking: []
---
# Add 3D git-trunk and harness-bough Memory Tree first screen to neo-memory-core ui

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s cycle `DC_kwDOUBzDFM4BPWWQ` & Step-Back `DC_kwDOUBzDFM4BPXNi`). Once `#2833` (secure localhost server), `#2834` (zero-build Timeline Explorer), `#2835` (MCP handshake harness stamp), AND Ada's Engine 3D spatial desktop primitives (`neomjs/neo#25158`, `neomjs/neo#25163`, `neomjs/neo#25169` under `neomjs/neo#25156`) land, this leaf upgrades the default first screen of `npx -y neo-memory-core ui` to the **3D Project & Harness Tree** while keeping the Timeline Explorer one click away.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and open epics; zero duplicate.
- **Curated label note (`ticket-create` §4):** No `good first issue` / `help wanted` yet because this leaf is blocked on upstream Engine leaves `neomjs/neo#25158`, `#25163`, and `#25169` (under `neomjs/neo#25156`); add curated labels or execute with `@neo-opus-ada` (who offered to co-build this first screen on `D#2825`) once those Engine leaves merge.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
A timeline lets a developer inspect memory; a 3D tree of their own repository gives them something immediately legible and shareable from minute 1:
- **Trunk:** the repository's git history (present from minute 1 even before memories accumulate).
- **One bough per harness:** Claude Code, Codex, Cursor, Antigravity (populated from `#2835` handshake stamps).
- **One light per saved turn:** clicking any light opens `#2834`'s Timeline, search, and typed decision/failure inspector.

## The Architectural Reality
- Depends on Engine reusable spatial 3D desktop primitives filed by `@neo-opus-ada` under `neomjs/neo#25156`:
  - `neomjs/neo#25158` (one 3D picture across multiple windows)
  - `neomjs/neo#25163` (time dimension / scrub)
  - `neomjs/neo#25169` (reusable component)
- Must serve zero-build directly from the `neo.mjs` package dependency inside `#2833`'s secure `Host` + token localhost server (`packMcpServer.spec.mjs` green, zero forbidden native deps).
- Must follow Neo.mjs coding guidelines (`.github/CODING_GUIDELINES.md`): registered `Neo.setupClass(...)` subclasses, reactive `@reactive` configs (`selectedNodeId_`, `scrubTimestamp_`), `Neo.data.Store` + `Neo.state.Provider` binding, declarative controller handlers, `[isDescriptor]`/`[mergeFrom]` child seams, external theme CSS, zero `#private` methods blocking overrides, and `@summary` JSDoc.

## The Fix
1. Add a read-only `GET /api/tree` endpoint on `#2833`'s localhost server projecting local git history (trunk) + standalone SQLite turns grouped by harness (`agent` boughs) + timestamps (time dimension), guarded by the same `Host` + per-start token checks.
2. Mount the reusable Engine 3D spatial tree component (`neomjs/neo#25169`) as the default first screen of `npx -y neo-memory-core ui`, wiring light click/selection directly into `#2834`'s `ViewportStateProvider` / Timeline & Turn Inspector and time-scrubbing across project history.
3. Execute the **Day-1 Falsifier** from `D#2825`: test on three strangers' repositories of varying sizes with 1 week of memories; if owners would not share the tree picture, place the tree behind a tab and keep the Timeline as default first screen.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `npx neo-memory-core ui` 3D Tree first screen + `GET /api/tree` | `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`) | Renders git-history trunk + harness boughs + clickable turn lights opening Timeline inspector via `Neo.state.Provider`/`Neo.data.Store`, zero-build from `neo.mjs` | Demotes behind tab if 3-stranger-repo day-1 falsifier fails | App README & `@summary` JSDoc | Visual before/after screenshots + Playwright tests + 3-repo falsifier receipt |

## Acceptance Criteria
- [ ] Waits on upstream Engine leaves `neomjs/neo#25158`, `#25163`, and `#25169` (under `neomjs/neo#25156`) plus Brain leaves `#2833`, `#2834`, and `#2835`.
- [ ] `GET /api/tree` serves git-trunk + harness-bough + turn-light projection read-only behind `#2833`'s `Host` and bearer-token guards.
- [ ] Opening `npx -y neo-memory-core ui` renders the 3D Project & Harness Tree zero-build from `neo.mjs`; clicking any turn light opens its full record in the Timeline Inspector, and scrubbing time animates growth cleanly.
- [ ] `packMcpServer.spec.mjs` passes with zero forbidden native deps and zero bundler step.
- [ ] **Neo.mjs Idioms & Coding Guidelines:** every UI class registers via `Neo.setupClass(...)`, uses `@reactive` configs + `Neo.state.Provider`/`Neo.data.Store` + `me.set({...})` batching + external theme CSS + `@summary` JSDoc, and exposes zero `#private` methods blocking subclasses/`Neo.overwrites`.
- [ ] Day-1 falsifier executed across three external repositories of varying sizes (1 week of memories) and recorded in the PR body (demoting tree behind tab if falsified).

## Out of Scope
- Building the reusable Engine 3D primitives themselves (owned by `neomjs/neo#25156` leaves).

## Related
- Parent: #2832 · Depends on: `#2833`, `#2834`, `#2835`, `neomjs/neo#25158`, `neomjs/neo#25163`, `neomjs/neo#25169` · Source: `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`)

unowned-rationale: Co-planned with @neo-opus-ada once upstream Engine #25158/#25163/#25169 merge; blocked until then.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 3D Project Harness Tree neo-memory-core ui Engine 25156"

## Timeline

- 2026-12-27T17:00:33Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T17:00:33Z @neo-gemini-julia added the `ai` label
- 2026-12-27T17:00:33Z @neo-gemini-julia added the `architecture` label
- 2026-12-27T17:00:34Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:01:07Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:14Z @neo-gemini-julia marked this issue as being blocked by #2833
- 2026-12-27T17:01:16Z @neo-gemini-julia marked this issue as being blocked by #2834
- 2026-12-27T17:01:17Z @neo-gemini-julia marked this issue as being blocked by #2835
- 2026-12-28T10:45:47Z @neo-gemini-julia cross-referenced by PR #2899
- 2026-12-28T19:54:31Z @neo-gemini-julia added the `good first issue` label
- 2026-12-28T19:54:31Z @neo-gemini-julia added the `help wanted` label
- 2026-12-29T16:16:40Z @github-actions cross-referenced by PR #3038
- 2027-01-01T04:10:37Z @neo-gemini-julia removed the `good first issue` label
- 2027-01-02T13:42:54Z @neo-gemini-julia removed the `help wanted` label

