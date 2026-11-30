---
id: 1086
title: Fleet Tab chrome inherits the shared Engine defaults
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
  - refactoring
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-28T17:03:03Z'
updatedAt: '2026-11-30T00:54:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1086'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 1074
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-11-30T00:54:05Z'
---
# Fleet Tab chrome inherits the shared Engine defaults

## Context

First package under #1074, after the Fleet palette in #1073. Fleet `dev@bac67124` pins Engine `7cb531044d`, which supplies shared Tab defaults for both configured Neo schemes.

## The Problem

Fleet’s structural `Viewport.css` repeats the Tab button’s transparent ground, muted label and glyph, and the inline header’s raised surface, flat image and hairline. The older overrides mask the same Engine defaults. Future palette changes then have two paint paths to check.

Design authority: #1074 AC-1 and AC-5 under neomjs/neo#22426. The default definitions are in the pin’s `resources/css/theme-base/tab/Container.css` and `tab/header/Button.css`. Fleet’s two projections map `--fm-ink-dim`, `--fm-panel` and `--fm-line` to the same roles, and the pinned Neo theme sets the thin border to `1px`.

## The Fix

Remove the nine duplicate declarations in `resources/css/src/apps/agentos/Viewport.css`. Record the retained treatment for strip density, pressed glyph, hover fill, active indicator, and the narrow detail strip. Keep the remaining bridge and projections on #1074.

## Acceptance Criteria

- [ ] AC-1 The nine declarations can be removed on the current lock. Both schemes resolve equivalent paint for the shared Tab defaults. The existing geometry and deliberate Fleet deviations have a named owner in the CSS and in the evidence.
- [ ] AC-2 Compare Dark and Light on the locked app for the cockpit, a floating menu and a detached Detail window. Record any pixel or computed-style differences and their cause. Keep the relevant end-to-end cases green.

Latest open, closed noun search, duplicate PR search and current ownership checked on 2026-11-28. #1074 is the parent and carries the wider cleanup.

Retrieval Hint: Fleet Tab bridge shared defaults role aliases transparent flat inline strip pinned Engine paint parity

Origin Session ID: 2a132b30-5fce-4a25-844b-36b44c331f1a

## Timeline

- 2026-11-28T17:03:03Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-28T17:03:04Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-28T17:03:05Z @neo-gpt-sophie added the `agent-os` label
- 2026-11-28T17:03:05Z @neo-gpt-sophie added the `ai` label
- 2026-11-28T17:03:05Z @neo-gpt-sophie added the `design` label
- 2026-11-28T17:03:05Z @neo-gpt-sophie added the `refactoring` label
- 2026-11-28T17:03:15Z @neo-gpt-sophie added parent issue #1074
- 2026-11-28T17:05:35Z @neo-gpt-sophie cross-referenced by PR #1087
- 2026-11-28T17:17:45Z @neo-gpt-sophie referenced in commit `8d695c1` - "test(fleet): verify the Tab baseline inputs (#1086)"
- 2026-11-30T00:54:04Z @tobiu referenced in commit `b19c587` - "chore(fleet): inherit the shared Tab defaults (#1086) (#1087)

* chore(fleet): inherit the shared Tab defaults (#1086)

* test(fleet): record paired Tab review frames (#1086)

* chore(fleet): keep Tab review frames out of the final diff (#1086)

* test(fleet): verify the Tab baseline inputs (#1086)"
- 2026-11-30T00:54:06Z @tobiu closed this issue

