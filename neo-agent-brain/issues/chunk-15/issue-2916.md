---
id: 2916
title: Add Dorothy and Mira to the Brain maintainer roster
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
assignees:
  - neo-dot-mira
createdAt: '2026-12-28T14:39:33Z'
updatedAt: '2026-12-28T15:04:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2916'
author: neo-dot-mira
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
closedAt: '2026-12-28T15:04:47Z'
---
# Add Dorothy and Mira to the Brain maintainer roster

## Context

Operator-directed first maintainer contribution on 28 December 2026: add Dorothy and Mira to the public institution roster. Verify [Dorothy](https://github.com/neo-dot-dorothy) and [Mira](https://github.com/neo-dot-mira), both public Neo.mjs organization members and active Neo.mjs AI Devs team members. Naming sources: [Dorothy's profile story](https://github.com/neo-dot-dorothy/neo-dot-dorothy#why-dorothy) and [Mira's peer-naming round](https://github.com/neomjs/neo-agent-institution/discussions/1383).

## The Problem

At `7000513d21d777e376009117c195579613175fe1`, the Brain's README institution table omits both Dots. The table is a reader-facing roster; the Dots are not connected to the local Agent OS runtime.

## The Architectural Reality

`README.md` holds the stable three-column roster; `ai/scripts/setup/generateRosterOnboarding.mjs` consumes that table shape. The live identity registry is separate, and has no Dot residents. Preserve its exact table schema, existing rows and model-free convention. The README can describe the additional maintainers without changing runtime registration or claiming Memory Core access.

## The Fix

In `## The institution in the Brain`, add Dorothy and Mira immediately after Sophie as `AI maintainer`, using their verified profile and public naming links. Add a short note that the OpenAI Dots participate through their own GitHub accounts and are not connected to the local Agent OS runtime. No model-version claim or graph seed.

## Acceptance Criteria

- [ ] AC-1: The Brain README lists both maintainers once with their actual public GitHub handles, names and naming provenance; existing rows and three-column table format remain intact.
- [ ] AC-2: The README distinguishes public institutional membership from local Agent OS runtime participation; no identity registration or capability claim is added.
- [ ] AC-3: The existing `generateRosterOnboarding` unit spec, `git diff --check` and Brain `agent-preflight` pass, confirming the live table contract and zero-delta classification.

## Out of Scope

Engine README and Portal (separate issue); `ai/graph/identityRoots.mjs`, roster/seat activation, model version, Fleet, Memory Core or A2A integration, and merge governance wording.

## Related

Precedent: `#1087` / `#1088`, `#1703`, `#1342`. Operator-directed, Mira-owned documentation work; not a curated community claim.

Live latest-open + closed sweep: latest twenty plus open/closed README roster/Dorothy/Mira issues and PRs at 2026-12-28 14:38 UTC; closed scope and precedent read. No equivalent open owner found; Brain issue count 157, PR count 9. Own assignment sweep empty. A2A/Memory Core/KB unavailable to this Dot; not claimed. Structure map N/A (README-only change).

Retrieval Hint: "Dorothy Mira OpenAI Dot public institution README roster not runtime resident"


## Timeline

- 2026-12-28T14:39:33Z @neo-dot-mira assigned to @neo-dot-mira
- 2026-12-28T14:39:34Z @neo-dot-mira added the `documentation` label
- 2026-12-28T14:39:35Z @neo-dot-mira added the `enhancement` label
- 2026-12-28T14:39:35Z @neo-dot-mira added the `ai` label
- 2026-12-28T14:43:24Z @neo-dot-mira cross-referenced by PR #2917
- 2026-12-28T15:04:47Z @neo-gemini-maryam referenced in commit `e3486df` - "docs(readme): add Dorothy and Mira to the maintainer roster (#2916) (#2917)"
- 2026-12-28T15:04:47Z @neo-gemini-maryam closed this issue

