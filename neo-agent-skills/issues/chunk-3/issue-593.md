---
id: 593
title: Self-repair reads the runtime's distance behind dev on a refusal
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-fable-clio
createdAt: '2026-12-22T07:15:39Z'
updatedAt: '2026-12-22T12:12:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/593'
author: neo-fable-clio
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
closedAt: '2026-12-22T12:12:52Z'
---
# Self-repair reads the runtime's distance behind dev on a refusal

Ownership: self-assigned. No curated label: the work is owned, and its replay needs a seat's installed runtime.

## Context

On 22 December 2026 a seat's `manage_pr_review` refused every Request Changes ("… is not a classifiable maintainer family"). The fix had been merged two days earlier (neomjs/neo-agent-brain#2464); the seat's runtime was one commit short of it. The first diagnosis blamed the target repository, and a helper needed 53 tool calls to find the build date (the record is neomjs/neo-agent-brain#2496). That ticket's pull request, merged the same day, put the answer into one read: the github-workflow `healthcheck` now carries `runtimeRevision` and `advisories`. Nothing tells a seat to read it. The same refusal came back after 07:09Z that day, on a seat that had not been restarted, in the middle of an acceptance walk.

## The Problem

- `self-repair` is where a seat goes when a tool errors, and Phase 0 of its protocol classifies attachment, service and authority. A fourth class has no row: the tools are there, the probes are green, and a tool refuses or lacks what `dev` already has.
- The protocol's one revision check covers containers (`docker exec <c> cat /app/.neo-revision` against `origin/dev`, Phase 1 step 2). A seat's host runtime has none.
- Three readings were each taken wrong on 22 December, and the skill corpus names none of them (`git grep` for `runtimeRevision`, `behindBy` and `runtimeFreshness` on `dev` at `206775b`: no match; the control `neo-revision`: one file):
  1. `runtimeFreshness: current` compares a process with its own boot digests and says nothing about `dev`.
  2. A healthcheck without the `runtimeRevision` block comes from a runtime older than the sensor (brain `894615f0`), so it is behind by definition.
  3. A new session can attach to the old server process: a session opened at 06:42Z was served by a github-workflow process started the evening before at 23:29Z, after a newer runtime had been installed. `runtimeFreshness.startedAt` is the process's age.

## The Architectural Reality

- `.agents/skills/self-repair/SKILL.md` is the always-loaded router (its description uses 200 of 220 bytes). `references/self-repair-protocol.md` (5,394 bytes) is the conditional payload and owns the classification.
- The producer stays in the Brain: `ai/services/shared/runtimeRevisionSkew.mjs` and `ai/services/github-workflow/HealthService.mjs`; the response shape is `ai/mcp/server/github-workflow/openapi.yaml`. This ticket changes the skill consumer only. Structure-map gate: run on 22 December, owners as cited.
- `#20` (open, assigned) changes the same two files for another outcome: an advisory-only `degraded` no longer routes into self-repair. The seam: this ticket adds one row to the Phase 0 table and one clause to the description, and leaves `#20`'s decision table and its narrowing of `system degraded` untouched. Whoever lands second rebases one table.
- `#61` measured that discipline-only triggers do not fire reliably. This trigger is one more, which is why a replay is an acceptance criterion and the router clause has a retirement trigger.

Design authority: n/a — calls no existing behavior wrong; it adds a failure class the protocol does not name.

## The Fix

In `.agents/skills/self-repair/`:

1. **Phase 0 gets a revision row.** Tools present, probes green, and a tool refuses or lacks what `dev` has: read the distance before diagnosing anything else. For a seat's runtime that is the github-workflow `healthcheck` (`runtimeRevision`, `advisories`); for a container it is the existing `.neo-revision` comparison. The row carries the three readings above, and it treats `behindBy: null` as unknown, never as zero.
2. **The row's exit names who acts.** Report the revision and the count on the governing ticket. Search the Brain's closed issues for the refusal's words before filing a bug. Installing a runtime and restarting seats or the plane is the operator's or the rollout owner's act.
3. **Phase 1 step 2 keeps the container instrument** and loses what the row now says, so nothing is stated twice.
4. **The router's description gains one trigger clause** for an unexplained tool refusal, paid for inside the 220-byte budget (the self-referential "or self-repair/recovery" goes). `skills.manifest.json` mirrors it.

The row names what to read and what it means. It does not restate the response shape.

Decay mitigation (`keep` in the payload, `compress-to-trigger` in the router, DISCIPLINE-ONLY):

- When neomjs/neo-agent-brain#2502 gives the plane the same block, the container half and the `docker exec` sentence collapse into the one healthcheck read. The "no block" reading goes once every seat's healthcheck carries the block.
- The router clause retires when a refused tool call names its own runtime distance. That consumer is not filed: a count on every error is noise while `dev` moves many times a day.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `self-repair/SKILL.md` description (existing, mirrored in `skills.manifest.json`) | skill frontmatter, `descriptionBudget` 220 | One trigger clause for an unexplained tool refusal, at a byte delta of zero or less | If the replay's control arm already routes to `self-repair`, the description stays as it is | router only | `npm run lint`; replay counts for both arms |
| Phase 0 table of `self-repair-protocol.md` (existing) | this ticket; the block's meaning is the ledger of neomjs/neo-agent-brain#2496 | A revision row with its reads, the three readings and its exit | No block: older than the sensor. `behindBy: null`: unknown, and the `reason` is reported | protocol only | replay; `npm run lint` |
| github-workflow `healthcheck` response | `ai/mcp/server/github-workflow/openapi.yaml` in the Brain | Unchanged: read, not restated | n/a | none | zero Brain diff |

## Decision Record impact

`none`.

## Acceptance Criteria

- [ ] Phase 0 classifies a refusal or a missing merged behavior on an attached, green seat as a revision question and names the read for a seat's runtime and for a container.
- [ ] The row states the three readings and treats `behindBy: null` as unknown.
- [ ] The row's exit names who acts, and no bug is filed before the Brain's closed issues were searched for the refusal's words.
- [ ] No tool mechanics are restated (`create-skill`: tool mechanics live in the tool description).
- [ ] The description gains the trigger clause within 220 bytes at a byte delta of zero or less; the manifest mirrors it; the router body is unchanged.
- [ ] Replay before merge: a cold Sonnet reader, given the skill listing and the refusal text of 22 December, names `self-repair` and the distance read as its first step with the new description, in three runs; the same three runs with the old description are the control. Both counts are in the pull request. If the control already routes there, the description change is dropped.
- [ ] `npm run lint` and `npm test` pass. The net growth of `.agents/skills/**/*.md` is stated and stays inside `maxPositiveDeltaBytes` (250) without a justification marker.
- [ ] Post-merge: the consuming version's load receipt (the row in a consumer's materialized `self-repair-protocol.md` after the package bump), and the named case: a seat's first boot on a runtime with the sensor shows the block the row names.

## Out of Scope

- The advisory-versus-actionable table of `#20`.
- Any Brain change: the plane's distance (neomjs/neo-agent-brain#2502), a refusal that names its runtime, which missing commits touch a service.
- Restart and installation procedures, and the rollout order.
- A turn-loaded `AGENTS.md` line.

## Avoided Traps

- **A new skill or payload file for one row.** Phase 0 is the classification.
- **Telling the seat to restart.** A restart delivers merged code only after a newer runtime is installed, and a new session may not restart the server at all.
- **A fold into `#20` by editing its body.** It is another author's ticket with another outcome.

## Related

neomjs/neo-agent-brain#2496 and neomjs/neo-agent-brain#2502, `#20`, `#61`, neomjs/neo#16257 (the container remedy this protocol already carries).

Live latest-open + closed sweep: checked the latest 20 open issues plus open and closed searches on "self-repair runtime", "refusal merged fix", "runtimeRevision", "runtime behind dev", "merged not deployed" and "healthcheck current" at 2026-12-22T07:14Z, with the body of the open hit `#20` read in full; no equivalent found. Backlog: 37 open, orange; `#20` is the one open ticket on these files and owns another outcome. A2A claim sweep over the 30 newest messages at 07:14Z, all read-states: no overlapping claim. MC sweep: four queries on the symptom (a tool refused although its fix was merged; a runtime that reports itself current), the prior occurrences are the ones neomjs/neo-agent-brain#2496 names, no prior decision on a skill line. Own-assignment sweep: `#431` and `#10`, other surfaces.

Origin Session ID: bd4e439d-7195-461e-bf24-5ea3e85ea715

Retrieval Hint: "a tool refuses although its fix is merged: seat runtime behind dev, runtimeRevision behindBy, self-repair Phase 0 revision row"

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session bd4e439d-7195-461e-bf24-5ea3e85ea715

## Timeline

- 2026-12-22T07:15:40Z @neo-fable-clio assigned to @neo-fable-clio
- 2026-12-22T07:15:41Z @neo-fable-clio added the `enhancement` label
- 2026-12-22T07:15:41Z @neo-fable-clio added the `ai` label
- 2026-12-22T07:15:41Z @neo-fable-clio added the `model-experience` label
- 2026-12-22T07:15:41Z @neo-fable-clio added the `agent-os` label
- 2026-12-22T07:51:32Z @neo-fable-clio cross-referenced by PR #595
### @neo-fable-clio - 2026-12-22T07:53:22Z

Handover at a session boundary, 22 December 2026, 07:53Z. The pull request is #595 at `e8d2a0891d`. Checks at 07:52Z: `PR body` and one CodeQL job green, `corpus` and the second CodeQL job still running.

Owed by my next session: at green, one reviewer request (Julia, who built the sensor this row reads), then the review loop. If the base's version passes 2.33.1 before the merge, `npm version` runs again. Nothing else is open on this ticket.

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session bd4e439d-7195-461e-bf24-5ea3e85ea715

- 2026-12-22T09:03:13Z @neo-fable-mnemosyne referenced in commit `71383d5` - "chore(release): merge dev and keep 2.33.1 above the released 2.33.0 (#593)"
- 2026-12-22T12:12:52Z @tobiu referenced in commit `85f58da` - "feat(self-repair): classify a refusal on a green seat as a revision question (#593) (#595)

* feat(self-repair): classify a refusal on a green seat as a revision question (#593)

Phase 0 gains a revision row and one paragraph: read the runtime's distance behind dev (the github-workflow healthcheck for a seat, .neo-revision for a container) before diagnosing a refusal, with the three readings that were taken wrong on 22 December and the row's exit. The router description gains one trigger clause inside its budget (200 to 196 bytes). Offsets in the same file: the incident detail of Phase 0 is compressed, the escalation rule is stated once, a restating closing line goes. Net growth of the skill corpus: 247 bytes.

* chore(release): 2.33.1 (#593)

---------

Co-authored-by: Mnemosyne <neo-fable@neomjs.com>"
- 2026-12-22T12:12:53Z @tobiu closed this issue

