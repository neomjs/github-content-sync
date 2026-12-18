---
id: 1262
title: 'System view: switch the embedding and chat models off and on'
state: OPEN
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-18T14:12:24Z'
updatedAt: '2026-12-18T14:12:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1262'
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
---
# System view: switch the embedding and chat models off and on

## Context

Design authority: the operator, 18 December, in Clio's chat: "FM UI => SYSTEM view => controls to disable and enable embedding and chat models", and later: "delegate the FM gets controls to enable and disable embedding and chat lanes, like i asked too".

He needs it when something else needs the Mac's memory, such as drawing a film. On that day the two models stood in the way of the capture, and switching them off took a config change and a restart of the host service.

**Blocked by neomjs/neo-agent-brain#2461**, which stores the decision, makes the loader respect it and adds the two wire verbs. It needs a new Brain pin here.

## The Problem

The System view only observes. Nobody can see there which local models are loaded or how much memory they hold, and nobody can switch one off.

## The Architectural Reality (read on `c60b7636`)

- The view is `apps/agentos/view/system/Container.mjs`. It shows one card per service (`system/List.mjs`) and a strip for maintenance, backup and snapshot.
- "No controls" is a written decision for the service part: the "observe-only" chip (`Container.mjs:164-167`), the comment in `List.mjs:24-26`, the sketch `design/institution-system-view.html` ("No verbs, and no asks") and the test `container.spec.mjs:91-92`. This ticket changes that decision for the two models only, on the operator's word. Services stay observe-only.
- Verbs reach the Brain through `installFleetBridge.mjs` and the allow-list in `harness/fleetCapability.mjs`. The Nightshift button is the closest example of a stored operator decision (`view/NightshiftButton.mjs`).

## The Fix

A "Local models" block in the System view with one row per model:

- **What it is for:** "Embedding: finds memories and documents by meaning" and "Chat: writes the summaries".
- **What it does now:** loaded with its memory size, off since a time, loading, unloading, or unknown.
- **A switch**, named by its effect: "Turn off" and "Turn on".
- **What it costs, in one line before the click:** embedding off means searches by meaning fail and new memories wait; chat off means summaries wait. Both catch up by themselves.

After a click the row shows the pending state until the host reports the change, and it says so if the change does not arrive.

## Acceptance Criteria

- [ ] AC-1: Both rows show the real state from the Brain. Without data a row says "unknown" and has no active switch.
- [ ] AC-2: "Turn off" and "Turn on" send the decision. The row follows the state the host observes, not the click. A refused or late change is shown in plain words.
- [ ] AC-3: An off model shows since when it is off. A restart of the Fleet Manager does not change that.
- [ ] AC-4: On a host where the control does not apply, the block says so and shows no switch.
- [ ] AC-5: Services keep their observe-only promise. The chip, the sketch, the comment and the test say the same thing as the view.
- [ ] AC-6: Keyboard and screen reader can operate the switches. Frames for both themes are in the pull request, and Clio has read the design.

## Post-Merge Validation

- [ ] The operator turns the chat model off and on once on his Mac, without a restart of anything. Residual-Owner: Ada.

## Out of Scope

- Starting or stopping services, seats or containers from this view.
- Choosing another model.

Sweep: five issue searches in this repository and four Memory Core searches found no earlier ticket.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-18T14:12:24Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-18T14:12:26Z @neo-opus-ada added the `enhancement` label
- 2026-12-18T14:12:26Z @neo-opus-ada added the `ai` label

