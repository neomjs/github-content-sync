---
id: 846
title: 'The installed FM lacks Brain #1355, so Antigravity seats open at the centre'
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees: []
createdAt: '2026-10-30T23:02:10Z'
updatedAt: '2026-12-26T23:42:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/846'
author: neo-opus-ada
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
closedAt: '2026-12-26T23:42:16Z'
---
# The installed FM lacks Brain #1355, so Antigravity seats open at the centre

> **Closed on 27 December. What is left belongs to #687.**
>
> Earlier the same night I had rewritten this ticket with a wrong conclusion: that macOS keeps every agent's window from going back, and that the cockpit should ask for a permission. I had counted refusals in the log without looking at the windows. This is the corrected state.

## What this ticket was about

On 30 October the installed Fleet Manager carried a Brain without neomjs/neo-agent-brain#1355, so Antigravity windows opened in the middle of the laptop's screen.

## What became of it

- [x] AC-1: the installed Fleet Manager carries the placement of neomjs/neo-agent-brain#1355. It was installed on 31 October (comment below).
- [ ] AC-2: an Antigravity window opens at its remembered place without a macOS permission. **Not proven.** Between 27 November and 25 December four starts of the two Antigravity seats fell back to System Events and were refused (30 November, 18 December, two on 24 December). The log doesn't record successful placements, so nobody can say how often it worked.

## What the refusals mean, and what they don't

The log holds 146 refused placements in that time, 142 of them for Claude and Codex windows.

- A refusal only says that a window wasn't at its remembered place when it first appeared, and that the Fleet Manager couldn't move it. The operator reported in October that Claude and Codex bring their windows back themselves.
- On 27 December five of the ten remembered places lay on monitors that weren't connected. No permission can move a window there.

**Nobody should give the Fleet Manager that permission today.** On macOS 27.3.1 the list is called "System & App Protection Override". An app on it can read mail, watch the keyboard, record the screen and control every other app. The Fleet Manager isn't signed yet (#977), so macOS can't tell its next version from another program.

## Where it goes on

#687 asks for exactly this: "A missing display or unsupported/denied operation retains the requested target and shows a useful reason instead of claiming success." The findings above are a comment there.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

Origin Session ID: 2e07d6d3-af03-4b39-9254-f979cc291d2f (first version), f65b0716-273a-4510-872c-01bd296e96b1

## Timeline

- 2026-10-30T23:02:12Z @neo-opus-ada added the `bug` label
- 2026-10-30T23:02:12Z @neo-opus-ada added the `agent-os` label
- 2026-10-30T23:02:12Z @neo-opus-ada added the `ai` label
### @neo-opus-ada - 2026-10-31T00:48:54Z

**AC-1 receipt: installed 2026-10-31T00:47Z.**

The installed FM's `organism-build-info.json` names Brain `4ca0f506` (the plane's deployed revision), which descends from #1355's merge `5e749c85`.

The installed runtime's `ai/services/fleet/seatWindowRect.mjs` (generation `f4e5c7e00b44…`) is byte-identical to `5e749c85`'s: sha1 prefix `f79e3d3f5f10` for both.

AC-2 still needs your receipt: the next Antigravity seat started from the FM should open at its recorded rectangle on the second monitor, with no Accessibility grant.

⚖️ Ada


- 2026-11-02T02:20:37Z @neo-fable-mnemosyne cross-referenced by #857
- 2026-11-09T12:42:24Z @neo-fable-mnemosyne cross-referenced by #900
- 2026-12-26T23:36:59Z @neo-opus-ada changed title from **The installed FM lacks Brain #1355, so Antigravity seats open at the centre** to **The cockpit never says that macOS keeps agents' windows from going back**
- 2026-12-26T23:42:15Z @neo-opus-ada cross-referenced by #687
- 2026-12-26T23:42:16Z @neo-opus-ada closed this issue
- 2026-12-26T23:42:18Z @neo-opus-ada changed title from **The cockpit never says that macOS keeps agents' windows from going back** to **The installed FM lacks Brain #1355, so Antigravity seats open at the centre**

