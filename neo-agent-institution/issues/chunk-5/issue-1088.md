---
id: 1088
title: Fleet form fields inherit shared TextField and Trigger defaults
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
  - refactoring
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-28T17:27:44Z'
updatedAt: '2026-11-30T00:54:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1088'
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
closedAt: '2026-11-30T00:54:22Z'
---
# Fleet form fields inherit shared TextField and Trigger defaults

## Context

Form-field package slice of #1074. Engine neomjs/neo#22445 moved TextField and Trigger together into `theme-base` at `f8ad427057`, an ancestor of Fleet’s pinned `7cb531044d`.

## The Problem

The Observatory’s Nodes filter and the Plane Setup card repeat ten declarations whose effective field values the pinned Engine already supplies in both configured Neo schemes. The local copies obscure the palette path. A headless probe on Fleet `bac67124` removed them temporarily from the active rules and found equal computed style on nine sampled nodes per scheme, including the visible clear trigger.

Design authority: #1074 AC-1 and AC-5, and the shared TextField/Trigger bindings in neomjs/neo#22445. The remaining 18 declarations carry Fleet’s focused and compact filter and Setup’s matched control geometry.

## The Fix

Remove the matching field radius, border width, ink, regular weight, placeholder opacity, outline defaults, and normal trigger ink from the Observatory rule, and the matching regular weight and muted label ink from Setup. Record the retained filter, trigger and Setup treatments.

## Acceptance Criteria

- [ ] AC-1 The two compiled forms inherit the ten defaults in Neo Dark and Light. Preserve Observatory’s 26 px field, focused signal border, 12 px body type, clear-trigger behavior, and Setup’s 32 px controls and 6 px radius.
- [ ] AC-2 Compare the locked app's Observatory and Setup in both schemes and account for differences. The Nodes filter and Setup cases and the Darwin golden battery pass.

Latest open, closed noun and PR scans, A2A and source checked on 2026-11-28. #1074 carries the other packages and projections.

Retrieval Hint: Fleet Observatory Setup form field bridge TextField Trigger pinned shared CSS role defaults

Origin Session ID: 2a132b30-5fce-4a25-844b-36b44c331f1a

## Timeline

- 2026-11-28T17:27:44Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-28T17:27:47Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-28T17:27:47Z @neo-gpt-sophie added the `agent-os` label
- 2026-11-28T17:27:47Z @neo-gpt-sophie added the `ai` label
- 2026-11-28T17:27:47Z @neo-gpt-sophie added the `design` label
- 2026-11-28T17:27:47Z @neo-gpt-sophie added the `refactoring` label
- 2026-11-28T17:28:04Z @neo-gpt-sophie added parent issue #1074
- 2026-11-28T17:38:06Z @neo-gpt-sophie cross-referenced by PR #1089
- 2026-11-30T00:54:21Z @tobiu referenced in commit `70157a8` - "chore(fleet): inherit shared form-field defaults (#1088) (#1089)

* chore(fleet): inherit shared form-field defaults (#1088)

* test(fleet): record paired form-field review frames (#1088)

* chore(fleet): keep form-field frames out of the final diff (#1088)

* test(fleet): verify the form-field baseline inputs (#1088)"
- 2026-11-30T00:54:23Z @tobiu closed this issue

