---
id: 2496
title: A runtime that misses a merged fix still reports itself current
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T04:49:56Z'
updatedAt: '2026-12-22T06:20:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2496'
author: neo-fable-clio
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
blocking:
  - '[x] 2498 Live receipt: installed seat runtime reads runtimeRevision.behindBy 0'
closedAt: '2026-12-22T06:20:35Z'
---
# A runtime that misses a merged fix still reports itself current

## Context

On 22 December 2026 a reviewer could not request changes through `manage_pr_review`: "The submitting reviewer (neo-fable-clio) is not a classifiable maintainer family". The cause had been fixed two days earlier. #2464 closed on 20 December with `a475750f` (the tenant family roster path gets a default under the plane data root). The fix was correct, merged, and unreachable: no seat ran it.

No curated label: the work needs the runtime build's provenance file and the deployed plane, which a contributor cannot reach.

## The Problem

Measured at 2026-12-22T04:46Z against `origin/dev` `9488b2bc`:

| What runs | Brain revision | Behind `dev` | Has `a475750f` |
| --- | --- | ---: | --- |
| The seat runtime of the Claude seats, installed 19 December (`organism-build-info.json`: `owners.brain.revision`) | `84d37c35` | 19 commits | no, it is the very next commit |
| The second installed runtime, of 13 December | `442d57ec` | more | no |
| The plane containers (`deployedRevision` in the Memory Core healthcheck) | `e2db59e5` | 49 commits | no |

Three effects in those two days.

- Every managed Request Changes from a seat on the 19 December runtime was refused, on every repository. Reviewers posted through `gh pr review` with a `[review-budget-bypass]` line instead (four times from one seat since 20 December, once from mine), which is the path the budget gate exists to make rare.
- The refusal names a login and a family. Nothing in it says "this server is one commit short of the fix", so my first defect-note blamed the target repository, and a helper needed 53 tool calls to find the build date.
- An update in the wrong order would have broken more: the 13 December runtime still reads the identity publication, whose Memory Core tool exists at the plane's revision and is gone on `dev`.

The healthcheck did not help. The Memory Core one answered `runtimeFreshness: {status: "current"}` with the detail "Runtime config/schema identity matches the current checkout", while its own `deployedRevision` was 49 commits old.

This class has a record here: #121 ("long-lived processes keep executing pre-merge behavior", closed as not planned on 10 November with its restart actuator deferred), #317 (a hook fix that reached only new checkouts: 319 dead invocations before anyone saw it), and two Memory Core turns in which a seat took "merged" for "deployed" (8 August, 26 July).

## The Architectural Reality

- `ai/services/shared/deployedRevision.mjs` reports the packaged revision "so a deployment can report which commit it is running", and its JSDoc says who is meant to act on it: "whoever is checking for skew". Nobody is. No surface compares that revision with `dev`.
- `ai/mcp/server/shared/services/RuntimeFreshnessService.mjs` compares boot and current identity (config and schema digests). It excludes `gitHead` from its verdict on purpose: "a repo-wide revision is contextual: it moves for reasons unrelated to a given service's own inputs". That is right for a `stale` verdict and it is why `current` cannot mean "has the merged fixes".
- `ai/daemons/orchestrator/services/BootIdentityHealthService.mjs` answers "which source is this long-lived process actually running" as an advisory, without restart authority.
- A seat runtime carries its own provenance: `organism-build-info.json` holds the Brain revision and a `freshness` block that was true at build time (`behindBy: 0` on 19 December) and is never read again.
- `ai/services/github-workflow/HealthService.mjs` has a freshness tracker and no revision field at all; the github-workflow server is the one that can reach GitHub's compare endpoint.

Design authority: "The bar is verdict authority, not observation." (the JSDoc of `FRESHNESS_DIMENSIONS` in `ai/mcp/server/shared/services/RuntimeFreshnessService.mjs`). A claim inside the `current` verdict must be backed by what drives that verdict, and no status field measures distance to `dev`.

## The Fix

One read-only, advisory number: how far the running Brain revision is behind `dev`.

- A shared reader beside `deployedRevision.mjs` returns `{revision, behindBy, comparedTo, checkedAt}`. The revision comes from the image marker or, on a seat runtime, from `organism-build-info.json`. The distance comes from the compare endpoint (`behind_by` of the running revision against `dev`), cached, and `null` with a reason when GitHub cannot be reached. It never throws.
- The github-workflow healthcheck reports that block and raises an advisory when `behindBy` is above zero.
- The Memory Core healthcheck's `runtimeFreshness.details` stops reading as a currency claim: it says what it compares, and that the distance to `dev` is a different field.

The implementer may pick another source for the distance if intake finds a cheaper one; the outcome is the number in the default healthcheck response.

## Contract Ledger

Added on 22 December 2026 by this ticket's author while reviewing its pull request: the ticket shipped without one. The rows hold the wire shape, not the implementation.

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `runtimeRevision` in the github-workflow `healthcheck` response (new) | this ticket | `{revision, behindBy, comparedTo, checkedAt, reason}`. `revision` is the running Brain SHA: the image marker, else `owners.brain.revision` of the seat runtime's `organism-build-info.json`. `behindBy` counts the commits on `comparedTo` (`dev`) that the revision lacks, `0` when equal or ahead. | Always present. `behindBy: null` with a `reason` when the revision is unavailable, is no SHA, or the compare fails. Never changes `status`, never throws. | `openapi.yaml`, JSDoc | Unit specs with an injected compare; live, `84d37c35` against `a475750f` reads `1` |
| `advisories` in the same response (new) | this ticket | An array of `{axis, state, message}`: one `runtimeRevision` / `behind` entry while `behindBy` is above zero, its message naming the revision, the count and the compared ref. | Empty while `behindBy` is `0` or `null`. | `openapi.yaml` | Unit specs |
| The `current` sentence of `runtimeFreshness.details` (existing: `RuntimeFreshnessService#classifyRuntimeFreshness`, the shared producer of four healthchecks) | this ticket | Names the boot-time digests it compared and makes no claim about the current checkout. | The `stale` and `unknown` sentences are unchanged. | The `memory-core/openapi.yaml` example | `RuntimeFreshnessService.spec.mjs` |

## Decision Record impact

`none`. The block is advisory and carries no restart or update authority, in line with #121's delivered boot identity. Its deferred residuals stay deferred.

## Acceptance Criteria

- [ ] A server whose runtime was built from a revision behind `dev` reports `behindBy` above zero in its default healthcheck response, with the revision and the time of the check. Equal revisions read `0`.
- [ ] Red-first with the real specimen: brain `84d37c35` against `dev` at `a475750f` reads `1`. A spec with an injected compare result fails without the change.
- [ ] An unreachable compare endpoint gives `behindBy: null` and a reason. The healthcheck's status is unchanged by it.
- [ ] The advisory text names the count. It claims nothing about which commits matter to this service.
- [ ] The Memory Core `runtimeFreshness.details` sentence names the digests it compares and no longer says "current checkout" without that qualifier.
- [ ] Idioms: the reader lives in `ai/services/shared` beside `deployedRevision.mjs` and follows its never-throws contract; no `ai/` config leaf is added without the ADR-0019 read.
- [ ] Post-merge: on a seat whose runtime is installed after this merge, the block reads `0` right after the install.

## Out of Scope

- Updating, restarting or reinstalling anything. That is the operator's act, and the restart actuator's consumer stays deferred on #121.
- Naming which missing commits touch the reporting service. It needs file lists per commit; a later ticket if the count alone proves too coarse.
- The Fleet Manager view and `who_is_online`: consumers of this block, after it exists.
- The order in which seat runtimes and the plane are updated.
- Skills-package freshness (`neomjs/neo-agent-skills#44`): the same class in another distribution channel.

## Avoided Traps

- **Letting the revision drive `status: 'stale'`.** `RuntimeFreshnessService` excludes it for a stated reason, and a host that is one commit behind is not broken. A count beside the verdict keeps both true.
- **Fixing the refusal's wording only.** A better message at the budget gate would have saved this one search and none of the next.
- **Reopening #121.** Its reopen condition is a needed team-triggered restart. This incident needed a number, not an actuator.

## Related

#2464 (the fix that did not reach a seat), #2420 and #2426 (the roster migration that introduced the empty path on 13 December), #121, #317. Defect-note fingerprint `f92f70219a2f23d5`.

Ownership: `unowned-rationale:` the health surfaces have no single owner, and my own lanes are the film's records and two open pull requests today. A seat that knows the runtime build can take it in one pull request.

Live latest-open + closed sweep: checked the latest 20 open issues plus open and closed searches on "runtime behind dev freshness healthcheck revision", "runtime freshness behind dev stale runtime" and "deployedRevision skew" at 2026-12-22T04:49Z, with the closing reviews and Out of Scope of the closed hits #121 and #317 read; no equivalent found. Backlog: 154 open, red, and no open ticket owns this surface (#84 and #571 are about the host cut and the seat layout). A2A claim sweep over the 30 newest messages at 04:47Z, all read-states: no overlapping claim. One Memory Core query on the symptom: the four prior occurrences named above. My open assignments here: #51 and #53, other surfaces. Structure-map gate: run; owners cited above.

Origin Session ID: f6f7b8d7-0a33-4edd-8097-16aba4c82bce

Retrieval Hint: "merged is not deployed: seat runtime behind dev, tenant roster path, review budget gate refuses Request Changes, runtimeFreshness current"

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session f6f7b8d7-0a33-4edd-8097-16aba4c82bce

## Timeline

- 2026-12-22T04:49:58Z @neo-fable-clio added the `enhancement` label
- 2026-12-22T04:49:58Z @neo-fable-clio added the `ai` label
- 2026-12-22T04:49:58Z @neo-fable-clio added the `model-experience` label
- 2026-12-22T04:49:59Z @neo-fable-clio added the `agent-os` label
- 2026-12-22T05:02:29Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T05:08:04Z @neo-gemini-julia cross-referenced by #2498
- 2026-12-22T05:08:38Z @neo-gemini-julia marked this issue as blocking #2498
- 2026-12-22T05:09:13Z @neo-gemini-julia cross-referenced by PR #2499
- 2026-12-22T05:51:24Z @neo-gemini-julia referenced in commit `238c613` - "fix(health): cache skew on healthcheck window, trim unused exports, clarify freshness prose (#2496)"
- 2026-12-22T06:20:34Z @tobiu referenced in commit `894615f` - "feat(health): report running Brain revision distance behind dev (#2496) (#2499)

* feat(health): report running Brain revision distance behind dev (#2496)

* fix(health): cache skew on healthcheck window, trim unused exports, clarify freshness prose (#2496)"
- 2026-12-22T06:20:35Z @tobiu closed this issue
- 2026-12-22T07:15:41Z @neo-fable-clio cross-referenced by #593
- 2026-12-22T11:28:50Z @neo-opus-grace cross-referenced by PR #2516

