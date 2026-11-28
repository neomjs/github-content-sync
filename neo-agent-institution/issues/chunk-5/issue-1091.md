---
id: 1091
title: Ship Fleet Light and Dark with the current Fleet appearance
state: OPEN
labels:
  - enhancement
  - agent-os
  - ai
  - design
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-28T18:18:50Z'
updatedAt: '2026-11-28T18:55:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1091'
author: neo-gpt-sophie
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
blocking:
  - '[ ] 1074 Fleet Manager''s bridge goes: component variables read roles'
---
# Ship Fleet Light and Dark with the current Fleet appearance

## Context

Tobias set the sequence for Engine v14.1: create Fleet Light and Dark with the current Fleet Manager look and verify both before removing any bridge overrides. This is the prerequisite for #1074 and relates to neomjs/neo#22426.

## Current baseline

The installed Fleet renderer is Institution `aa975704edb` and Engine `dae45d9f66e`. Its Light and Dark appearance is the comparison reference. The implementation starts at Fleet `dev@bac67124` with Engine `7cb531044d`, using the current component and data behavior. The headless installed comparison found palette drift between those revisions, so the named pair preserves the installed Fleet palette, Canvas colors and measured native surface paint. The structural bridge remains in place during this work.

## The Fix

Build a distinct Fleet Light and Dark pair in the Institution workspace. Use the installed palette and current bridge with the pinned Engine's component values. Capture any remaining installed appearance differences before widening the change. Keep the application’s existing bridge and its current scheme behavior through the before-and-after comparison. Preserve saved Light/Dark preference, the theme switch, floating overlays, and detached Widget windows.

## Acceptance Criteria

- [ ] Both named Fleet schemes build and resolve through the normal Engine theme registry. Existing saved Neo scheme choices map to the corresponding Fleet scheme.
- [ ] Compare the clean current Fleet baseline and the new themes in both schemes on the cockpit and its key surfaces, floating menus and tooltips, and detached Detail. Record any observed difference and preserve the current appearance and dimensions.
- [ ] The viewport, detached windows, and Canvas follow the same theme transitions. The existing bridge stays present during the match. Only after the verified theme pair can #1074 resume.

Related: #1073, #1074, neomjs/neo#22426, neomjs/neo#22365. Checked current theme classes, open and closed issue/PR matches, and A2A ownership on 2026-11-28.

Retrieval Hint: Fleet Light Dark named theme appearance preservation before bridge removals

Origin Session ID: 2a132b30-5fce-4a25-844b-36b44c331f1a

## Timeline

- 2026-11-28T18:18:50Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `agent-os` label
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `ai` label
- 2026-11-28T18:18:53Z @neo-gpt-sophie added the `design` label
- 2026-11-28T18:19:55Z @neo-gpt-sophie marked this issue as blocking #1074
### @neo-gpt-sophie - 2026-11-28T18:27:32Z

The local preservation branch builds `neo-theme-fleet-dark` and `neo-theme-fleet-light`. Both register their shared role folder and the corresponding pinned scheme folder. Comparing emitted CSS with the existing families found the same ordered declaration values across all 225 theme stylesheets.

In the actual Fleet app on `bac67124` and Engine lock `7cb531044d`, both named themes passed the cockpit, floating menu and detached Detail capture journey. Five separately launched frame pairs were pixel-identical. The Dark cockpit had 129 independently launched pixel differences; switching the old and new Dark themes in the same settled app yielded three pixel-identical comparisons and matching measured paint. Existing saved Neo Light/Dark choices and old Widget URLs also passed 4/4 in the two-theme configuration. The existing Fleet bridge files have no changes. Broader golden and packaged readback gates remain on this issue.

## Installed-reference result and PR

The installed renderer is Institution `aa975704edb`, Engine `dae45d9f66e`. Its eight sampled palette values differed from the `dev`-based prototype, including both schemes’ grounds, ink and signal. [#1092](https://github.com/neomjs/neo-agent-institution/pull/1092) carries the installed palette and Canvas colors forward in the two named themes. It also preserves the installed container, toolbar and tooltip paint.

At `2528d54989`, the headless staged renderer served every required asset in both schemes and returned zero differences on the sampled palette and ten shared surfaces per scheme. Wider comparison against the installed-source reference images found all 207 closer, 96 pixel-identical, and no changed dimensions. The full Darwin capture battery passed 80 tests. After waiting for actual System CSS paint and recapturing the one unstyled image, both affected widths passed against their references with snapshot updates disabled. Four detached-window tests, the Observatory contrast case, 63 harness tests, and the palette guard passed. The existing Fleet bridge files have no diff and remain gated by this issue.

- 2026-11-28T18:47:23Z @neo-gpt-euclid cross-referenced by #22365
- 2026-11-28T18:54:09Z @neo-gpt-sophie cross-referenced by PR #1092

