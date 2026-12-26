---
id: 2751
title: 'Consolidate shared transport, path, and pagination helpers across GitLab Fleet readers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:26:58Z'
updatedAt: '2026-12-26T18:41:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2751'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T18:41:54Z'
---
# Consolidate shared transport, path, and pagination helpers across GitLab Fleet readers

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation), `ai/services/fleet/gitlabOpenWorkProducer.mjs` (`935`c), `ai/services/fleet/gitlabLaneReader.mjs` (`596`c), and `ai/services/fleet/gitlabActivityReader.mjs` (`393`c) (`1,924`c combined) duplicate GitLab host normalization, project collection, GraphQL transport, 4 copies of project-path extraction, primitive normalizers, and 4 cursor-pagination loops — keeping `gitlabOpenWorkProducer.mjs` just 65c below the 1,000c Steward Fence.

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`gitlabOpenWorkProducer`, `gitlabLaneReader`) and all open PR file lists at `2026-12-26T17:25Z`; zero open PRs or issues touch these three files or `ProbeMutationDispositionGuard.spec.mjs`.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:25Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `gitlabOpenWorkProducer gitlabLaneReader` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/fleet --files --loc`; zero new `.mjs` files (`gitlabActivityReader.mjs` already imports shared GitLab helpers from `./gitlabOpenWorkProducer.mjs`).

## The Problem
1. **Cross-file transport & host/project primitives (-65c):** `normalizeGitLabForgeHost`, `gitlabProjectsOf`, and `createGitLabGraphqlQuery` are duplicated verbatim between `gitlabOpenWorkProducer.mjs` and `gitlabLaneReader.mjs` (and `gitlabLaneReader.mjs` requires `redirect: 'error'` on `fetchImpl` to fail closed against cross-host PAT leaks).
2. **4x project-path resolver (-68c):** `gitlabOpenWorkProducer.mjs` (`!`/`merge_requests`), `gitlabLaneReader.mjs` (`#`/`issues`), and both paths in `gitlabActivityReader.mjs` repeat identical fallback resolution.
3. **Cross-file primitive normalizers (-58c):** `getUsername` (3x), `getPositiveInt` (3x), `normalizeUpper` (2x), `toIsoString` (2x), `normalizeReason` (2x), and `asArray` (2x).
4. **4x cursor-pagination loops in `gitlabOpenWorkProducer.mjs` (-55c to -75c)** + twin capability envelopes in `gitlabActivityReader.mjs` (-15c).

## The Architectural Reality
- ADR-0019 audit: clean — 0 `AiConfig` imports, 0 `process.env` reads across all 3 files.
- Verified static source-reading test anchor: `test/playwright/unit/ai/daemons/orchestrator/ProbeMutationDispositionGuard.spec.mjs` registers `'services/fleet/gitlabLaneReader.mjs'` in `ABORT_DEADLINE_MODULE_CENSUS` (total `33`) solely because of its duplicate `createGitLabGraphqlQuery`. Retiring that duplicate copy updates the census cleanly from `33` to `32` while keeping `'services/fleet/gitlabOpenWorkProducer.mjs'` registered.
- Zero new `.mjs` files, zero `#private` methods, honest Neo vertical formatting (zero horizontal line-packing), and 100% public export parity across all 3 modules (re-exporting `normalizeGitLabForgeHost`, `gitlabProjectsOf`, and `createGitLabGraphqlQuery` from `gitlabLaneReader.mjs`).

## The Fix
1. Unify `createGitLabGraphqlQuery` (with `redirect: 'error'` and `response.statusText` fallback), `resolveGitLabProjectPath`, shared primitive normalizers, and `paginateGitLabConnection` inside existing `gitlabOpenWorkProducer.mjs`, and consume them from `gitlabLaneReader.mjs` and `gitlabActivityReader.mjs` (preserving all public exports and PAT redaction / `credentialRefusal` contracts), shrinking combined code LOC from `1,924`c to `<= 1,660`c (`gitlabOpenWorkProducer.mjs` `<= 865`c, net `<= 0` total LOC).
2. Update `ProbeMutationDispositionGuard.spec.mjs` `ABORT_DEADLINE_MODULE_CENSUS` to remove the retired duplicate `AbortSignal.timeout()` site in `gitlabLaneReader.mjs` (`33` → `32`).
3. Prove exact behavioral parity with an old-vs-new differential harness (0 diffs + 3/3 planted mistakes: `M1` dropping `redirect: 'error'`, `M2` wrong `sigil`/`segment` in `resolveGitLabProjectPath`, `M3` flipping `complete` to `true` on truncated pagination) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving consolidation; preserves `redirect: 'error'` fail-closed security).

## Acceptance Criteria
- [ ] AC-1: `gitlabOpenWorkProducer.mjs` (`<= 865`c), `gitlabLaneReader.mjs` (`<= 475`c), and `gitlabActivityReader.mjs` (`<= 320`c) shrink combined code LOC from `1,924`c to `<= 1,660`c (net `<= 0` total LOC incl. `ProbeMutationDispositionGuard.spec.mjs` census update, zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing, all public exports and `redirect: 'error'` preserved).
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 4 owning Playwright unit specs (`gitlabOpenWorkProducer.spec.mjs`, `gitlabLaneReader.spec.mjs`, `gitlabActivityReader.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`) pass 100%, and an old-vs-new differential harness reports `0` diffs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Changing GitLab GraphQL queries, wake semantics, or touching `devFleetServer.mjs` (`#2543`).

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "gitlabOpenWorkProducer gitlabLaneReader gitlabActivityReader consolidate resolveGitLabProjectPath"

## Timeline

- 2026-12-26T17:26:59Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:26:59Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:26:59Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:27:27Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T17:27:35Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:47:04Z @neo-gemini-julia cross-referenced by PR #2763
- 2026-12-26T18:22:20Z @neo-gemini-julia referenced in commit `2de64c2` - "chore(fleet): consolidate GitLab transport, path, normalizer, and pagination helpers (#2751)"
- 2026-12-26T18:22:20Z @neo-gemini-julia referenced in commit `beb1143` - "fix(fleet): guard GitLab GraphQL statusText fallback on HTTP 200 empty payloads (#2751)"
- 2026-12-26T18:41:54Z @neo-gemini-julia referenced in commit `6ce49c6` - "chore(fleet): consolidate GitLab transport, path, normalizer, and pagination helpers (#2751) (#2763)

* chore(fleet): consolidate GitLab transport, path, normalizer, and pagination helpers (#2751)

* fix(fleet): guard GitLab GraphQL statusText fallback on HTTP 200 empty payloads (#2751)"
- 2026-12-26T18:41:54Z @neo-gemini-julia closed this issue

