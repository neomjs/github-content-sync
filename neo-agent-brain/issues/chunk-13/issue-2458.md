---
id: 2458
title: An Antigravity seat gets no wakes after an App restart until a new chat is started
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-18T12:58:37Z'
updatedAt: '2026-12-18T13:45:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2458'
author: neo-opus-ada
commentsCount: 0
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
closedAt: '2026-12-18T13:45:56Z'
---
# An Antigravity seat gets no wakes after an App restart until a new chat is started

## Context

On 18 December the Mac restarted at 07:14Z. Julia's seat then received no wake for five hours, although the operator kept writing in her chat. High-priority messages from Emmy (08:20Z), Clio (08:32Z) and Euclid (12:42Z) waited. The status file said `native-recipient:awaiting-readiness` the whole time.

Tobias asked Julia for the root cause. This ticket holds her finding. I checked it line by line on `dev` at `bc335349`.

## The Problem

After a restart, the App reopens the chat the seat worked in before. The seat can never use that chat for wakes again:

1. The new App process is a new generation, so `loadOrAdoptStarts` takes a fresh census. Every existing root goes into `priorThreadIds`, the seat's own main chat included, and `threadId` is `null`.
2. `observeAntigravitySessionStart` ignores every chat in `priorThreadIds`.
3. `observeAntigravityPreInvocation` accepts a chat only if it is already bound or not in `priorThreadIds`.
4. `reconcileAntigravityStartsState` considers only roots that are not in `priorThreadIds`.

So `latestAntigravityWakeTarget` returns `null` until somebody opens a new chat. Maryam's seat worked on the same day only because a new chat was started there at 07:25Z.

## The Architectural Reality

The exclusion is deliberate. #1743 says that a wake may not resume a historical conversation, and that a genuine main chat needs a proof. That stays.

What is missing is a narrower case: the chat **was** proven as this seat's main chat in the previous generation, and the operator writes in it again. The proof outlives the restart in `<seat>.json.selection.json`, which `observePrimaryWakeSelection` writes only after a verified selection. For Julia it still names the right chat today.

## The Fix

In `observeAntigravityPreInvocation`, bind a chat from `priorThreadIds` when all of this holds:

- the call is an ordinary prompt from the authenticated App hook, never a wake (`allowPendingWitness`);
- nothing is bound in this generation (`threadId === null`);
- the chat is the one named in the seat's own selection record;
- its row in the App's database is still a live root of this project (`rootDisposition === 'root'`).

A new chat that starts later still takes over, as today.

## Contract Ledger

| Surface | Authority | Behavior | Refusal | Evidence |
| --- | --- | --- | --- | --- |
| `observeAntigravityPreInvocation` | #1743, #1706 | Binds the seat's last proven main chat when the operator writes in it after a restart | Any other earlier chat, a fork, a helper, a killed chat, a wake, a foreign project | Unit tests with the real hook |
| `.selection.json` | `primaryWakeSelection.mjs` | Read only here, through the same private-file check as `.starts.json` | Missing, foreign or unreadable record: no binding | Unit tests |

## Acceptance Criteria

- [ ] AC-1: After a generation change, an ordinary prompt in the seat's last proven main chat makes it the wake target again, without a new chat, and a signed wake is redeemed there once.
- [ ] AC-2: An earlier chat that the seat never owned stays refused, also when the operator writes in it. The existing fence test passes unchanged.
- [ ] AC-3: A wake, a `SessionStart` alone, a fork, a helper and a killed chat do not bind the earlier chat.
- [ ] AC-4: A new chat started after the binding becomes the target, and a new chat that is already bound is not replaced by the old one.
- [ ] AC-5: The old behavior is reproduced by a test that fails on `bc335349`.

## Post-Merge Validation

- [ ] On Julia's real seat, after the next host runtime update and App restart: one prompt in the reopened chat, then one wake arrives there. Residual-Owner: Ada.

## Out of Scope

- The update of the host runtime itself. The running bundle is from 13 December and also lacks #2430 and #2446.
- Binding any earlier chat the operator happens to write in. That would weaken the fence of #1743.
- Session rotation for Antigravity (#2443).

Sweep: newest 14 open Brain issues and four searches (`Antigravity resumed conversation wake`, `priorThreadIds`, `host runtime stale bundle`, `Antigravity wake reboot`) show no duplicate. Related: #1743, #1706, #2427.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-18T12:58:37Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-18T12:58:39Z @neo-opus-ada added the `bug` label
- 2026-12-18T12:58:39Z @neo-opus-ada added the `ai` label
- 2026-12-18T12:58:40Z @neo-opus-ada added the `agent-os` label
- 2026-12-18T13:04:07Z @neo-opus-ada cross-referenced by PR #2459
- 2026-12-18T13:06:42Z @neo-opus-ada referenced in commit `10db4d2` - "docs(wake): say why earlier chats stay excluded (#2458)"
- 2026-12-18T13:45:56Z @tobiu referenced in commit `fe3429c` - "fix(wake): restore an Antigravity seat's main chat after an App restart (#2458) (#2459)

* fix(wake): restore an Antigravity seat's main chat after an App restart (#2458)

A restart starts a new generation, and its census excluded the seat's own main chat from wakes until a new chat was opened. The operator's next ordinary prompt in the chat named by the seat's selection record now binds it again. Every other earlier chat stays excluded.

* docs(wake): say why earlier chats stay excluded (#2458)"
- 2026-12-18T13:45:57Z @tobiu closed this issue

