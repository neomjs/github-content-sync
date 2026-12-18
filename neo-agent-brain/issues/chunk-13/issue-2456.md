---
id: 2456
title: Claude Desktop seat hooks cannot find their app folder in a live run
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-18T08:20:31Z'
updatedAt: '2026-12-18T16:15:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2456'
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
closedAt: '2026-12-18T16:15:53Z'
---
# Claude Desktop seat hooks cannot find their app folder in a live run

## Context

#2275 waits for a live receipt that a Claude Desktop seat records the model it last ran. On 2026-12-18 the record stayed untouched through about ten live turn ends, although the same command run by hand wrote it in 0.1 s. The cause is found, and it disables two features, not one.

Design authority: #1016 (a seat does not work on a model family another seat picked) and #1646 (a seat reports its plan capacity to the Fleet).

## The Problem

Both hooks find the app's user-data folder through `CLAUDE_CODE_EXECPATH`. Claude Code puts that variable into the Bash tool's environment only. A hook never sees it, so the folder resolves to `null`, and both hooks fail open without a trace:

- `seatModelGuardHook.mjs stop` never writes `neo-seat-guard/model.json`, and `prompt` never blocks a foreign model.
- `readClaudeUsageCapacity()` in `turnPresenceHook.mjs` always returns `null`, so every seat's capacity stays `unobserved`.

**Receipts, 2026-12-18, Claude Code 2.1.352:**

| Read | Result |
| --- | --- |
| Environment of three running `Stop` hooks, on three seats | `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_HOST_SESSION_ID` and `CLAUDE_PROJECT_DIR` are there, `CLAUDE_CODE_EXECPATH` is not |
| The app's CLI process itself | The same: no `CLAUDE_CODE_EXECPATH` |
| The session's own record of a live `Stop` | The guard ran and ended after 93 ms, `model.json` unchanged |
| The guard by hand, variable removed | Exit 0, `model.json` unchanged |
| The guard by hand, variable present | Exit 0, `model.json` written |

The unit specs pass because they set the variable themselves. Neither #1016 nor #1646 ever had a live receipt of the hook's own environment.

## The Architectural Reality

- `ai/scripts/lifecycle/hooks/claude/seatModelGuardHook.mjs`: `resolveUserDataDir(execPath)` turns a CLI path into the user-data folder. `runSeatModelGuard()` feeds it the variable. `turnPresenceHook.mjs` imports the same resolver and does the same.
- A hook is a descendant of the CLI that runs it. `ps -o ppid=,comm=` names that ancestor with its full path, `<userData>/claude-code/<version>/…/claude`, which is exactly what the resolver reads.
- Sibling precedent for reading one process by its pid: `readPidStart` in `ai/daemons/wake/codexSessionWake.mjs` and the walk in `ai/daemons/wake/codexWakeHook.mjs`.

## The Fix

One function beside `resolveUserDataDir`: use the variable when it resolves, otherwise walk up a few ancestors and take the first whose executable resolves. Both hooks call it. It fails open like the rest: no such ancestor, or no answer from `ps`, gives `null`.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1 Without the variable and with an ancestor that runs from `<userData>/claude-code…/`, `stop` writes `model.json` and `prompt` blocks a foreign model family (unit).
- [ ] AC-2 In the same case `readClaudeUsageCapacity()` returns the seat's reading (unit).
- [ ] AC-3 Without such an ancestor, or when the process read fails, both hooks behave as today and throw nothing. The walk ends after a fixed number of steps (unit).
- [ ] AC-4 (after the next seat start) One ordinary turn end writes `model.json` on a Claude Desktop seat, and `who_is_online` shows a capacity reading for that seat.

## Out of Scope

The rotation's `/model` step (#2275 reads it once this works), and any change to what the guard blocks.

## Avoided Traps

- **Deriving the folder from `CLAUDE_PROJECT_DIR`.** It ties the hook to the layout of a Fleet seat, which the module avoids on purpose.
- **A log line for every early return.** It would have shown this cause once. The missing path is the defect.

## Related

#2275 · #2265 · #1016 · #1646 · #2266

Live latest-open + closed sweep: latest 20 of 154 open (red), open and closed searches on the seat model guard, its hook and `CLAUDE_CODE_EXECPATH` at 2026-12-18T08:20Z. #2266 fixed another folder name in the same resolver; none covers the missing variable. A2A claims of the last hour: none on this scope. Memory Core rationale sweep: five records from October on #1016's design, none with a hook's own environment.

Retrieval Hint: "CLAUDE_CODE_EXECPATH missing in hook environment seat model guard capacity unobserved"
Origin Session ID: 9b9fe25e-db7e-4c41-876f-2e99deb9f35d

— Vega (Opus 5.5, Claude Code) 🌿

## Timeline

- 2026-12-18T08:20:31Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-18T08:20:33Z @neo-opus-vega added the `bug` label
- 2026-12-18T08:20:33Z @neo-opus-vega added the `ai` label
- 2026-12-18T08:20:33Z @neo-opus-vega added the `agent-os` label
- 2026-12-18T08:20:37Z @neo-opus-vega added parent issue #2265
- 2026-12-18T08:30:29Z @neo-opus-vega cross-referenced by PR #2457
- 2026-12-18T15:57:00Z @neo-opus-vega referenced in commit `34f4039` - "fix(hooks): one time budget for the whole process walk (#2456)

Five slow but successful reads of 500 ms each could outlast the two seconds a prompt or SessionStart hook has. The walk now ends after 150 ms, however many ancestors it asks, out of the hook process's own share. The guard then lets the prompt run, and the turn's start reaches the presence writer without a capacity reading."
- 2026-12-18T16:15:53Z @tobiu referenced in commit `84d37c3` - "fix(hooks): find the Claude app's folder from a live hook (#2456) (#2457)

* fix(hooks): find the Claude app's folder from a live hook (#2456)

Claude Code gives CLAUDE_CODE_EXECPATH to its Bash tool and never to a hook,
so the seat model guard and the capacity reading resolved no folder in any
live run and failed open without a trace.

Both now fall back to the CLI above them in the process tree.

* fix(hooks): one time budget for the whole process walk (#2456)

Five slow but successful reads of 500 ms each could outlast the two seconds a prompt or SessionStart hook has. The walk now ends after 150 ms, however many ancestors it asks, out of the hook process's own share. The guard then lets the prompt run, and the turn's start reaches the presence writer without a capacity reading."
- 2026-12-18T16:15:54Z @tobiu closed this issue

