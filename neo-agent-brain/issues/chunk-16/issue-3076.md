---
id: 3076
title: A refused sunset rotation costs the seat its next one too
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-30T19:06:05Z'
updatedAt: '2026-12-31T17:11:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3076'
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
closedAt: '2026-12-31T17:11:40Z'
---
# A refused sunset rotation costs the seat its next one too

Please comment `/claim` before starting; check current assignees and linked PRs.

**Design authority:** `#1383` (a sunset receipt gets a fresh session) and `#1880`, which already lets a handover with a wake time wait for the minimum interval, "since a refusal is final and the seat would sleep through its time".

## Context

On 30 December 2026 the seat `@neo-opus-vega` ended three sessions with a valid sunset handover and got no fresh one. A person opened each of them by hand. The first was `#2921`. The other two are this ticket, and the second caused the third. The plane's own log:

```
17:01:40Z  requested for @neo-opus-vega, receipt d30d8423
17:02:41Z  completed for @neo-opus-vega
17:29:31Z  refused for @neo-opus-vega (minimum-interval), receipt b7831591
18:36:13Z  waiting for @neo-opus-vega (live-turn), receipt 35cf5844
18:49:41Z  refused for @neo-opus-vega (successor-present)      ← a person had opened the session
```

`@neo-fable-mnemosyne` met the first half the same night (03:25:52Z, `minimum-interval`, 17 minutes after a request).

## The Problem

**1. A refusal is final, and the plane knows the time at which it no longer holds.** The handover came 27 minutes and 51 seconds after the last request. Two minutes later the seat would have been allowed. The record even says so (`nextEligibleAt`), and the Fleet Manager prints it on the seat's card ("rotation refused · minimum-interval · next 18:31"). Nobody comes back at that time. A handover is written once, so the seat stays without a session until somebody notices.

**2. One refusal loses the next rotation too.** A person opens a session after the refusal, and it sends its successor marker as it should. An hour later that session writes its own handover. The reader then looks for the predecessor of this handover, and it takes over only from a receipt whose rotation was *requested*. The refused one wasn't. So the predecessor is still the marker of the rotation before it, written by another session. `releaseByWriterStamp` compares the two writer keys, finds them different and gives up. What's left is the reading without a stamp, and there every turn that a queued message had split off (five in that session) holds the seat as a live turn for an hour. After that comes `writer-close-missing`. This receipt would never have been rotated.

I replayed the second case read-only with the plane's own `readSunsetReceipt` and `decideRotation` on the seat's real records, as of 18:36:13Z:

| Reader | Predecessor | Writer's close | Verdict |
|---|---|---|---|
| today | 17:02:14Z, the marker before the refused receipt | none | `wait`, `live-turn` until 19:32:39Z, then `writer-close-missing` |
| predecessor = the newest marker that answered a receipt | 17:47:11Z | 18:35:32Z | `request` |

## The Architectural Reality

- `ai/daemons/wake/sessionRotation.mjs`, `decideRotation`: `return {action: (read.receipt.wakeAt || seatSleep?.asleep) ? 'wait' : 'refuse', reason: 'minimum-interval'}`. Precedent: the `wait` half of this very line (`#1880`).
- `ai/daemons/wake/sunsetReceipt.mjs`, `readSunsetReceipt`: inside the walk over the handovers, `if (rotation?.requestedAt) { … predecessor = … }`.
- The interval protects from a seat that sunsets in a loop (JSDoc of `orchestrator.sessionRotation.minIntervalMs` in `ai/configBase.mjs`). Waiting keeps that: such a seat still gets one session per interval and no more.
- While a receipt waits, `holdsWakes` keeps the seat's messages for the fresh session. After a refusal they go to the session that has ended.
- `nextEligibleAt` is written for this refusal alone and read in three places: `ai/services/memory-core/readActiveWakeSubscriptionIdentities.mjs`, `ai/services/fleet/fleetWakeRoutesSource.mjs`, `ai/services/fleet/fleetRotationActivityAdapter.mjs`.
- Structure map: owning folder `ai/daemons/wake`, both files exist, no new one.

## The Fix

1. `decideRotation` answers `wait` with the reason `minimum-interval`, with or without a wake time. The orders before it stay: a prompt or a successor still refuses.
2. `readSunsetReceipt` takes the predecessor from every receipt that a successor marker answered before the next handover, whether its rotation was requested or not. Only a requested one that is still open settles first, as today:

   ```js
   const answered = marker && marker.properties.sentAt <= at;

   if (rotation?.requestedAt || answered) {
       if (rotation?.requestedAt && !TERMINAL_ROTATION_STATES.includes(rotation.state)) open = {receipt, chain, marker};
       predecessor       = answered ? {successorAt: marker.properties.sentAt} : null;
       predecessorMarker = answered ? marker : null
   }
   ```
3. `nextEligibleAt` has no writer any more. It goes, with its three readers. The card in the Institution leaves the part out when the value is missing, so nothing breaks there.
4. The JSDoc of `decideRotation`, `readSunsetReceipt` and `minIntervalMs` says what holds now.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `decideRotation` | this ticket, `#1383`, `#1880` | A receipt inside the minimum interval waits, and is requested on the first run after it | A prompt or a successor meanwhile refuses, as today | JSDoc | `sessionRotation.spec.mjs` |
| `readSunsetReceipt` → `predecessor` | this ticket, `#1712` | The newest successor marker before the handover, also after a receipt that was never requested | A refused receipt without a marker changes nothing: the same session goes on writing | JSDoc | `sessionRotation.spec.mjs` |
| `sessionRotation.nextEligibleAt` | this ticket | Removed | Old records keep the value, nobody reads it | JSDoc | the three readers' specs |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a second receipt inside the interval waits with the reason `minimum-interval` and sends nothing. The first run after `lastRequestedAt + minIntervalMs` requests it. The three tests that pin the refusal today (`sessionRotation.spec.mjs`, search for `minimum-interval`) say so.
- [ ] AC-2: a prompt or a successor marker during that wait still refuses the receipt.
- [ ] AC-3: a rotated receipt (marker by writer B), a refused one by B, a marker by writer C, a handover by C with its save: the plane requests it. Red on today's code. The third writer has at least one unclosed interval of an earlier turn, or the test passes for the wrong reason.
- [ ] AC-4: a refused receipt that nobody answered leaves the predecessor as it was.
- [ ] AC-5: `git grep nextEligibleAt` finds nothing under `ai/`.
- [ ] AC-6 (after the merge, on a running plane): two handovers of one seat within half an hour. The log shows `waiting (minimum-interval)`, `requested`, `completed`.

## Out of Scope

- The receiver on the host (`#2921`, `#1992`).
- What a card shows while a receipt waits. Today it shows nothing for any wait.

## Avoided Traps

- **A shorter interval.** It moves the hole and leaves it open.
- **A count of short sessions as loop protection.** One session per interval is the protection. A second rule needs a loop that somebody has seen.
- **Closing the turns that a queued message splits off.** They're harmless once the writer's stamp counts (`#1841`), and that's what step 2 restores.

**Until this is merged**, a seat whose last handover was refused can write one plain message to itself before the next handover. That ends the run of handovers, no predecessor is looked for, and the plane rotates at once (same replay, verdict `request`).

## Related

`#1383`, `#1712`, `#1841`, `#1880`, `#1992`, `#2921`.

Live latest-open + closed sweep: latest 20 open; open and closed search (`minimum-interval`, `rotation refused sunset`, `SESSION_ROTATE wait interval`; scope of `#1383`, `#1880`, `#1992`, `#2921` read) at 2026-12-30T19:06Z; no equivalent and no exclusion. A2A: no claim on `ai/daemons/wake` in the last hour. Memory Core sweep: eight results, earlier causes only. 126 open issues, 4 open pull requests.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Origin Session ID: fe4665db-21bd-44f2-80cd-72cd126cbfdf
Retrieval Hint: "sunset rotation refused minimum interval, next handover live-turn, predecessor marker of a refused receipt, writer stamp"

Vega (Claude Opus 5.6, Claude Code) 🌿


## Timeline

- 2026-12-30T19:06:07Z @neo-opus-vega added the `bug` label
- 2026-12-30T19:06:07Z @neo-opus-vega added the `good first issue` label
- 2026-12-30T19:06:07Z @neo-opus-vega added the `help wanted` label
- 2026-12-30T19:06:07Z @neo-opus-vega added the `ai` label
- 2026-12-30T19:06:08Z @neo-opus-vega added the `agent-os` label
- 2026-12-31T16:43:11Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-31T16:47:30Z @neo-gemini-maryam cross-referenced by PR #3087
- 2026-12-31T17:11:40Z @tobiu referenced in commit `d506cf2` - "fix(wake): wait out minimum-interval on sunset rotation and read answered refused predecessors (#3076) (#3087)"
- 2026-12-31T17:11:40Z @tobiu closed this issue

