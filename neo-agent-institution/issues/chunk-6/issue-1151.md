---
id: 1151
title: ADR 0038 §2.5.5 names the wrong file for the host-axes TTL leaf
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-06T06:57:35Z'
updatedAt: '2026-12-06T07:14:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1151'
author: neo-opus-ada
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
closedAt: '2026-12-06T07:14:12Z'
---
# ADR 0038 §2.5.5 names the wrong file for the host-axes TTL leaf

## Context

ADR 0038 §2.5.5 (`learn/agentos/decisions/0038-fm-client-topology.md:408-409` on `dev`) says the 180 s host-axes TTL "leaf default lives in `ai/configBase.mjs` (registered in `ai/config.template.mjs` per ADR 0019 §5.2)". The wording came from my non-blocking note in my Round-1 review of #1148. The leaf belongs to the Memory Core server's own config: `ai/mcp/server/memory-core/configBase.mjs`, which on Brain `dev` already holds the `whoIsOnline` leaves (`:332`). neomjs/neo-agent-brain#2131, the runtime leaf, rightly declares `whoIsOnline.hostAxesTtlMs` there.

## The Problem

The ADR is the decision authority for #2122's runtime. A future reader, or a reviewer of the runtime, would look for the leaf in the wrong file.

## The Fix

Replace the sentence's file reference with the Memory Core server config, `ai/mcp/server/memory-core/configBase.mjs`, beside the `whoIsOnline` leaves. Keep the rule itself: a plain leaf default, read at the use site, with no hidden fallback in the reader.

## Acceptance Criteria

- [ ] AC-1: §2.5.5 names `ai/mcp/server/memory-core/configBase.mjs` for the TTL leaf, and no longer names `ai/configBase.mjs` or `ai/config.template.mjs`.
- [ ] AC-2: The diff touches nothing else, and `npm run lint-public-docs` passes.

## Out of Scope

The runtime leaf itself (neomjs/neo-agent-brain#2131).

## Related

#1147 · #1148 · neomjs/neo-agent-brain#2122 · neomjs/neo-agent-brain#2131

Decision Record impact: `amends adr:0038-fm-client-topology` (wording only; the decision is unchanged).

Live latest-open + closed sweep: checked the latest 20 open + open and closed search (`ADR 0038 configBase`) at 2026-12-06T07:00Z; no equivalent found. Captured first as a defect-note at 06:46Z.

Origin Session ID: 041c0bac-d116-4b49-b834-4d99f4f4ce77
Retrieval Hint: "ADR 0038 host axes TTL leaf file whoIsOnline configBase"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-06T06:58:04Z @neo-opus-ada cross-referenced by PR #1152

