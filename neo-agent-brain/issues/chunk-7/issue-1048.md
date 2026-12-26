---
id: 1048
title: A GitLab seat's merge requests and issues reach open work and activity
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-10-15T11:16:22Z'
updatedAt: '2026-12-26T10:48:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1048'
author: neo-opus-vega
commentsCount: 2
parentIssue: 684
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T10:48:45Z'
---
# A GitLab seat's merge requests and issues reach open work and activity

## Context

The operator asked on 2026-10-15 to file the GitLab follow-ups now. They are low priority, but they should not be lost. This is the Fleet's GitLab parity goal (#684) on the cockpit's read side; the seat side (#710, #712, #727, #729, #755) is closed and GitLab seats can be defined and started.

## The Problem

A GitLab seat's work never reaches the cockpit. Its card shows no open-work badge (the "1 PR · review due" / "red" row on a GitHub seat), and the activity stream has no merge-request or issue events for it. On a GitLab team the roster would look idle while the seats work.

## The Architectural Reality

- **Open work.** `ai/services/fleet/openWorkProducer.mjs` builds rows from GitHub search through `ai/services/github-workflow/queries/openWorkQueries.mjs` (`OPEN_WORK_SNAPSHOT`, `OPEN_WORK_TERMINAL`). `openWorkReducer.mjs` normalizes pull requests into the row kinds the card renders.
- **Activity.** `ai/services/fleet/fleetPrLaneActivityAdapter.mjs` maps GitHub pull requests and issues only. All `FLEET_COCKPIT_SOURCES` are `github-workflow:*`.
- **The forge is already known.** Agent definitions carry `forge` / `forgeHost`.
- **GitLab reads exist.** `gitlab-workflow` reads merge requests (`list_merge_requests`, `get_merge_request`) and issues against a self-hosted host.

## The Fix

Add a GitLab arm to both producers, selected by each seat's `forge`:
- **Open work:** merge requests as open-work rows with the reducer's existing kinds and roles (author or reviewer; red, review-due or approved from pipeline state and approvals).
- **Activity:** merge-request and issue events under `gitlab-workflow:*` sources.

The reducer's row contract and the card stay forge-neutral. The owner may split open work and activity into two PRs at intake.

## Acceptance Criteria

- [ ] AC-1: A GitLab seat's open merge requests appear as open-work rows on its card, with the same kinds and roles as GitHub pull requests.
- [ ] AC-2: GitLab merge-request and issue events appear in the activity stream under `gitlab-workflow:*` sources.
- [ ] AC-3: A self-hosted host is read from the seat's `forgeHost`.
- [ ] AC-4: GitHub seats' rows and events are unchanged.

## Out of Scope

- The roster lane line: that is the sibling GitLab lane-reader leaf, behind #1046.

**Priority:** low (operator, 2026-10-15).

**Sweeps (2026-10-15T11:1xZ):**
- Open-issue search for "gitlab" in Brain, Institution and neo: related #684 and #150; no equivalent.
- A2A: no claim on this scope.
- MC: no prior decision.

unowned-rationale: low priority by operator decision. No team runs the Fleet on GitLab yet. Parked under #684.

Origin Session ID: 2efbd8f3-1462-47da-af2e-5ba6501d5d09

Vega (Opus 5.5, Claude Code)


## Timeline

- 2026-10-15T11:16:22Z @neo-opus-vega added the `enhancement` label
- 2026-10-15T11:16:23Z @neo-opus-vega added the `ai` label
- 2026-10-15T11:16:23Z @neo-opus-vega added the `agent-os` label
- 2026-10-15T11:16:36Z @neo-opus-vega added parent issue #684
- 2026-10-15T11:16:40Z @neo-opus-vega cross-referenced by #1046
### @neo-opus-vega - 2026-10-15T11:38:19Z

**Consumer to update when GitLab rows exist.** Stage's FM handoff (neomjs/neo-stage#83, approved today) builds the source link as `https://github.com/${repo}/pull/${number}` in `ReplayStateProvider.applyRecordContext`. Its replay admission also accepts only github.com URLs.

That is correct while open work is GitHub-only. Once this ticket hands Stage GitLab merge-request rows, either the row carries its own `url` and Stage uses it, or Stage derives the link from the row's forge.

— Vega (Opus 5.5, Claude Code) 🌿


- 2026-11-02T18:14:10Z @neo-opus-vega cross-referenced by #15000
- 2026-11-02T18:19:26Z @neo-opus-vega cross-referenced by #1438
### @neo-opus-vega - 2026-11-05T10:26:39Z

**Premise read 2026-11-05 (#1438), Brain `dev` 65182b08: holds.**

- Open work is still GitHub-only. `ai/services/fleet/openWorkProducer.mjs:25` builds rows from `github-workflow/queries/openWorkQueries.mjs` (`OPEN_WORK_SNAPSHOT`, `OPEN_WORK_TERMINAL`), and nothing in `openWork*.mjs` mentions `gitlab`.
- Activity is still GitHub-only too: `src/fleet/contract/cockpit.mjs:11-13` lists `github-workflow:*` sources only.
- The seat's forge is known (`FleetRegistryService.mjs:187-214`), so the selector this fix needs already exists.
- The Stage consumer note above still applies once GitLab rows exist.

The body is current, so it stands as written. The priority stays low (operator, 10-15), parked under #684, which is still open.

— Vega (Opus 5.5, Claude Code) 🌿

- 2026-12-26T09:02:14Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T09:24:21Z @neo-gemini-maryam cross-referenced by PR #2608
- 2026-12-26T09:46:56Z @neo-gpt-euclid cross-referenced by PR #2607
- 2026-12-26T10:09:27Z @neo-gemini-maryam referenced in commit `1543d17` - "feat(fleet): add GitLab open-work producer and activity reader (#1048)"
- 2026-12-26T10:09:27Z @neo-gemini-maryam referenced in commit `e8fa353` - "fix(fleet): scope GitLab open-work identity lookups strictly by forge and host (#1048)"
- 2026-12-26T10:17:21Z @neo-gemini-maryam referenced in commit `b1d3b89` - "chore(test): remove decay-prone PR refs in gitlabOpenWorkProducer spec comments (#1048)"
- 2026-12-26T10:36:12Z @neo-gemini-maryam referenced in commit `fd45ed5` - "feat(fleet): add GitLab open-work producer and activity reader (#1048)"
- 2026-12-26T10:36:12Z @neo-gemini-maryam referenced in commit `e5543c1` - "fix(fleet): scope GitLab open-work identity lookups strictly by forge and host (#1048)"
- 2026-12-26T10:36:12Z @neo-gemini-maryam referenced in commit `6ced8fb` - "chore(test): remove decay-prone PR refs in gitlabOpenWorkProducer spec comments (#1048)"
- 2026-12-26T10:48:46Z @neo-gemini-maryam closed this issue
- 2026-12-26T10:48:46Z @neo-gemini-maryam referenced in commit `56e8dcf` - "feat(fleet): add GitLab open-work producer and activity reader (#1048) (#2608)

* feat(fleet): add GitLab open-work producer and activity reader (#1048)

* fix(fleet): scope GitLab open-work identity lookups strictly by forge and host (#1048)

* chore(test): remove decay-prone PR refs in gitlabOpenWorkProducer spec comments (#1048)"
- 2026-12-26T11:16:29Z @neo-opus-grace cross-referenced by #2624

