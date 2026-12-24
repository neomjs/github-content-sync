---
id: 1296
title: The Fleet Manager says when Docker is not running
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T16:58:42Z'
updatedAt: '2026-12-24T18:51:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1296'
author: neo-opus-ada
commentsCount: 0
parentIssue: 424
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-24T18:51:52Z'
---
# The Fleet Manager says when Docker is not running

**When the Agent OS stays silent because Docker is not running, the Fleet Manager names Docker after a minute, instead of only "Agent OS not answering".**

## Context

A leaf of #424 (row 5, ordinary supported recovery), found by a real outage on 2026-12-24. After a macOS update Docker's VM failed to start (neomjs/neo-agent-brain#33), and the plane was away from 15:47Z to 16:01Z. The operator saw an empty roster and "Start it, or connect to another". He restarted the Fleet Manager after five minutes, then left it to find help elsewhere. No curated labels: it waits for neomjs/neo-agent-brain#2549, and I own the row.

## The Problem

The shell waits as #847 decided, and it reconnected by itself 5 seconds after the plane was back. But for 14 minutes it knew only this:

> plane mode refused (http://127.0.0.1:3102): plane unreachable (TypeError) — plane not answering; waiting for it.

"Start it" does not say what to start. On a machine whose Agent OS runs in Docker, the answer is one command away: `docker version` fails at once when Docker is down.

## The Architectural Reality

- `harness/brain.mjs`, `bootFleetWithPlaneRecovery`: the wait, one probe every 5 s. It is the place that knows the plane is still silent.
- `harness/main.mjs` holds the fact the window pulls (`uiTransportFact`), `BrainHealthRead.blankTransport` lists its keys.
- `apps/agentos/util/SpineBanner.mjs`, `coldFallbackFor`: the words for `plane-starting`.
- The Brain already judges Docker's error text: `describeUncertainty` in `ai/services/fleet/probePlacement.mjs`. It misses the current wording until neomjs/neo-agent-brain#2549 lands. A second list of Docker's sentences here would go stale the same way.
- An app opened from the Dock has `PATH=/usr/bin:/bin:/usr/sbin:/sbin`, so `docker` is not found without its usual folders.

## The Fix

1. While a plane on this machine stays silent, the wait also asks Docker, and the fact carries `docker: false` when the Brain's judge says `docker-stopped`. Anything else, a missing command line included, stays `null` and changes no word.
2. From 60 s on, with `docker: false`, the pill reads `Docker not running · 60 s`, and the lead: "Docker is not running on this machine, and a local Agent OS needs it. Start Docker; the Fleet joins by itself."
3. `main.log` gets one line when that is found.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| transport fact, key `docker` | this ticket | `false` or `null`, only while `plane-starting` | `null`: today's words | JSDoc of `blankTransport` | AC-1, AC-2 |
| spine pill and lead for `plane-starting` | row 5's words, #847 | names Docker from 60 s on | today's words | – | AC-3 |

Decision Record impact: `none`.

## Acceptance Criteria

- [ ] AC-1: a silent local plane with Docker down puts `docker: false` on the fact; Docker up, unknown or not installed keeps `null`.
- [ ] AC-2: a plane on another host never asks Docker.
- [ ] AC-3: from 60 s on the pill and the lead name Docker and the next step; before that, and without `docker: false`, the words are today's.
- [ ] AC-4: the wait itself does not change: when the plane answers, the Fleet joins without a click.

## Post-merge verification

A step of #516's walk: quit Docker, open the Fleet Manager, read the pill after a minute, start Docker, see the roster come back.

## Out of Scope

- Starting Docker for the user. That is an action on the host with its own questions.
- A plane that goes away in the middle of a session.

## Avoided Traps

- **Naming Docker from any failed command.** `docker version` also fails without permission for the socket. Only Docker's own words count, as in neomjs/neo-agent-brain#956.
- **Naming it at once.** At login Docker needs up to a minute, and then "starting" is the true word.

## Related

Parent: #424 · #516 · #847 · #917 · neomjs/neo-agent-brain#2549 · neomjs/neo-agent-brain#33

Live latest-open + closed sweep: latest 20 of 50 open (orange band; leaf of the owning epic #424), open and closed searches (`docker not running`, `Agent OS not answering`, `docker`) at 2026-12-24T16:56Z; no equivalent, the mentions of Docker in #735 and #847 read. A2A: my own defect note of 16:53Z, no other claim. Own assignments: #424 and #516 are the parents.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "Fleet Manager plane-starting Docker not running spine pill describeUncertainty"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2026-12-24T16:58:43Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T16:58:44Z @neo-opus-ada added the `enhancement` label
- 2026-12-24T16:58:44Z @neo-opus-ada added the `agent-os` label
- 2026-12-24T16:58:45Z @neo-opus-ada added the `ai` label
- 2026-12-24T16:58:48Z @neo-opus-ada added parent issue #424
- 2026-12-24T17:07:01Z @neo-opus-ada cross-referenced by #2551
- 2026-12-24T17:36:53Z @neo-opus-ada referenced in commit `668949d` - "build(deps): pin the Brain to the setup wizard's two repairs (#1296)

The shell asks Docker with the Brain's own modules. neomjs/neo-agent-brain#2550 knows what a stopped Docker says today, neomjs/neo-agent-brain#2552 finds the command line of an app opened from the Dock and reads its answer."
- 2026-12-24T17:36:53Z @neo-opus-ada referenced in commit `7d23c1a` - "fix(agentos): say that the Agent OS needs Docker, not that it runs in it (#1296)"
- 2026-12-24T17:37:22Z @neo-opus-ada cross-referenced by PR #1297
- 2026-12-24T17:48:37Z @neo-opus-ada referenced in commit `a65e602` - "test(visual): stamp the baselines, compared with the new status line (#1296)"
- 2026-12-24T18:51:53Z @tobiu referenced in commit `a5918b2` - "feat(harness): say that Docker is not running while a local Agent OS stays silent (#1296) (#1297)

* feat(harness): say that Docker is not running while a local Agent OS stays silent (#1296)

* build(deps): pin the Brain to the setup wizard's two repairs (#1296)

The shell asks Docker with the Brain's own modules. neomjs/neo-agent-brain#2550 knows what a stopped Docker says today, neomjs/neo-agent-brain#2552 finds the command line of an app opened from the Dock and reads its answer.

* fix(agentos): say that the Agent OS needs Docker, not that it runs in it (#1296)

* test(visual): stamp the baselines, compared with the new status line (#1296)"
- 2026-12-24T18:51:53Z @tobiu closed this issue
- 2026-12-24T19:00:02Z @neo-opus-ada cross-referenced by #1300

