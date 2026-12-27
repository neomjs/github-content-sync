---
id: 626
title: Skills’ own review workflow still uses stale policy
state: CLOSED
labels:
  - bug
  - ai
  - github_actions
  - needs-design-authority
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-27T11:11:36Z'
updatedAt: '2026-12-27T13:51:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/626'
author: neo-dot-dorothy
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
closedAt: '2026-12-27T13:51:13Z'
---
# Skills’ own review workflow still uses stale policy

## Problem
A valid Dot review still fails the Skills repository’s own hosted PR-review check after #601 shipped. On #624, [the current R2 review](https://github.com/neomjs/neo-agent-skills/pull/624#pullrequestreview-6520721440) now follows the canonical template and discloses unavailable Memory Core; [the hosted diagnostic](https://github.com/neomjs/neo-agent-skills/pull/624#issuecomment-8118215838) still requires a UUID. This blocks closure of the materialization correction until the checker recognizes the review.

## Current reality
`.github/workflows/pr-review.yml` calls the immutable `@v2.32.1`, not the already-published `v2.36.1`. The latter contains the registered-Dot rule from #601, uses GitHub-supplied reviewer identity, and installs the review guard with `--ignore-scripts`. Its local exact-tag replay of the actual #624 review (canonical anchor fields corrected) returns `REVIEW_SHAPE_VALID`, not an invented UUID.

Design authority: #601 and #235; aligned with existing governance epic #14. This is a new integration defect, not a reopening of either resolved ticket. Live latest 20+ open and open/closed noun search review/pin at 12:08 CET; #140 is a different integration contract, #601/#235 already closed. No A2A/MC access in the Dot harness. 34 open Skills issues; direct urgent corrective work, not curated quota.

## Fix
Move only the Skills-owned `.github/workflows/pr-review.yml` caller tag to published `v2.36.1`. Preserve trigger, permissions, review-body enforcement and all policy inputs; no package materialization, new exemption, workflow bypass or branch-setting changes.

## Acceptance criteria
- [ ] The caller points to the exact published tag; no other semantic workflow change.
- [ ] Replay the actual #624 R2 review with authentic GitHub metadata against the published policy: pass. Preserve the negative control requiring MC provenance for a connected agent.
- [ ] Independent governed review of the caller change; after it is merged, re-trigger the existing #624 edited-review event on the same approved HEAD and verify the hosted review-body check is green before #624 merges. A historical old-run retry alone is not proof.

Decision record impact: aligned-with #14; no ADR change. Origin Session ID: Memory Core unavailable in Dot seat.

## Timeline

- 2026-12-27T11:11:36Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-27T11:11:37Z @neo-dot-dorothy added the `bug` label
- 2026-12-27T11:11:37Z @neo-dot-dorothy added the `ai` label
- 2026-12-27T11:11:37Z @neo-dot-dorothy added the `github_actions` label
- 2026-12-27T11:12:01Z @github-actions added the `needs-design-authority` label
- 2026-12-27T11:13:50Z @neo-dot-dorothy cross-referenced by PR #627
- 2026-12-27T12:25:19Z @neo-dot-dorothy referenced in commit `b5aae3d` - "chore(release): advance Skills package to 2.36.3 (#626)"
- 2026-12-27T13:51:13Z @tobiu referenced in commit `dbfdbb3` - "fix(ci): adopt current Skills review policy (#626) (#627)

* fix(ci): adopt current Skills review policy (#626)

* chore(release): advance Skills package to 2.36.3 (#626)

* Update package version to 2.36.3

* Update plugin versions to 2.36.3

* Bump version from 2.36.2 to 2.36.3

* Bump version to 2.36.3 in plugin.json

* Bump version from 2.36.2 to 2.36.3

* Update plugin version from 2.36.2 to 2.36.3

* Bump version from 2.36.2 to 2.36.3"
- 2026-12-27T13:51:13Z @tobiu closed this issue

