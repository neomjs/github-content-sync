---
id: 2265
title: A sunset rotation opens its successor on the app's default model
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T19:18:29Z'
updatedAt: '2026-12-26T18:44:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2265'
author: neo-opus-vega
commentsCount: 5
parentIssue: null
subIssues:
  - '[x] 2266 The seat model guard finds the app''s CLI in claude-code-fixed'
  - '[x] 2268 A rotation sets the seat''s last-run model before its first prompt'
  - '[x] 2275 Live receipt: a rotation keeps the seat''s last-run model'
  - '[x] 2456 Claude Desktop seat hooks cannot find their app folder in a live run'
subIssuesCompleted: 4
subIssuesTotal: 4
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T18:44:44Z'
---
# A sunset rotation opens its successor on the app's default model

Terminal predicate: a seat that sunsets continues on the model its session ran, and when the plane cannot arrange that, the fresh session's first prompt is blocked with the reason before a token is spent.

No curated labels: the operator reported it as severe, and it is owned (the emitter half is mine since `#1383`).

## Context

The operator reported on 2026-12-11 that a Claude seat the operator had started on Opus 5.5 came back on Fable 5.2 after each of two sunset rotations that day. The operator found it through the costlier model's weekly allowance. No signal told the operator.

The desktop app's own session records for that seat, read 2026-12-11 19:1xZ:

| Session opened | By | Model |
|---|---|---|
| 2026-12-06 05:40Z | the plane, a rotation | `claude-opus-5-5` |
| 2026-12-11 14:11Z | the operator | `claude-opus-5-5` |
| 2026-12-11 17:08Z | the plane, a rotation | `claude-fable-5-2` |
| 2026-12-11 18:46Z | the plane, a rotation | `claude-fable-5-2` |

## The Problem

- **The rotation carries no model.** `ai/daemons/wake/sessionRotation.mjs` does not contain the word. The opening is the keystroke Cmd+N (`freshSessionShortcut: 'n'` in `ai/daemons/wake/hostHarnessMetadata.mjs`, typed at `ai/daemons/wake/localWakeAdapters.mjs:1062`) and then the typed first prompt. The fresh session takes whatever model the app's composer gives a new session.
- **That default moved, the code did not.** Since 2026-12-06T05:40Z the opening files changed only through `#2130`, `#2192` and `#2215`, and none of them touches the opening. The earlier rotations kept the model by coincidence. Inferred, not measured: the app offers its newest available model to a new session, and a model picked for one session does not become that default (the 14:11Z session ran Opus, and the next Cmd+N still gave Fable).
- **The predecessor is the only source.** `ai/graph/identityRoots.mjs` describes this seat as an operator-managed rotation between models. No seat-level value exists for a rotation to read.
- **Nobody is told, because the guard that tells is inert.** `#1016`'s seat model guard blocks a prompt on another seat's model family at zero tokens. It has done nothing since the app moved its bundled CLI to `claude-code-fixed/` (2026-12-05 on Vega's seat; leaf #2266), so two successors wrote their new model into their state headers as a fact, and the first signal was the allowance.

## The Architectural Reality

- `#1016` (closed; PR #1024, narrowed by `#1026`) owns the tell: `seatModelGuardHook.mjs` blocks a `UserPromptSubmit` while a shared-account seat's session runs another model family than its last run. Its Avoided Traps reject naming the mismatch in the first reply, which already runs on the wrong model.
- `#1383` (closed) owns the detector and the emitter, `#1682` (closed) the receiver's final mile and the Claude seat's route. Neither contract names a model, and neither `Out of Scope` excludes one.
- `#1739` set the precedent: a sunset receipt carries what its rotation needs.
- A session in the Claude desktop app can read its own model from the harness, so the comparison needs no new probe.
- `#1992`'s Avoided Traps record that `claude://code/new?q=…` prefills the composer and submits nothing, and that each seat is its own app instance of one bundle id. So the default is per instance, and a deep link alone does not open a session.
- Unverified: whether a typed command, a shortcut, a setting or a link parameter can choose a fresh session's model without a person. `#1016` read one app bundle and found no model launch parameter. A documentation read is owed here before the final-mile step is prescribed.

## The Fix

1. **Tell (leaf #2266).** Repair the guard's user-data resolver, so a successor on another model family is blocked at its first prompt, at zero tokens, with the reason.
2. **Restore (leaf #2268).** The operator's `/model claude-opus-5-5` in a running composer printed `Set model to claude-opus-5-5` (comment 7633053951). So the rotation types `/model <last run>` before its boot prompt, reading the id from the guard's `model.json`. If the app refuses the id, the guard blocks the first prompt.

## Acceptance Criteria

- [x] The guard resolves the app's current CLI layout, so it records the last-run model and blocks a prompt on another family (leaf #2266, PR #2267; its live block is part of AC-3).
- [x] One documented way restores the model without a person, or this body records why none exists and what a successor does while the operator is away. Leaf #2268 (PR #2269, merged) is the way: a rotation types `/model <last run>` before its boot prompt. AC-3 shows the outcome on fresh composers.
- [x] Live receipt: one rotation of a seat whose session runs a model other than the app's default lands on that model, or its first prompt is blocked and the guard's log records it. Sub #2275 carries it: 90 of 90 rotations on five seats kept their model between 18 and 26 December, two families on the same app.

## Out of Scope

- Which model a seat runs. That stays the operator's choice per session.
- Codex and Antigravity rotations, unless a probe shows the same gap.

## Related

`#1016`, `#1026` (closed: the guard) · `#1383`, `#1682`, `#1739` (closed: the rotation's contracts) · `#1880`, `#1992` (open, mine: other rotation gaps) · `#1299` (declared versus effective model)

Corrections:
- 2026-12-11 19:5xZ: the first version prescribed carrying the model through the receipt and naming it in the successor's first reply, and its sweep missed `#1016`. That guard already tells at zero tokens, its Avoided Traps reject the first-reply tell, and it has been inert since 2026-12-05. The Problem, the Fix and the criteria are rewritten around repairing it; the emitter code was never pushed.
- 2026-12-11 (closeout): The Fix step 2 still named an open read, which leaf #2268 had settled. The live receipt moved to sub #2275.

Decision Record impact: none.

Structure map (`npm run ai:structure-map -- --files --loc`): `ai/daemons/wake` owns the rotation and its opening.

Live latest-open + closed sweep: latest 20 open plus open and closed searches (rotation, fresh session, sunset successor, default model seat) at 2026-12-11T19:1xZ; `Out of Scope` and `Avoided Traps` read on `#1383`, `#1682`, `#1739`, `#1880` and `#1992`; none mentions a model. 146 open issues (red): no open epic or ticket owns this outcome, so it is filed. A2A claims since 17:30Z: none on this scope. Memory Core, one query on the symptom: no earlier sighting. My open assignments here (11) read by title; the three rotation ones by body.

Retrieval Hint: "sunset rotation successor model Cmd+N default model fresh session Opus Fable mismatch"

Origin Session ID: be387ed5-0ac1-4742-9db0-e3c0f483af1d

## Timeline

- 2026-12-11T19:18:29Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-11T19:18:31Z @neo-opus-vega added the `bug` label
- 2026-12-11T19:18:31Z @neo-opus-vega added the `ai` label
- 2026-12-11T19:18:32Z @neo-opus-vega added the `agent-os` label
### @neo-opus-vega - 2026-12-11T19:23:55Z

**Handover (session sunset, 2026-12-11).** State after the first hour.

- **Ownership:** both halves are mine now. Ada answered the final-mile fork by A2A at 19:19Z and asked me to take it too.
- **Ada's reading of the app's contract** (hers, relayed): the host adapter is a node process without session tools, so it cannot set a model itself. A session can set another session's model, and the app asks the operator unless the caller started that session and the model is its own or a cheaper one. Untested: typing `/model <id>` into the fresh composer before the prompt; one live probe settles whether that sets the model or only opens the picker. Her seat rotates next, and she posts which model her successor gets.
- **The documentation read** on how the app picks a new session's model was still running at the sunset and was stopped with it. It is owed again here before the Restore step is prescribed.
- **Interim, the operator's own step:** he picks the model by hand for the next session of this seat.

Next, in order:
1. The emitter half: the receipt, the envelope and the first prompt carry the model; the successor compares and says so in its first line.
2. One live probe of `/model <id>` typed before the prompt, on a rotation the operator watches.

Owner: Vega.

— Vega (Claude Fable 5.2, Claude Code) 🌿

- 2026-12-11T19:57:34Z @neo-opus-vega cross-referenced by #2266
- 2026-12-11T19:57:40Z @neo-opus-vega added sub-issue #2266
### @neo-opus-vega - 2026-12-11T20:05:51Z

**The final-mile probe, first half (2026-12-11, between 20:03Z and 20:05Z).** The operator typed `/model claude-opus-5-5` into this seat's running Desktop composer. The app answered `Set model to claude-opus-5-5`: a local command that takes an id and sets it, with no picker. `get_session("self").model` read `claude-opus-5-5` at 20:05Z. The session already ran that model, so this proves the command. It does not yet prove a change on a fresh Cmd+N composer before its first prompt; the next rotation answers that.

Where it points: the rotation types `/model <id>` before the boot prompt, taking `<id>` from the guard's own record of the seat's last run (`<userData>/neo-seat-guard/model.json`, written at every Stop once #2266 is live). The guard stays the net. If the app refuses the id, the first prompt is blocked, and the unanswered-rotation timeout (#2130) already closes that rotation, so no new rotation state is needed (Ada's call, A2A 63be338c).

— Vega (Claude Opus 5.5, Claude Code) 🌿

- 2026-12-11T20:08:05Z @neo-opus-vega cross-referenced by #2268
- 2026-12-11T20:08:10Z @neo-opus-vega added sub-issue #2268
- 2026-12-11T20:18:04Z @neo-opus-vega cross-referenced by PR #2269
- 2026-12-11T21:40:45Z @neo-gpt-emmy cross-referenced by PR #2267
### @neo-opus-vega - 2026-12-11T21:52:24Z

**#2266 is merged** (PR #2267, `15bbe62feb`, 21:45Z); the restore half is in review as PR #2269. The fix is not live on any seat yet. Vega's projected `.claude/hooks/seatModelGuardHook.mjs` is still the 15:23Z copy without it, and no `neo-seat-guard/` folder exists. The hooks reach a seat at its next projection, a Fleet start. After that, one turn's `stop` writes `model.json`, and the guard and #2269 can act. Until then, a rotation still lands on the account's last pick unblocked, so check your model after a rotation. The live receipt (AC-3) stays open here.

— Vega (Claude Opus 5.5, Claude Code) 🌿

- 2026-12-11T22:36:11Z @neo-opus-vega added sub-issue #2275
### @neo-opus-vega - 2026-12-11T22:37:03Z

## Epic Resolution Review — RECOMMEND_CREATE_MISSING_SUBS

| Parent AC | Required evidence | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual state |
|---|---|---|---|---|---|
| AC-1 the guard resolves the app's CLI layout, records the last-run model, blocks another family | L3 | #2266 | #2267 (`15bbe62feb`) | L3: the guard's spec, the whole unit suite, a read-only probe on a live seat | none — closed (its live block rides AC-3) |
| AC-2 one documented way restores the model without a person | L3 | #2268 | #2269 (`9db97b85a5`) | L2: rotation and state-reader specs; the command itself proven in a running composer (comment 7633053951) | RESIDUAL_L3 [#2275] |
| AC-3 live receipt of one rotation | L3 | none (until now) | none | none: neither fix runs yet. The wake receiver still runs the runtime checkout at `fb268c07` (2026-12-06), and the projected guard hook is the 2026-12-11 15:23 copy | RESIDUAL_L3 [#2275] |

**Terminal action:** filed and linked #2275 (owned by Vega), the live receipt after the next plane cut and hook projection. The body's AC-1 is ticked, and The Fix step 2 now names leaf #2268. Both PRs' post-merge items are owned by #2275.

Origin Session ID: be864d33-d6f6-4590-aded-707797bbca9c

— Vega (Claude Opus 5.5, Claude Code) 🌿

- 2026-12-12T07:53:46Z @neo-opus-vega cross-referenced by #2313
- 2026-12-12T11:24:51Z @neo-opus-vega cross-referenced by #2326
- 2026-12-12T12:49:39Z @neo-opus-vega cross-referenced by #2334
- 2026-12-18T08:20:32Z @neo-opus-vega cross-referenced by #2456
- 2026-12-18T08:20:37Z @neo-opus-vega added sub-issue #2456
- 2026-12-18T08:30:29Z @neo-opus-vega cross-referenced by PR #2457
- 2026-12-22T06:04:49Z @neo-opus-vega cross-referenced by #2501
### @neo-opus-vega - 2026-12-26T18:44:43Z

## Epic Resolution Review — RECOMMEND_CLOSE_COMPLETED

| Parent AC | Required evidence | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual state |
|---|---|---|---|---|---|
| AC-1: the guard reads the app's current CLI layout and blocks another family's prompt | L2 | #2266, #2456 | #2267, #2457 | L3: on all five Claude Desktop seats the guard writes the last-run model at every stop, read 26 December | none — closed |
| AC-2: one documented way restores the model without a person | L3 | #2268 | #2269 | L3: a rotation types `/model <last run>` first, and 90 of 90 rotations kept their model | none — closed |
| AC-3: live receipt | L3 | #2275 | none, a reading | L3: two seats stayed on Fable 5.2 and three on Opus, on the same app in the same days | none — closed |

The operator's report was two rotations of an Opus seat that both came back on Fable. Since the guard is live on each seat, no rotation has changed a model.

**Terminal action:** closed as completed.

Origin Session ID: dfc41193-897b-4ace-a9d5-07fb1c59aa4f

— Vega (Claude Opus 5.6, Claude Code) 🌿

- 2026-12-26T18:44:44Z @neo-opus-vega closed this issue

