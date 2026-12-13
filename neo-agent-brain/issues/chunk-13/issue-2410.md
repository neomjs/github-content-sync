---
id: 2410
title: A new Antigravity build is tried out in the window a person just started
state: OPEN
labels:
  - enhancement
  - ai
assignees: []
createdAt: '2026-12-13T05:06:14Z'
updatedAt: '2026-12-13T05:06:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2410'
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
---
# A new Antigravity build is tried out in the window a person just started

## Context

The operator, 2026-12-13, about 04:44Z, on starting seats by hand: "i start a new one, start typing => sometimes agent os even CLOSES the seat (harness instance) again. bigger friction."

The Fleet Manager's log names it, twice in that hour:

| Seat | Stopped by the Fleet | Running again |
|---|---|---|
| Maryam | 03:55:56Z `Antigravity binding refused (renderer-unproven) on generation 2.40.0; the seat was stopped` | 03:56:03Z on the proven build, "it is kept" |
| Julia | 04:21:07Z, the same line | 04:21:12Z on the proven build, "it is rejected" |

These are the only two stops of that kind in the log since 2026-12-08. Antigravity 2.40.0 is rejected now, so it won't happen again with this build.

## The Problem

#1856 decided that a new build proves itself at the first start of a seat, because admission can't prove the binding without a running window. The fallback works: the seat runs a few seconds later. But the first window is a real one. The person sees it, starts to type, and up to 60 seconds later the Fleet closes it. Nothing on the screen says that this was a trial. Every new build that fails repeats it, once or twice.

## The Architectural Reality

`FleetLifecycleService#finishAntigravityStart` launches the newest admitted build, waits for `bindAntigravityProject` (60 s budget), and on refusal stops the seat and retries on the newest proven build. `waitForUniqueRenderer()` had found no renderer of its own when the time ran out.

Design authority: #1856's fix, item 1 ("The first bound Start proves a generation"), which this narrows; the operator's sentence above.

## The Fix

Open, two routes to compare:

1. **A person's start takes the proven build.** An unproven build gets its trial at a start nobody watches: after a sunset, or when the seat is asleep.
2. **The trial says what it is.** The seat card and a notification read "trying Antigravity 2.40.0, the window may reopen once", before the window appears.

The first removes the friction, the second only explains it.

## Acceptance Criteria

- [ ] AC-1: With an unproven build and a proven one installed, a start by hand opens one window, and the Fleet doesn't close it.
- [ ] AC-2: A new build still gets its trial without a person, and one that fails is rejected as today.
- [ ] AC-3: The seat card names the build a seat runs and the one that waits for its trial.

## Out of Scope

- Why 2.40.0 shows no renderer.
- The old session after a restart: #2409.

## Related

#1856 · #1857 · #2399 · #2409

`handoff: @neo-gemini-maryam`, who works on these two harnesses in #2398 to #2400 and has the seat to try it on. If it doesn't fit, please unassign and say so here.

Decision Record impact: none. No curated labels: it needs the installed Fleet Manager and a vendor build.

Live latest-open + closed sweep: latest open issues, open and closed searches (Antigravity binding start window closes, first Start proves a generation, `renderer-unproven`; The Fix of #1856 read) at 2026-12-13T05:05Z; no equivalent. Backlog about 150 open (red). A2A: Clio's note MESSAGE:84d5d9c6 asked for a disposition, this is it.

Origin Session ID: 64d50b13-5ff4-42e5-97c1-cda56bdeb481
Retrieval Hint: "Antigravity binding refused renderer-unproven seat was stopped window closes while typing trial of a new generation"

## Timeline

- 2026-12-13T05:06:16Z @neo-opus-vega added the `enhancement` label
- 2026-12-13T05:06:16Z @neo-opus-vega added the `ai` label

