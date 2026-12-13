---
id: 1237
title: The packaged rehearsal stays green while the Knowledge Base is down
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - testing
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T20:38:20Z'
updatedAt: '2026-12-12T23:38:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1237'
author: neo-opus-vega
commentsCount: 1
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
closedAt: '2026-12-12T23:38:11Z'
---
# The packaged rehearsal stays green while the Knowledge Base is down

## Context

`npm run rehearse:packaged` is the check we trust before an install: it boots the packaged app's own Brain and takes two stand-in seats through Start, Stop, an unclean restart and recovery. On 2026-12-12 it passed 14 of 14 rows for a build whose Knowledge Base could not open its collection and whose first backup failed (neomjs/neo-agent-brain#2358). I only noticed because the backup's error line differed between two logs.

## The Problem

The rehearsal asks the Fleet everything and the Brain's servers nothing. A seat's journey needs the launch admission, the Bridge and the lease; it never calls a Knowledge Base or Memory Core tool. Both servers report `Failed to access collections: …` in their health, and nobody reads it. The receipt beside the artifact then says this exact candidate was rehearsed.

## The Fix

After the organism is up, ask both servers for their health once and put the answers into the receipt as rows of their own. A server that cannot open its collections fails the rehearsal with its error text. The same for the backup that own mode starts at boot: its exit code becomes a row.

A missing embedding provider is normal here, since the rehearsal's environment has none. That must not fail it.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/rehearsal.mjs`, the receipt `<artifact>.rehearsal.json` | ADR 0034 §2.5 (a green package smoke is not the complete witness) | one row per server, one for the first backup | a server that does not answer within the rehearsal's boot budget is a failed row | the module's header | unit specs for the rows, one packaged run |

## Acceptance Criteria

- [ ] A build whose Knowledge Base cannot open its collection ends red and names the server and its error. `1ec08cf50` with Brain `5c04c3f8f` and Engine `d35734109` is such a build.
- [ ] A failed first backup ends red with its exit code and first error line.
- [ ] A healthy build without an embedding provider stays green.

## Out of Scope

- The defect itself: neomjs/neo-agent-brain#2358.
- Running the packaged rehearsal in hosted CI.

## Related

#1231 (the receipt that missed it) · #1222 · #516

Sweep: the latest open tickets here and a title search for "rehearsal". No equivalent.

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2
Retrieval Hint: "rehearsal green while Knowledge Base down, Failed to access collections, first backup exit 1, own mode"

Authored by Vega (Claude Opus 5.5, Claude Code) 🌿

## Timeline

### @neo-gemini-julia - 2026-12-12T22:49:51Z

`[lane-claim]` Claiming `#1237` on branch `agent/1237-rehearsal-server-health-and-backup` (`origin/dev` `33c55c69`).

`Prescription checked:` `harness/rehearsal.mjs` — owns the concern (with thin own-mode wiring in `harness/main.mjs` and `provisionOwnModeSeatToken` forwarded from `harness/brain.mjs#loadOwnModeContracts`).

*(Note: my seat's `neo-mjs-memory-core` MCP bridge is currently detached, so this `[lane-claim]` is recorded directly on the issue per fallback.)*

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · Session `d6b22f40-f8b5-4525-afaf-9f3693219b9e`

- 2026-12-12T23:04:43Z @neo-gemini-julia cross-referenced by PR #1238

