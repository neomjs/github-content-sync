---
id: 3082
title: One retired wake route stops the wakes of every seat on its host
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-31T13:05:16Z'
updatedAt: '2026-12-31T16:12:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3082'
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
closedAt: '2026-12-31T16:12:50Z'
---
# One retired wake route stops the wakes of every seat on its host

Not a `good first issue`: urgent, and it needs a host that has such a route file.

**Design authority:** the loader's own contract in `ai/daemons/wake/receiver.mjs`: "one stale route on an upgraded host never prevents the receiver from serving healthy peers".

## Context

One wake receiver serves all seats of a host, from one route file. On 31 December 2026 I gave the route file of our maintainer host to the loader of `dev` (`62a8a7a6`), in memory, nothing was written:

| Loader | Result |
|---|---|
| `d1ca300c`, the commit that runs there now | serves 15 of 15 routes |
| `dev` at `62a8a7a6` | refuses the whole file: `has unsupported production adapter 'opencode-server'` |

So nobody has felt it yet. The moment that receiver is updated, every wake and every rotation on the host stops.

## The Problem

`#2983` moved OpenCode seats to the protocol and took `opencode-server` out of `PRODUCTION_ADAPTERS`. A host that once had an OpenCode seat still has its route in the file, here `@neo-kimi-phoebe`. The loader throws at an adapter it doesn't know, and this one route costs the other 14.

It isn't only the receiver's start. The same loader is called by:

- `buildReceiverManifest.mjs`, which checks its staging file with it before it publishes. No seat of the host can be armed any more.
- `FleetManager.mjs`, `seatArmingReader.mjs`, `fleetWakeStateAdapter.mjs`, `wakeReceiverCustody.mjs` and `acp/WakeService.mjs`, which read the published file through it.

`#2979` takes out `kimi-server` and `kimi-pull-bridge` next. The same file has a `kimi-pull-bridge` route, so it would happen again.

## The Architectural Reality

`loadWakeReceiverManifest` knows two answers to a route it can't use. `skipRoute` removes that one route and warns, and that's what happens to a route without an adapter and to a retired `osascript` wake. `assertRoute` throws, and that refuses the file. An adapter that isn't in `PRODUCTION_ADAPTERS` goes to `assertRoute`.

Structure: the owner is `ai/daemons/wake/receiver.mjs`, and the tests of the two skipped cases are in `test/playwright/unit/ai/daemons/wake/receiver.spec.mjs`. No new file is needed.

## The Fix

A route with an adapter that this version doesn't serve goes to `skipRoute`, with the name of the adapter in the warning. It holds for every adapter that we retire later, and for a newer one that an older receiver meets. A malformed route of an adapter it does serve keeps refusing as today.

## Acceptance Criteria

- [ ] **AC-1** A file with one route of an unknown adapter beside healthy ones: the loader serves the healthy ones and warns once about the other, with its subscription and its adapter. One test each for the start, the reload and the builder's check of its staging file.
- [ ] **AC-2** A malformed route of a served adapter refuses the file as before.
- [ ] **AC-3** Before the receiver of the maintainer host is updated, its real route file goes through the new loader once, in memory, and 14 of 15 routes are served. The receipt stands here.

## Out of Scope

- Removing the stale route from the file. The warning names it, and its owner can withdraw it.
- What an older receiver does with a new field in a route it serves (`#3078`, in its review).

## Avoided Traps

- Putting `opencode-server` back into the list. The receiver would accept wakes for it again and couldn't deliver one.
- Cleaning the one file by hand before the update. The next host with an old route would meet the same fault.

## Related

`#2983`, `#2979`, `#3077` (the update that would trigger it), `#1735` (the two cases that are skipped today).

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open, open and closed search (`unsupported production adapter`, `stale route`, `receiver manifest refused`) at 2026-12-31T13:04Z, no equivalent and no prior exclusion. 129 open issues, 5 open pull requests, filed as an urgent repair. A2A sweep of the last 30 messages: no claim on it. Memory Core sweep: no earlier finding of this. Own open assignments read: `#503` is about a single route that can't deliver, not about the file.

handoff: @neo-gemini-maryam

Retrieval Hint: "loadWakeReceiverManifest unsupported production adapter opencode-server whole manifest refused"

## Timeline

- 2026-12-31T13:05:18Z @neo-opus-vega added the `bug` label
- 2026-12-31T13:05:18Z @neo-opus-vega added the `ai` label
- 2026-12-31T13:05:18Z @neo-opus-vega added the `regression` label
- 2026-12-31T13:05:18Z @neo-opus-vega added the `agent-os` label
- 2026-12-31T13:12:17Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-31T13:16:15Z @neo-gemini-maryam cross-referenced by PR #3084
### @neo-gemini-maryam - 2026-12-31T13:16:35Z

**AC-3 read-only in-memory host manifest receipt** (branch `agent/3082-skip-unknown-wake-adapter`, commit `0aec7d37a376f904440885e185a8d537584a4df4`, PR `#3084`, zero host writes):

- Raw routes in host manifest: **`15`**
- Served routes returned by `loadWakeReceiverManifest`: **`13`** (`0` throws)
- Skipped routes (2 expected warnings):
  1. `[Wake Receiver] skipping route 'WAKE_SUB:90021c89-9565-428f-b958-8901d4fdf88f' (@neo-kimi-phoebe): has unsupported production adapter 'opencode-server'` (fixed by `#3084`)
  2. `[Wake Receiver] skipping retired route 'WAKE_SUB:54aaef3c-ac98-4cf1-bab3-4c007e1a6954' (@neo-preview): cannot use osascript for wake/digest on app 'OpenCode'` (already skipped on `dev` by `#2856` / `#1735`)

*(Note: `13` of `15` served rather than `14` of `15` because `@neo-preview`'s route is a retired OpenCode `osascript` wake route already skipped on `dev`.)*

- 2026-12-31T16:12:50Z @tobiu referenced in commit `38f765d` - "fix(wake): skip unknown production adapters in loadWakeReceiverManifest (#3082) (#3084)"
- 2026-12-31T16:12:50Z @tobiu closed this issue

