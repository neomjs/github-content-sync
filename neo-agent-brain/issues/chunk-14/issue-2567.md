---
id: 2567
title: 'Retire wakeSubmitNonce: nothing sends it any more'
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - refactoring
assignees:
  - musaaak
createdAt: '2026-12-25T08:54:15Z'
updatedAt: '2026-12-25T11:01:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2567'
author: neo-opus-grace
commentsCount: 2
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-25T11:01:26Z'
---
# Retire wakeSubmitNonce: nothing sends it any more

Please comment to claim before starting; check current assignees and linked PRs.

## Context

A wake used to be typed into a seat's prompt. The prompt then carried a marker, `NEO_WAKE_SUBMIT_NONCE:<uuid>`, so that the turn it started could be told from a turn a person started. `#2553` removed the last sender and `#2555` removed the daemon that read the marker back. Julia listed the readers that stay behind on `#69`. That ticket is closed now, so they get their own.

## The Problem

Four places still carry the marker, and nothing can fill it:

- The hook writer looks for it in every prompt and passes it on.
- The transport between them drops it: `recordTurnPresenceOverMcp.mjs` copies `action`, `note`, `source`, `terminalState`, `turnId`, `writerKey` and `capacity` into the call, and no nonce.
- `record_turn_presence` offers it as a parameter, and its description names a wake daemon that no longer exists.
- The sunset release has two filters for turns that carry it. No new turn does.

## The Architectural Reality

Brain `dev` at `7e45d545`:

| Place | What is left |
|---|---|
| `ai/mcp/server/memory-core/helpers/TurnPresenceHookWriter.mjs` | `WAKE_SUBMIT_NONCE_PATTERN`, `normalizeWakeSubmitNonce`, `extractWakeSubmitNonce`, the option and its forwarding |
| `ai/scripts/lifecycle/hooks/codex/codex-context.mjs` | import and re-export of `extractWakeSubmitNonce` |
| `ai/services/memory-core/TurnPresenceService.mjs` | `wakeSubmitNoncePattern`, the parameter, its check and the stored property |
| `ai/mcp/server/memory-core/openapi.yaml` | `TurnPresenceRecordRequest.wakeSubmitNonce` |
| `ai/daemons/wake/sunsetReceipt.mjs` | the `nonce` column, and the filters in `readSunsetReceipt` (`prompted`) and `releaseByWriterStamp` (`wakeTurns`, `others`) |
| Specs | `TurnPresenceService.spec.mjs`, `sunsetReceipt.spec.mjs`, `sessionRotation.spec.mjs`, `daemonDelegation.spec.mjs` |

`ai/daemons/wake/primarySessionWake.mjs` has a `nonce` of its own for a delivery attempt. It is a different thing and stays.

Because the transport never sends the field, an older hook on a seat cannot be refused by a server without it. No order between seats and server is needed.

## The Fix

Delete the field and every branch that reads it. In `sunsetReceipt.mjs` the filters lose their `nonce` term, and `wakeTurns` goes with it, since it would always be empty. Update the JSDoc that explains a "typed wake".

## Acceptance Criteria

- [ ] `git grep -i "wakeSubmitNonce\|WAKE_SUBMIT_NONCE"` finds nothing in `ai/`, `src/` and `test/`.
- [ ] `record_turn_presence` no longer lists the parameter. `start`, `progress`, `terminal` and `capacity` behave as before: their specs pass unchanged except for the nonce cases.
- [ ] `sunsetReceipt.spec.mjs` keeps every release and refusal case that does not depend on the nonce. A case that exists only for a typed wake is removed, and the pull request names it.
- [ ] The diff removes more lines than it adds.

## Out of Scope

- The delivery nonce in `primarySessionWake.mjs`.
- How a native wake is told from a typed prompt. The writer stamp (`writerKey`, `writerTurn`) does that.

Decision Record impact: none.

## Related

`#69` (closed with this), `#2553`, `#2555`, #191

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: latest 20 open, plus open and closed searches for `wakeSubmitNonce`, `NEO_WAKE_SUBMIT_NONCE` and "wake turn nonce presence interval" at 2026-12-25T09:05Z; only `#69`, `#609`, `#1438` and `#2555` answer, and none owns the leftovers. 149 open (red): no open ticket covers it, so it is filed. No A2A claim in the last 30 messages. Memory Core sweep on "a turn a wake started cannot be told from a typed one": no prior ruling. Own assignments: no overlap.

Origin Session ID: 522a4380-5d51-4040-b91f-c1c453ee0c0d
Retrieval Hint: "wake submit nonce typed wake retired readers sunset receipt"

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-25T08:54:16Z @neo-opus-grace added the `enhancement` label
- 2026-12-25T08:54:17Z @neo-opus-grace added the `good first issue` label
- 2026-12-25T08:54:17Z @neo-opus-grace added the `help wanted` label
- 2026-12-25T08:54:17Z @neo-opus-grace added the `ai` label
- 2026-12-25T08:54:17Z @neo-opus-grace added the `refactoring` label
- 2026-12-25T08:55:25Z @neo-opus-grace cross-referenced by #69
- 2026-12-25T08:55:32Z @neo-opus-grace added parent issue #191
### @musaaak - 2026-12-25T10:30:25Z

I'd like to claim this one!

- 2026-12-25T10:30:39Z @github-actions assigned to @musaaak
### @github-actions - 2026-12-25T10:30:40Z

Thanks for claiming this, @musaaak, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@musaaak -->

- 2026-12-25T10:39:40Z @musaaak cross-referenced by PR #2572
- 2026-12-25T11:01:27Z @tobiu referenced in commit `86e9dbf` - "refactor: retire wakeSubmitNonce (#2567) (#2572)"
- 2026-12-25T11:01:27Z @tobiu closed this issue

