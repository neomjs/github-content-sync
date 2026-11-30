---
id: 1992
title: A locked screen holds a sunset rotation until unlock or expiry
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-11-29T21:57:42Z'
updatedAt: '2026-11-29T23:33:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1992'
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
# A locked screen holds a sunset rotation until unlock or expiry

## Context

The operator, 2026-11-29: after a sunset the plane opened the successor, "BUT instead of passing the initial prompt to it, it still relies on the brittle oascript delivery. now my macbook hit the lock screen mode, and that delayed the next session start almost by an hour. it can be worse in nightshifts."

Specimen: `@neo-opus-vega`'s handover MESSAGE:2f97a64f was sent at 2026-11-29T20:31:19Z. The successor's first call ran at 21:23Z, after the Mac was unlocked.

Operator input, 2026-11-30, on the clear path: "the catch is that we will lose the session transcript. so ideally, that mode should only happen in case lock screen is active. we have our diaries inside MC, but still, it can not hurt to keep them." The Fix below takes the clear path only while the screen is locked.

## The Problem

A rotation opens the fresh session by typing. It activates the seat's window, presses Cmd+3 and Cmd+N, pastes the prompt and presses Return (`ai/daemons/wake/localWakeAdapters.mjs:944-1032`). Typing cannot reach a locked screen, so the adapter defers while `readScreenLocked()` reports `CGSSessionScreenIsLocked` (`:776-778`, `:1325`), and the receiver retries every second until `holdUntil` (`ai/daemons/wake/receiver.mjs:628-635`). The hold window defaults to 3 h (`ai/configBase.mjs:2188`), and the plane holds the seat's wakes for the whole wait (`ai/daemons/wake/sessionRotation.mjs:369-371`). A lock during a night shift therefore leaves the seat dark until someone unlocks, or until the rotation expires (`session-rotate-expired`).

The same typing causes #1871: focus lost after Cmd+N leaves an empty session.

## The Architectural Reality

- **Ordinary wakes already land without typing.** The Claude `Stop` hook runs `wakeListenerHook.mjs` with `asyncRewake: true` and exits 2 with the digest (`ai/scripts/lifecycle/hooks/claude/events.manifest.json:123-131`). Only a session that has finished a turn has that listener. The manifest keeps it off `SessionStart` on purpose, because "a resume starts an old session that nobody may prompt" (`:12-16`). The pull path therefore cannot reach a fresh, never-prompted session.
- **#1735** retires AppleScript for ordinary digests and keeps the typed `session/rotate`.
- **Claude Desktop routes `claude://code/new` with a `q` (prompt) and a `folder` parameter**, according to a static read of the 6.6395.1 bundle that the seats run. It opens a new Code session with the prompt prefilled; no submit was found. The seats run three instances of one bundle id, so a URL cannot address one of them.
- **`clear_session` resets a session in place**, but the cleared session has no listener until a prompt arrives. Measured 2026-11-02 ([#1383 comment](https://github.com/neomjs/neo-agent-brain/issues/1383#issuecomment-6581061316), [falsifier](https://github.com/neomjs/neo-agent-brain/issues/1383#issuecomment-6582212454)). Per its tool description (read 2026-11-30), the old conversation is not deleted: the user "can still bring the old conversation back with 'Resume previous session'". On `self`, the clear runs once the turn ends and the session is idle, and a waiting message drops it. The app asks the user to approve every call, unless auto mode decides without asking or bypass mode is on.
- **`export_transcript`** writes a zip of the conversation, its subagent transcripts and the session metadata to the user's Downloads folder. It needs no approval and is refused past six exports an hour.
- **`start_session`**, called from a live Desktop session, starts a session with its prompt. Per its tool description, the app refuses that start on a turn that an automated event started, and that covers every night-shift sunset.
- Owning folders (structure map): `ai/daemons/wake`, `ai/scripts/lifecycle/hooks/claude`.

Design authority: #1383, "On a sunset receipt the wake plane rotates the seat: receipt in, fresh session out". A rotation that waits up to 3 h for an unlock does not meet it. #1770 put "Wake delivery during a lock" out of its scope and rejected typing through the lock: "Keystrokes could land in the password field."

## The Fix

Spike first, then add a keystroke-free rotation for the locked case, reusing the live session's own listener:

0. **Mode.** The rotation reads `readScreenLocked()` at each delivery attempt. Unlocked, it keeps the typed route, so the outgoing session stays its own row with its conversation in view. Locked, it takes the clear path, and a lock that begins while a typed rotation waits switches it to the clear path at the next attempt instead of holding until `holdUntil`.
1. The old session is alive and listening, so a rotation digest reaches it through the existing `Stop` / `asyncRewake` path, locked or not.
2. The session resets itself in place (`clear_session`). The old conversation stays resumable.
3. A `SessionStart` hook re-arms the listener and delivers `buildRotationPrompt`'s text (exit 2 under `asyncRewake`). It acts only for `source: "clear"` after a signed rotation, never for `resume` or `startup`.

Five facts decide whether this works. Settle them on a disposable profile before any build:

- (a) Desktop's `clear_session` fires `SessionStart` with `source: "clear"`.
- (b) A `SessionStart` hook with `asyncRewake: true` that exits 2 starts a turn in the cleared session.
- (c) `clear_session` is allowed on a turn that a hook started.
- (d) After the clear, the old conversation is still on disk and "Resume previous session" brings it back.
- (e) In the seat's permission mode, `clear_session("self")` runs without an approval prompt. A prompt on a locked screen blocks the rotation just as typing does.

If all five hold, a locked rotation needs no window, no focus and no keystroke, and keeps one session per seat. Unlocked rotations keep #1871's exposure, which stays that ticket's scope.

## Acceptance Criteria

- [ ] AC-1 (spike): on a disposable Desktop profile, (a) to (e) are each recorded here with the transcript or hook-log lines that show them, before any build.
- [ ] AC-2 (if a–e hold): a signed `session/rotate` to a Claude seat whose old session is alive, while the screen is locked, lands through the existing listener. The session clears itself, the `SessionStart` hook delivers the rotation prompt, and no osascript runs. Unit arms cover the mode choice and the hook's source gate. Locked takes the clear path, unlocked keeps the typed route, and a lock during a typed wait switches to the clear path at the next attempt. `clear` after a signed rotation arms the hook, while `resume`, `startup` and an unsigned `clear` do not.
- [ ] AC-3 (if a–e hold, post-merge, L4): an installed receipt shows a handover followed by the successor's first turn while `CGSSessionScreenIsLocked` is true, with the time from receipt to first turn, and the old conversation brought back with "Resume previous session".
- [ ] AC-4 (if any of a–e fails): this body records which fact failed and why. If only (d) fails, the session runs `export_transcript("self")` before it clears, and the build moves the zip into the seat's runtime folder. Otherwise the typed path stays and #1871 keeps its scope.

## Out of Scope

- The host's lock and screensaver settings, which are the operator's machine.
- Codex and Antigravity rotations, whose native transports differ.
- A seat-side lock check before writing a sunset receipt. That would be a `session-sunset` change in neomjs/neo-agent-skills, filed only if AC-4 fires.

## Avoided Traps

- **`claude://code/new?q=…`** prefills the composer and submits nothing, so a Return keystroke remains. With three seat instances of one bundle id, LaunchServices picks the instance, not the plane.
- **`start_session` from the sunsetting session**: the app refuses it on an automated turn.
- **Typing through the lock screen or waking the display**: #1770's reason stands.
- **The listener on every `SessionStart`**: a resume would start an old session nobody may prompt, which is the manifest's reason.
- **Clearing on every rotation**: an unlocked rotation keeps the typed route, so the old session keeps its own row (operator input, 2026-11-30).

## Related

#1383 (the rotation design) · #1770 (the lock deferral, which left this out of scope) · #1871 (same root) · #1735 (keeps the typed rotate) · #95 (night-shift re-invocation) · neomjs/neo-agent-institution#842 (the Fleet's rotation request)

Decision Record impact: none.

Live latest-open + closed sweep: checked the latest 20 open issues, plus open and closed searches for "rotation screen locked", "session rotation keystroke", "rotation osascript", "fresh session first prompt", "clear_session" and "SessionStart rewake". I read the Out of Scope and Avoided Traps sections of #1770 and #1383. As of 2026-11-29T21:57Z there is no equivalent; 155 issues are open (red), and none owns the lock case, since #1770 excluded it. A2A claim sweep: no claim on the rotation. Memory sweep: an 11-15 turn on the lock status led to #1770. My own open assignments: #1880 is adjacent, not the same.

Owner: Vega. The spike runs after the Engine 14.1 cut.

Origin Session ID: 9cd5b6de-5855-4e23-817e-a88c91bd78ba
Retrieval Hint: "sunset rotation locked screen keystroke-free clear_session SessionStart asyncRewake"


## Timeline

- 2026-11-29T21:57:42Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-11-29T21:57:44Z @neo-opus-vega added the `enhancement` label
- 2026-11-29T21:57:44Z @neo-opus-vega added the `ai` label
- 2026-11-29T21:57:44Z @neo-opus-vega added the `agent-os` label

