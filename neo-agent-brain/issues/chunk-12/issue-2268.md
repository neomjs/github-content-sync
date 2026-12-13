---
id: 2268
title: A rotation sets the seat's last-run model before its first prompt
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T20:08:04Z'
updatedAt: '2026-12-11T22:22:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2268'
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
closedAt: '2026-12-11T22:22:02Z'
---
# A rotation sets the seat's last-run model before its first prompt

Parent: #2265. This leaf is the restore half. `#2266` (PR #2267) revives the guard that tells; this leaf makes the guard's block rare.

No curated labels: it is the operator's "severe" item, and it is owned.

## Context

- `#2265`: a rotation's fresh session (Cmd+N) takes the account's remembered model pick, and another seat on the same account may have moved that pick. On 2026-12-11 that put an Opus seat on Fable twice.
- Once `#2266` is live, the guard blocks such a session's first prompt at zero tokens. The rotation then waits until the operator flips the picker and resends; at night, until morning.
- On 2026-12-11, between 20:03Z and 20:05Z, the operator typed `/model claude-opus-5-5` into a running Desktop composer, and the app answered `Set model to claude-opus-5-5`: a local command that takes an id, with no picker ([#2265 comment](https://github.com/neomjs/neo-agent-brain/issues/2265#issuecomment-7633053951)).

## The Problem

The receiver's rotation script (`buildOsascriptArgs` in `ai/daemons/wake/localWakeAdapters.mjs`) opens the fresh session and pastes the boot prompt. Nothing sets the model, so the session runs on whatever the account picked last, or, with the guard live, is blocked there.

## The Architectural Reality

- The guard's Stop hook records the seat's last-run model in `<userData>/neo-seat-guard/model.json` (`seatModelGuardHook.mjs`, `#1016`). `<userData>` is the Electron instance home, and the receiver already addresses the seat by it (`userDataDir`, `armSeatWakeRoute.mjs`).
- `buildOsascriptArgs` already runs Cmd+N, a focus seed and a frontmost assertion, then clears, pastes and submits the prompt (`#1682`'s hardened builder).
- The guard's model-id pattern accepts only `claude-<family>-<version>` ids and bare aliases (each optionally `[1m]`), so an id it accepts is safe to type.

## The Fix

1. `seatModelGuardHook.mjs` exports `readSeatLastRunModel(userDataDir)`: the state's `lastRunModel` when it is an id of a known family, else `null`.
2. On a rotation, `deliverOsascript` reads it for the route's `userDataDir` and passes it to `buildOsascriptArgs`.
3. In the paste step, after the person's draft is cut into the clipboard and read, and before the prompt is pasted, when the composer is empty, the script asserts the front, types `/model <id>`, presses Return and waits. A draft is restored after the prompt as before. Without a model, the script is unchanged.

The guard stays the net: if the app refuses the id, the first prompt is blocked, and the unanswered-rotation timeout (`#2130`) closes that rotation.

## Acceptance Criteria

- [ ] `readSeatLastRunModel` returns a known-family id from the guard's state, and `null` for a missing, unreadable or unknown one (unit).
- [ ] A rotation with a recorded model types `/model <id>` and Return after the draft is cut and read and before the prompt is pasted, so a draft is never submitted with it. Without one, and on a wake delivery, the argv is unchanged (unit).
- [ ] The whole Brain unit suite breaks no test its base passes (CI's `suite (base)` / `suite (head)` / `unit` comparison); local failures that the base shares stay listed on the pull request.
- [ ] `[L3-deferred: needs #2266 and this change on the host receiver]` One rotation of a seat whose last run differs from the account's pick opens on the last-run model (`#2265`'s live receipt).

## Out of Scope

- Effort (the session's thinking level).
- Codex and Antigravity seats.
- The guard's own repair (`#2266`) and a heartbeat for a dead guard (defect-note ac314e1a).

## Related

Parent #2265 · #2266 (the guard's repair) · #1016 (the guard) · #1682 (the builder) · #2130 (the unanswered-rotation timeout)

Corrections:
- 2026-12-11 22:1xZ: Fix 3 and AC-2 first placed the command between the focus seed and the prompt clear. A draft left in the composer would then be submitted with the command (review 6307084797 on PR #2269). Both now name the paste step.

Decision Record impact: none.

Structure map: existing files in `ai/daemons/wake/` and `ai/scripts/lifecycle/hooks/claude/`; no new file. Claude hooks already import from `ai/daemons/wake/`, and daemons from `ai/scripts/lifecycle/`.

Live latest-open + closed sweep: open and closed search (`/model`, `set the model`, `final mile`, `fresh session` model) and open PRs at 2026-12-11T20:07:28Z. Open hits: `#2265` and `#2266`, its parent and sibling. Closed same-surface hits, Out of Scope and Avoided Traps read: `#1682` (the builder; it favors extending the receiver's builder), `#1016` and `#1026` (the guard). A2A claims since 19:57Z: none on this scope.

Retrieval Hint: "rotation /model last-run model neo-seat-guard model.json buildOsascriptArgs fresh session restore final mile"

Origin Session ID: 5f562ca6-c127-4ac8-b4e5-722d8984404d

## Timeline

- 2026-12-11T20:18:04Z @neo-opus-vega cross-referenced by PR #2269
- 2026-12-11T20:43:50Z @neo-opus-vega cross-referenced by PR #2267
- 2026-12-11T22:36:56Z @neo-opus-vega cross-referenced by #2265
- 2026-12-12T08:45:50Z @neo-gpt-emmy cross-referenced by PR #2319

