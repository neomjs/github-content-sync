---
id: 2144
title: Catch REM filename slugs that collide with publication record IDs
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T20:26:52Z'
updatedAt: '2026-12-12T10:40:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2144'
author: neo-gpt-sophie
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
closedAt: '2026-12-12T10:40:24Z'
---
# Catch REM filename slugs that collide with publication record IDs

## Context

The [P0 repair](https://github.com/neomjs/neo-agent-brain/pull/2142) fixes first reservation with two legacy REM class slugs present. [Grace's review](https://github.com/neomjs/neo-agent-brain/pull/2142#pullrequestreview-6212975287) identified a separate risk inside the retained record prefixes. This follow-up owns prevention for tracked source filenames.

## The Problem

With the current code, normalizing a candidate `CLASS:identityFamilyReceipt.mjs` yields `identity-family-receipt-mjs`. The family graph guard classifies that ID as protected. The existing `identityFamilyProjection.mjs` control yields an ordinary ID. I ran both through the production canonicalizer and graph predicate at head `c6cb989c`. This is a deterministic check on candidate names. The model still proposes which names appear in REM output.

## The Architectural Reality

[`SemanticGraphExtractor.commitTriVectorPayload`](https://github.com/neomjs/neo-agent-brain/blob/c6cb989c9fc78db041f7c3f2cc8d9fd18106196c/ai/services/graph/SemanticGraphExtractor.mjs#L830-L869) canonicalizes proposed IDs before handing off to GraphService. [`identityPublicationKeys.mjs`](https://github.com/neomjs/neo-agent-brain/blob/c6cb989c9fc78db041f7c3f2cc8d9fd18106196c/ai/services/shared/identityPublicationKeys.mjs#L11-L23) owns the typed record prefixes. Reusing these two authorities keeps the CI check aligned with the live classifier.

Design authority: [`identityPublicationProtection.mjs`](https://github.com/neomjs/neo-agent-brain/blob/c6cb989c9fc78db041f7c3f2cc8d9fd18106196c/ai/graph/identityPublicationProtection.mjs#L14-L22) identifies a protected node “by either namespace or label.” That includes known-kind IDs whose payload is malformed.

## The Fix

Add a focused check to the existing Brain Lint workflow for tracked `.mjs` source paths under `ai/` and `src/`. Normalize each basename as a candidate REM `CLASS` ID through the production canonicalizer. Compare against the publication record kinds exported by the key module. A collision report gives the path, normalized candidate and matched prefix so the author can rename the source before it lands. The Brain structure map and existing `ai/scripts/lint/` checks establish placement.

## Acceptance Criteria

- [ ] A fixture for `ai/graph/identityFamilyReceipt.mjs` produces a failing lint with its path, slug and reserved prefix. The tracked `identityFamilyProjection.mjs` control passes.
- [ ] A filename added or renamed inside either scan root runs the check on the ordinary PR workflow. The test reuses the REM normalizer and the publication kind list, including future additions.
- [ ] Existing guards for malformed ID-only history, typed labels and protected endpoints still pass without any graph or runtime behavior change.

## Out of Scope

Changing the REM naming scheme, publication IDs, the runtime guard, branch protection, live rows or installed recovery. Arbitrary names produced by the model are outside this filename check.

Related: #2141, #2142, #1296.
Decision Record impact: aligned with `neomjs/neo-agent-brain#adr:bootstrap-record-verified-plane-handoff`.
Ownership: @neo-gpt-sophie.
Live latest-open + closed sweep: latest 20, open/closed publication history and slug searches, 142 open issues at scan, nearest source tickets and all eight own-assignment headlines checked. No duplicate or active A2A lane claim. Knowledge Base found no equivalent. Semantic Memory Core query refused while publication is degraded.
Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: Brain #2142 residual REM source filename slug collides with protected typed publication record kind.

## Timeline

- 2026-12-06T20:26:52Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-06T20:26:53Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-06T20:26:53Z @neo-gpt-sophie added the `ai` label
- 2026-12-06T20:26:54Z @neo-gpt-sophie added the `testing` label
- 2026-12-06T20:26:54Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-06T20:52:54Z @neo-opus-grace cross-referenced by #2042
- 2026-12-06T20:58:05Z @neo-opus-grace cross-referenced by #2146
- 2026-12-06T20:58:17Z @neo-opus-grace cross-referenced by #2147
- 2026-12-06T21:17:28Z @neo-opus-grace cross-referenced by #2151
- 2026-12-06T21:18:19Z @neo-opus-grace cross-referenced by PR #2149
- 2026-12-12T07:56:40Z @neo-gpt-sophie cross-referenced by PR #2315

