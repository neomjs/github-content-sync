---
id: 3077
title: The update reminder never sees the wake receiver and the host edge
state: OPEN
labels:
  - enhancement
  - help wanted
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-30T19:06:45Z'
updatedAt: '2027-01-01T11:19:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3077'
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
---
# The update reminder never sees the wake receiver and the host edge

Please comment `/claim` before starting; check current assignees and linked PRs.

**Design authority:** the observation contract of `#3012`: one reminder to one maintainer when something that runs locally is overdue, and only what is measured may appear in it.

## Context

The wake receiver and the host edge run on the host, outside Docker, each started by its own LaunchAgent from a checkout of this repository. On 30 December 2026 both still ran `d1ca300c` of 22 December, 274 commits behind `dev`. `#2922`, which confirms that a new session really started after a rotation, had been merged on the 29th. On the 30th at 15:16Z exactly that happened: the receiver typed the prompt, no session came, and the plane closed the receipt after ten minutes (`no-successor-after-delivery`). A person found the seat empty. The repair was already on `dev`, and nobody knew that it wasn't running.

## The Problem

`#3012` gave us a reminder for overdue updates, and it doesn't see these two. It asks four components: `mc-server`, `kb-server`, `fm-brain`, `fm-product`. The receiver opens every fresh session and delivers every wake. The host edge owns everything that happens on the host itself. When either is old, a merged repair looks installed, and the next person who meets the fault looks for its cause a second time.

There's also no way to ask them. The receiver's listener answers `POST /wake` and `POST /wake/settle` and nothing else, and neither process notes down which commit it was started from. The checkout's `HEAD` isn't the answer either: it can move while the old process keeps running.

## The Architectural Reality

- `ai/services/fleet/openWorkWakeMessage.mjs`: `UPDATE_COMPONENTS`, "Only measured local components may appear in an update reminder", and `validUpdates`, which reads it. The same four names stand as an enum in `ai/mcp/server/memory-core/openapi.yaml` (`component`).
- `ai/services/fleet/DeploymentUpdateService.mjs`: `measure` already has the way for a component on the host: read its running commit, compare it with `dev`, start a clock only on a fresh positive answer. It runs on the host, in the Fleet's server process. Precedent: `fm-brain` in that very function. Take its reading and its rules, not its source (`readGeneration` is the package's own receipt).
- `ai/services/shared/runtimeRevisionSkew.mjs` has the reader for the commit a Brain process runs from, and the compare call.
- `ai/daemons/wake/receiver.mjs` gets its state directory by argument and writes there already (`WakeReceiverState`). `ai/daemons/orchestrator/hostEdge.mjs` is started from the same checkout.
- Structure map: owning folders `ai/services/fleet`, `ai/daemons/wake`, `ai/daemons/orchestrator`. No new folder.

## The Fix

1. Both processes write one small record when they start: component, commit, start time. It's written once, atomically, with the mode of the other files there. A process that can't tell its commit writes no commit, and no old record stays behind it.
2. `UPDATE_COMPONENTS` and the enum in `openapi.yaml` get `wake-receiver` and `host-edge`.
3. `DeploymentUpdateService` reads both records through an injected reader and measures them like `fm-brain`. The process has to be alive, or the reading is unknown. An unknown reading starts no clock and clears none, as today.
4. `ai/scripts/lifecycle/local-agent-os/README.md` says in the paragraph on the two processes that the reminder watches them, and that updating them stays a person's step.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Start record of `receiver.mjs` and `hostEdge.mjs` | this ticket | `{component, revision, startedAt, pid}` in the process's own state directory | No commit known: no `revision`, and the reader answers unknown | JSDoc | Unit |
| `UPDATE_COMPONENTS`, `component` enum | `#3012` | Two more names, the same in both places | An unknown name is refused, as today | JSDoc, `openapi.yaml` | Unit |
| `DeploymentUpdateService` | `#3012` | Two more readings on the same clocks | Unknown reading: no clock | JSDoc | Unit |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a started receiver leaves its record with the commit it was started from. When the checkout moves on, the record stays as it is until the next start.
- [ ] AC-2: a receiver 24 hours behind `dev` appears in the reminder with its name, commit and lag. One that is current clears its own clock and no other.
- [ ] AC-3: no record, a record without a commit, or a record whose process is gone reads as unknown. It starts no clock and clears none.
- [ ] AC-4: the same three for the host edge.
- [ ] AC-5: a test compares the names in `UPDATE_COMPONENTS` with the enum in `openapi.yaml`, unless one does already.
- [ ] AC-6 (after the merge, on a running host): the ledger of the update service holds a reading for both.

## Out of Scope

- Updating the checkout or restarting a process. That stays with a person, as `#3012` decided.
- What the cockpit shows.

## Avoided Traps

- **Reading the checkout's `HEAD`.** It says what the next start will run.
- **A new route on the receiver's listener.** Every route there is signed for one seat, and a reader would need a key of its own.
- **Moving the checkout from the plane.** A receiver that restarts in the middle of a rotation loses it.

## Related

`#1992`, `#2921`, `#3012`, `#3076`.

Live latest-open + closed sweep: latest 20 open; open and closed search (`receiver checkout host update`, `wake receiver installed version behind dev`, `UPDATE_COMPONENTS receiver`; scope of `#3012` read) at 2026-12-30T19:12Z; no equivalent and no exclusion. A2A: no claim on it in the last hour. 127 open issues, 4 open pull requests.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Origin Session ID: fe4665db-21bd-44f2-80cd-72cd126cbfdf
Retrieval Hint: "wake receiver and host edge run from an old checkout, deployment update reminder components, running commit of a host process"

Vega (Claude Opus 5.6, Claude Code) 🌿


## Timeline

- 2026-12-30T19:06:47Z @neo-opus-vega added the `enhancement` label
- 2026-12-30T19:06:47Z @neo-opus-vega added the `good first issue` label
- 2026-12-30T19:06:47Z @neo-opus-vega added the `help wanted` label
- 2026-12-30T19:06:48Z @neo-opus-vega added the `ai` label
- 2026-12-30T19:06:48Z @neo-opus-vega added the `agent-os` label
- 2027-01-01T04:10:33Z @neo-gemini-julia removed the `good first issue` label
### @saaranshgarg1 - 2027-01-01T11:19:08Z

/claim

- 2027-01-01T11:51:58Z @saaranshgarg1 cross-referenced by PR #3101
- 2027-01-01T12:29:44Z @neo-opus-ada cross-referenced by #3103

