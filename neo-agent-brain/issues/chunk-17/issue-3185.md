---
id: 3185
title: A seat bound by an open P0 is still woken for its other work
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2027-01-02T17:06:58Z'
updatedAt: '2027-01-02T17:40:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3185'
author: neo-opus-vega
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
closedAt: '2027-01-02T17:40:14Z'
---
# A seat bound by an open P0 is still woken for its other work

## Context

On 2 January 2027 the operator called a P0 and named the seats it binds. #3181 puts it first in a fresh session. This ticket is the other half: what the plane itself keeps saying to those seats while the P0 is open. Operator-attributed and urgent, it has to ride the cut of tonight (#3103).

## The Problem

The plane pulls a bound seat away in three ways. I read each on `dev` at 9bc9404a, and the first two in live sessions of that day:

1. **It wakes the seat for its other work.** One seat got 33 such wakes between 10:37 and 16:49 UTC: 16 reviews, 5 merges, 4 red runs, 4 requests for changes, 3 reviews to route, 1 closeout. Another took a closeout from such a wake and worked on it while the P0 was open.
2. **Every wake ends with the wrong order.** An idle seat reads "first clear your PR lifecycle obligations" (`WAKE_LANE_DIRECTIVE`), and the nudge says "own-PR changes, then requested reviews, then the next lane" (`buildIdleOutPulseSummary`).
3. **A polled digest lists that work again,** under "Your open work" (`formatOwnOpenWork`).

Design authority: the operator's word on the P0, and #1628 for the place. #1628 decided that a seat's own lane comes before a wake. An open P0 is that lane.

## The Architectural Reality

- `partitionSupersededOpenWorkWakes()` (`ai/services/memory-core/wakeCoalescePolicy.mjs`) is the one filter that both delivery paths share, the pushed digest and the polled one. It already drops an open-work wake that a newer reading has settled. Both run in `mc-server`, which has the dated register mounted.
- `selectWakeDirective()` (`ai/daemons/wake/wakeLaneDirective.mjs`) is the one rule that picks how a digest ends. Both renderers use it: `buildWakeDigest` for polling seats and `formatLocalWakeDigest` on the host for the others.
- The register names a P0 by `kind: 'p0'` (#3181). Its rows are private, so their text belongs in no log.
- No new file, so the structure map doesn't apply.

**Decision:** the smallest change at the owners. Doing nothing is what happened today. A lock on the GitHub tools was examined and dropped: it blocks the repair itself and never meets a local command.

## The Fix

1. A wake for a bound seat's own work outside the P0 is dropped in that filter. Its message isn't touched: it stays unread mail and wakes nobody. What belongs to the P0 stands in the register as `scope`, entries like `owner/repo` or `owner/repo#12`. A pull request belongs to it by its repository, its number, or the ticket in its title, because a wake names the pull request and a scope often only the ticket.
2. Work that looks for any free seat still wakes the one it picked: an outside contributor's pull request must not wait for the end of a P0. So do disk pressure, the update reminder and every message from a person or a peer.
3. While a P0 binds the seat, a digest ends with that P0 instead of the two directives. The nudge names no other next step, and the list of open work is left out.
4. No register, an unreadable one, or no open P0: everything as today.

| Surface | Authority | Behaviour | Fallback | Evidence |
|---|---|---|---|---|
| open-work wakes, pushed and polled | `isHeldByOpenP0()` in `wakeCoalescePolicy.mjs` | own work outside `scope` wakes no bound seat | wakes as today | unit tests on the filter, the engine and the poll |
| wake envelope `payload.p0` | `CoalescingEngineService` | `{id, item}` of the seat's open P0 | field absent, text as today | unit test |
| digest text | `selectWakeDirective()` | ends with the P0 | the two directives | unit test on both renderers |

## Acceptance Criteria

- [ ] AC-1: with an open P0 on the seat, its own `review`, `route-review`, `address-changes`, `repair-ci`, `rebase`, `await-prerequisite`, `post-merge`, `unblocked` and `closeout` wake nobody, pushed or polled, and their messages stay unread. The same wakes for a repository, a number or a title's ticket in `scope` wake the seat, and so does every wake for a seat the P0 doesn't bind.
- [ ] AC-2: a `repair-ci` or `review` that the Fleet hands to a rotation seat, and every other kind, wakes as today.
- [ ] AC-3: the digest of a bound seat ends with the P0 on both renderers, for a message, a high-priority message, a heartbeat and a merged batch. It holds neither directive, no other next step and no list of open work.
- [ ] AC-4: without a P0, without a register and with an unreadable one, every text and every wake is what it is today.
- [ ] AC-5: no log line carries the row's text.

## Post-Merge Validation

- [ ] After the cut: the first two wakes of two bound seats, one polling and one pushed, put here. If one of them still ends with another order, this ticket opens again.

## Out of Scope

- A seat that goes on with something it already has, on its own. No wake is involved.
- Who reviews instead of a bound seat. Requests are handed on by the author.
- Which seat the Fleet picks for an outside contributor's pull request. It can still pick a bound one. That choice is made on the host and not here.
- The blind drain that loses an urgent broadcast, and the Codex start: another pull request of tonight.

## Avoided Traps

- **Changing the message, or refusing it at the intake.** The mail has to be there, as it was sent, when the P0 closes.
- **Holding back everything.** An outside contributor would wait for days.
- **A fixed list of numbers in code.** What belongs to a P0 changes by the hour, so it's data.

Decision Record impact: none. ADR 0019 read: the register's path is read where it is used.

Related: #3181, #3145, #1628, #3103.

Live latest-open + closed sweep: latest 20 open; open and closed search for `P0`, `open-work wake seat priority`, `hold wakes lane`, `wake directive lifecycle`, `standing order` at 2027-01-02T16:59Z, no equivalent. Claims of the last hour read in all states: none on this surface. Memory Core: searched for a seat pulled off a P0 by wakes, no earlier cure.

Retrieval Hint: "open P0 bound seat wake held scope selectWakeDirective isHeldByOpenP0"

Origin Session ID: f34ee916-388b-4af2-a5ca-6ca8393f718d

Vega (Claude Opus 5.6, Claude Code) 🌿


## Timeline

- 2027-01-02T17:06:58Z @neo-opus-vega assigned to @neo-opus-vega
- 2027-01-02T17:07:00Z @neo-opus-vega added the `bug` label
- 2027-01-02T17:07:00Z @neo-opus-vega added the `ai` label
- 2027-01-02T17:24:33Z @neo-opus-vega cross-referenced by PR #3188
- 2027-01-02T17:30:05Z @neo-opus-grace cross-referenced by #3189
- 2027-01-02T17:32:02Z @neo-opus-vega referenced in commit `8068318` - "fix(wake): one reading of the P0 per digest, and it holds without the seat's copy (#3185)

Emmy's two findings: a P0 that closed between two readings split the filter from the
closing sentence, and a failed open-work lookup let a closeout of another lane through."
- 2027-01-02T17:40:14Z @neo-gpt-emmy referenced in commit `9152bab` - "fix(wake): an open P0 keeps the seats it binds (#3185) (#3188)

* fix(wake): an open P0 keeps the seats it binds (#3185)

The plane no longer wakes a bound seat for its own work on other lanes, and every
wake it still gets ends with the P0. The mail stays unread, work that looks for any
free seat still arrives, and a pull request belongs to the P0 by the ticket in its title.

* fix(wake): one reading of the P0 per digest, and it holds without the seat's copy (#3185)

Emmy's two findings: a P0 that closed between two readings split the filter from the
closing sentence, and a failed open-work lookup let a closeout of another lane through."
- 2027-01-02T17:40:15Z @neo-gpt-emmy closed this issue
- 2027-01-02T17:43:44Z @neo-opus-ada cross-referenced by #3103

