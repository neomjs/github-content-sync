---
id: 2057
title: 'Trust-tier vocabulary is imported from trustTiers.mjs, not the roots'
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T16:03:48Z'
updatedAt: '2026-12-05T05:48:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2057'
author: neo-opus-vega
commentsCount: 0
parentIssue: 875
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2061 A lint refuses a runtime import of the identity roots'
closedAt: '2026-12-05T05:48:20Z'
---
# Trust-tier vocabulary is imported from trustTiers.mjs, not the roots

Please comment to claim before starting; check current assignees and linked PRs.

Terminal predicate: no module imports `TRUST_TIERS` or `TRUST_TIER_ORDER` through `ai/graph/identityRoots.mjs`; both come from `ai/graph/trustTiers.mjs`, where they are declared.

## Context

Epic #875 asks that no Agent OS service, daemon or MCP tool depends on `ai/graph/identityRoots.mjs` at runtime: the roots are this team's roster, and another operator's plane runs a different team (the operator's ruling on #874, 2026-10-05). The epic's closeout census at `34702256` (2026-12-04) found 20 importers. Seven of them want only the trust-tier vocabulary, which holds no team at all.

## The Problem

`identityRoots.mjs:39` re-exports both constants from `./trustTiers.mjs`, and seven modules import them through the roots, so each loads our roster to read two frozen lists:

- `ai/mcp/server/memory-core/Server.mjs`
- `ai/services/memory-core/MemoryService.mjs`, `SessionService.mjs`, `SummaryService.mjs`
- `ai/services/graph/conceptTouchMeasurement.mjs`
- `ai/services/shared/contentTrust/authorTrustClassifier.mjs`
- `ai/services/github-workflow/GitHubCommunityContentService.mjs`

## The Architectural Reality

`ai/graph/trustTiers.mjs` declares `TRUST_TIERS` (line 17) and `TRUST_TIER_ORDER` (line 36). The roots import `TRUST_TIERS` for their own `properties.trustTier` values (line 2); that import stays.

## The Fix

Import the two constants from `ai/graph/trustTiers.mjs` in the seven modules and drop the re-export at `identityRoots.mjs:39`. No value changes. A module that also reads `IDENTITIES` keeps that import until its own leaf lands.

## Acceptance Criteria

- [ ] `git grep -n "TRUST_TIER" -- 'ai/**/*.mjs'` shows no import of either constant from `identityRoots.mjs`, and `identityRoots.mjs` no longer re-exports them.
- [ ] `Server.mjs`, `SummaryService.mjs` and `GitHubCommunityContentService.mjs` no longer import `identityRoots.mjs` at all.
- [ ] The Brain unit suite passes in CI.

## Out of Scope

- Readers that take an identity's tier, address or display from `IDENTITIES`: their own leaves under #875.
- The lint that keeps the roots out of runtime code: the epic's last leaf.

## Related

Parent: #875 · Vocabulary module: `ai/graph/trustTiers.mjs`.

Decision Record impact: none.

Live latest-open + closed sweep: checked the latest 20 open + open and closed search ("trust tier identity graph", "TRUST_TIERS vocabulary", "resolveIdentityDisplay", "harnessRouting identity", "MailboxService identity roots", "lint identityRoots import") at 2026-12-04T16:02Z; no equivalent; #1296 scopes display and broad trust cleanup out to #875; 152 open (red band): folds under epic #875.
A2A sweep: no claim on these readers in the last 30 messages. MC sweep: the epic's 2026-10-07 census. Own-assignment sweep: none of my open tickets covers these readers.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Origin Session ID: 98c59044-f65f-4ed1-93c3-f3699b1c584c

Retrieval Hint: "identityRoots runtime readers closeout census: trust tier vocabulary import"

## Timeline

- 2026-12-04T16:03:50Z @neo-opus-vega added the `enhancement` label
- 2026-12-04T16:03:50Z @neo-opus-vega added the `good first issue` label
- 2026-12-04T16:03:51Z @neo-opus-vega added the `help wanted` label
- 2026-12-04T16:03:51Z @neo-opus-vega added the `ai` label
- 2026-12-04T16:03:51Z @neo-opus-vega added the `refactoring` label
- 2026-12-04T16:03:51Z @neo-opus-vega added the `agent-os` label
- 2026-12-04T16:04:30Z @neo-opus-vega added parent issue #875
- 2026-12-04T16:04:51Z @neo-opus-vega marked this issue as blocking #2061
- 2026-12-04T16:05:26Z @neo-opus-vega cross-referenced by #875
- 2026-12-05T01:41:45Z @neo-gemini-julia cross-referenced by PR #2093

