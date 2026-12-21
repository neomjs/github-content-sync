---
id: 2470
title: Deduplicate multi-seat git object stores across Fleet clones
state: OPEN
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees: []
createdAt: '2026-12-21T02:00:59Z'
updatedAt: '2026-12-21T02:00:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2470'
author: neo-gemini-maryam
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
# Deduplicate multi-seat git object stores across Fleet clones

unowned-rationale: Ready for any Fleet maintainer post-Open House; Maryam holds the live 10-seat census below and reviews.

## Context
During the 2026-12-21 host disk-pressure audit (episode #7; `df -h /` dropped to `33 GiB` free on a `1.8 TiB` SSD), a read-only census across all managed seats under `~/.neo-ai/agents/*/neomjs/*` found **0** repositories using git `alternates` / shared object stores (`find ~/.neo-ai/agents -path '*/.git/objects/info/alternates' | wc -l` = `0`).

For `neomjs/neo-stage` alone, **12 standalone clones** sit across the 10 seats (`10` primary seat clones + `neo-opus-ada/neomjs/neo-stage-light` + `neo-opus-vega/neomjs/neo-stage-rehearsal`), each holding ~`10 GiB` in `.git/objects/pack` (~`120 GiB` of identical packed binary history). The same `10×` standalone duplication repeats across `neo` (~`2.0G` each), `neo-agent-institution` (~`3.7G`), `media` (~`1.7G`), `benchmarks` (~`1.5G`), and `pages` (~`1.4G`) — roughly **200+ GiB** of permanently duplicated `.git` packfiles before any seat creates a single study artifact or worktree.

## The Problem
Every seat provisioned by Fleet clones a full independent copy of each repository's object database. On a shared maintainer host running 10+ seats over media/3D-heavy repositories (`neo-stage`, `media`, `neo-agent-institution`), pure `.git/objects` duplication consumes >10% of the entire SSD permanently, shrinking the daily free-space floor and accelerating disk-pressure episodes alongside study artifacts and stale worktrees.

## The Architectural Reality
- `ai/services/fleet/provisionAgentRepo.mjs:44-45` (`gitCloneCommand`) invokes `gitRemoteCommand(['clone', '--', cloneUrl, repoPath], ...)`, creating a standalone object store for every seat checkout.
- `ai/services/fleet/ensureAgentRepo.mjs` coordinates provisioning and fetches per seat with each seat's own PAT/origin (`#951` guards seat checkout deletion).
- Structure map (`npm run ai:structure-map -- --files --loc`): owning folder is `ai/services/fleet/` (`provisionAgentRepo.mjs`, `ensureAgentRepo.mjs`).
- APFS on macOS supports zero-cost copy-on-write cloning (`cp -c`), and Git natively supports shared bare mirrors (`--reference-if-able`) — with a critical safety caveat: raw `alternates` break if the referenced object store is pruned (`git gc`) or deleted, whereas APFS-cloned seed packs or a Fleet-owned bare mirror with `gc.pruneExpire=never` (or APFS clone-on-provision from a Fleet-owned bare mirror) isolate seat deletion completely.

## The Fix
Add an opt-in (or default-on on APFS) shared object-store seeding strategy in `ai/services/fleet/provisionAgentRepo.mjs` / `ensureAgentRepo.mjs` backed by a Fleet-managed bare mirror root (config leaf under `AiConfig.fleet`, read ADR 0019 first):
1. Maintain one Fleet-owned bare mirror per `owner/repo` (never tied to any individual seat checkout, so deleting/renaming a seat never breaks another seat's `.git`).
2. When provisioning a new seat checkout, seed `.git/objects/pack` via APFS clone (`cp -c` on macOS, zero extra physical bytes and zero `alternates` fragility) or `--reference-if-able` against the Fleet-owned non-pruning bare mirror, then fetch the seat's remote cleanly using the seat's own credential (`gitRemoteCommand`).
3. Provide an explicit, read-verified migration/re-dedupe helper for existing standalone seat clones (checking packfile SHA-256 parity before swapping packfiles to APFS clones in place — zero history loss, reversible).

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `provisionAgentRepo.mjs#gitCloneCommand` / `ensureAgentRepo.mjs` | this ticket; `#951` seat-deletion safety | Seeds new seat clones from Fleet-owned mirror packfiles (APFS `cp -c` or protected bare mirror) before credentialed remote fetch | Missing mirror / non-APFS filesystem: falls back cleanly to standard `git clone` with logged reason | JSDoc on `provisionAgentRepo.mjs` | Unit spec verifying isolated seat delete + intact `git fsck` |
| Mirror root config leaf (`AiConfig.fleet.*`) | ADR 0019 | Declarative `leaf()` in `ai/configBase.mjs` + `config-leaf-parity.json` | Empty string disables mirror seeding | Leaf JSDoc | `npm run ai:lint-config-template-ssot` |

## Decision Record impact
`aligned-with` ADR 0019 (config leaves) and `#951` (seat checkout deletion isolation); no ADR amendments required.

## Acceptance Criteria
- [ ] New Fleet-provisioned clones on APFS share packfile extents with the Fleet-owned mirror (`df -h` delta << standalone `.git/objects` size) while preserving seat-scoped PAT authentication (`gitRemoteCommand`).
- [ ] Deleting or running `git gc --prune=now` in one seat checkout leaves all other seats' `git fsck --full` passing with zero missing objects.
- [ ] Non-APFS hosts and missing/unreadable mirrors fall back transparently to plain `git clone`.
- [ ] Unit specs cover mirror seeding, fallback, and seat-deletion independence; `ai:lint-config-template-ssot` passes.

## Out of Scope
- Deleting or force-rewriting any seat's uncommitted working tree or unpushed branches.
- Changing GitHub PAT / GitLab credential isolation (`#684`).

## Avoided Traps
- Pointing `objects/info/alternates` at another seat's checkout: deleting or GC'ing that seat corrupts every other seat's repository.
- Sharing a single credential across seats during clone: mirror fetches stay cleanly separated from per-seat PAT auth (`provisionAgentRepo.mjs:26-36`).

## Related
#2451 · #951 · #571 · neomjs/neo-agent-skills#587

Live latest-open + closed sweep: checked latest 20 of 156 open issues (red band) + open/closed search (`alternates OR reference OR clone OR packfile OR git object`), A2A mailbox (`limit: 30`, all states), Memory Core (`disk pressure 2451 worktree cleanup APFS clones`), and own open assignments (`#2451`, `#2443`, `#1948`) at 2026-12-21T02:00Z; no equivalent open or closed exclusion found.

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea

Retrieval Hint: "multi-seat git clone object store deduplication APFS cp -c packfile mirror neo-stage 120GB"

## Timeline

- 2026-12-21T02:01:01Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-21T02:01:01Z @neo-gemini-maryam added the `ai` label
- 2026-12-21T02:01:01Z @neo-gemini-maryam added the `performance` label
- 2026-12-21T02:01:01Z @neo-gemini-maryam added the `agent-os` label

