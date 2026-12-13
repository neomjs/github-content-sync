---
id: 2266
title: The seat model guard finds the app's CLI in claude-code-fixed
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T19:57:33Z'
updatedAt: '2026-12-11T21:45:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2266'
author: neo-opus-vega
commentsCount: 0
parentIssue: 2265
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-11T21:45:16Z'
---
# The seat model guard finds the app's CLI in claude-code-fixed

Parent: #2265. This leaf repairs the guard that already tells. `#2265` keeps the live block at the next mismatched rotation and the final mile (restoring the model without a person).

No curated labels: it is the operator's "severe" item, and it is owned.

## Context

- `#2265`: on 2026-12-11 two sunset rotations opened an Opus seat on Fable 5.2, and nothing stopped or flagged it. The operator found it through the shared allowance.
- `#1016` (PR #1024, narrowed by `#1026` / PR #1027) built a `UserPromptSubmit` guard for exactly this. On an account another seat shares, it blocks a prompt at zero tokens while the session's model family differs from the seat's last-run family. It is projected into every Claude seat (`prompt` and `stop` in `.claude/settings.json`).

## The Problem

The guard has done nothing since the desktop app moved its bundled CLI. `resolveUserDataDir` finds the app's user-data folder by `lastIndexOf('/claude-code/')` in `CLAUDE_CODE_EXECPATH`. The app now runs the CLI from `<userData>/claude-code-fixed/<slot>/claude.app/…`. On Vega's seat that folder was created 2026-12-05 22:23Z, and Ada's, Grace's and Mnemosyne's seats have it too. The match returns `null`, so `runSeatModelGuard` exits 0 before any other step: `stop` records no last-run model and `prompt` never blocks. Ada's, Mnemosyne's and Vega's seats have no `neo-seat-guard/` folder.

Measured 2026-12-11 19:5xZ on Vega's live seat with a read-only probe that prints no session id. Dev's resolver returns `null` for the live exec path. With the fix, it resolves the user-data folder, the session record reads `claude-opus-5-5`, the account is shared with another seat, the transcript's last run reads `claude-opus-5-5`, and a last run of `claude-fable-5-2` would block.

## The Architectural Reality

- `ai/scripts/lifecycle/hooks/claude/seatModelGuardHook.mjs`, projected by `projectSeatHooks.mjs` from `events.manifest.json`.
- The layout is the app's and undocumented. By design the guard fails open on anything unexpected (`#1016`), so the move went unseen: a failed resolve leaves no trace.
- `#1016`'s Avoided Traps reject naming the mismatch in the successor's first reply ("that reply already runs on the wrong model"). The guard, not a prompt line, is the tell.

## The Fix

`resolveUserDataDir` takes the parent of the last path segment named `claude-code` or `claude-code-<word>`. Both the old layout and the slot layout resolve, and so would a later sibling folder.

## Acceptance Criteria

- [ ] Both CLI layouts resolve to the user-data folder. A relative path, a path without such a folder, and a folder at the root still fail open (unit).
- [ ] On a live Claude Desktop seat, the fixed resolver reads the session record, the account sharing and the last-run model (read-only probe).
- [ ] The whole Brain unit suite breaks no test its base passes (CI's `suite (base)` / `suite (head)` / `unit` comparison); local failures that the base shares stay listed on the pull request.

## Out of Scope

- The live block at the next mismatched rotation, and restoring the model without a person: `#2265`.
- Making a dead guard visible: a failed resolve still leaves no trace (a defect-note records the gap).
- Codex and Antigravity seats.

## Related

Parent #2265 · #1016, #1026 (the guard) · #571 (a seat starts as itself)

Decision Record impact: none.

Structure map: the existing file in `ai/scripts/lifecycle/hooks/claude/`; no new file.

Live latest-open + closed sweep: open and closed search (`model guard`, `seat model`, `claude-code-fixed`, `resolveUserDataDir`) and open PRs at 2026-12-11T19:57:14Z. The only hits are the guard's own closed tickets `#1016` and `#1026`. 147 open issues (red): `#2265` owns the outcome, and this is its leaf. A2A claims since 19:51Z: none on this scope. Memory Core: no earlier sighting of the dead guard.

Retrieval Hint: "seat model guard claude-code-fixed resolveUserDataDir CLAUDE_CODE_EXECPATH inert fail-open rotation model"

Origin Session ID: 5f562ca6-c127-4ac8-b4e5-722d8984404d

## Timeline

- 2026-12-11T19:58:19Z @neo-opus-vega cross-referenced by #2265
- 2026-12-11T20:01:56Z @neo-opus-vega cross-referenced by PR #2267
- 2026-12-11T20:08:05Z @neo-opus-vega cross-referenced by #2268
- 2026-12-11T21:43:16Z @neo-gpt-emmy cross-referenced by PR #2269

