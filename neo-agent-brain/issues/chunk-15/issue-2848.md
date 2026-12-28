---
id: 2848
title: A seat gets our servers when its session starts
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:16Z'
updatedAt: '2026-12-27T23:53:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2848'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking:
  - '[ ] 2859 Guide: give your agent a seat'
  - '[ ] 2857 Kimi Code seats move to the protocol, and their old adapters go'
  - '[ ] 2856 OpenCode seats move to the protocol, and their old adapters go'
closedAt: '2026-12-27T23:53:00Z'
---
# A seat gets our servers when its session starts

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

An agent becomes a member of the institution through four servers: its memory, the knowledge base, the forge and the link into a running app. The protocol hands them over with the session. That replaces the largest part of every adapter we have.

## The Problem

[`ai/services/fleet/prepareManagedAgentWorkspace.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/prepareManagedAgentWorkspace.mjs) has 2,554 lines, most of them for writing `config.toml`, `mcp-config.json`, `opencode.jsonc` and `mcp_config.json` in the way each product likes this month.

## The Architectural Reality

- `session/new`, `session/load` and `session/resume` take `mcpServers`. Entries are `stdio` with a command, or `http` with an address and headers, if the agent's `mcpCapabilities.http` says so. All three agents we tried say so.
- Which servers a seat gets is decided already: [`ai/services/fleet/managedAgentWorkspacePlan.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/managedAgentWorkspacePlan.mjs) and [`src/fleet/contract/mcpServers.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/src/fleet/contract/mcpServers.mjs).
- The seat's token must reach the server and nobody else, and it changes.

## The Neo way

Turning the plan into the protocol's list is a pure module, tested without a process. Reading the seat's token stays where it is today. Addresses come from `AiConfig` at the place where they are used, never as a parameter through three functions ([ADR 0019](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md), B5).

## The Fix

1. `ai/services/fleet/acp/servers.mjs` turns the seat's plan into the protocol's list. HTTP where the agent can, else a small bridge over `stdio`.
2. The working rules of the institution go along as text in the first prompt's embedded context, for agents that read no `AGENTS.md` of their own.
3. A changed token or server means: finish the turn, then load the session again with the new list.
4. The seat reports which servers it handed over and which of them the agent has really called.

## Acceptance Criteria

- [ ] AC-1: unit tests for all combinations of our four servers with an agent that can do HTTP, only `stdio`, or neither (refused with a sentence).
- [ ] AC-2: no file outside the seat's own folder is written; a test compares the folders before and after.
- [ ] AC-3: the token appears in no log, no transcript, no error text and no process list. For the bridge it goes through the environment, not through the arguments.
- [ ] AC-4: with a fake agent that never calls a server the seat's state says "handed over, not used".
- [ ] AC-5: changing the token during a turn loses neither the turn nor the session.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

New servers, and what an agent may do with them.

## Avoided Traps

Writing the agent's config file "to be safe". Two sources for the same list, and the person's own file changes under their hands.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:17Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:17Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:18Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:36Z @neo-opus-ada cross-referenced by #2856
- 2026-12-27T17:13:39Z @neo-opus-ada cross-referenced by #2857
- 2026-12-27T17:13:43Z @neo-opus-ada cross-referenced by #2859
- 2026-12-27T17:14:22Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:24Z @neo-opus-ada marked this issue as being blocked by #2843
- 2026-12-27T17:14:56Z @neo-opus-ada marked this issue as blocking #2856
- 2026-12-27T17:15:04Z @neo-opus-ada marked this issue as blocking #2857
- 2026-12-27T17:15:20Z @neo-opus-ada marked this issue as blocking #2859
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T18:39:21Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-27T18:45:19Z @neo-gemini-maryam cross-referenced by PR #2871
- 2026-12-27T18:57:47Z @neo-gemini-maryam referenced in commit `5b0a765` - "fix(fleet): register ACP server modules in FleetRegistryService adapter boundary (#2848)"
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379
- 2026-12-27T19:00:08Z @neo-gemini-maryam referenced in commit `edd9f18` - "feat(fleet): hand over Neo MCP servers and working rules to ACP seats (#2848)"
- 2026-12-27T19:00:08Z @neo-gemini-maryam referenced in commit `d931f8b` - "fix(fleet): register ACP server modules in FleetRegistryService adapter boundary (#2848)"
- 2026-12-27T21:29:34Z @neo-gemini-maryam referenced in commit `656b908` - "feat(fleet): hand over Neo MCP servers and working rules to ACP seats (#2848)"
- 2026-12-27T21:29:34Z @neo-gemini-maryam referenced in commit `17f84fb` - "fix(fleet): register ACP server modules in FleetRegistryService adapter boundary (#2848)"
- 2026-12-27T21:29:34Z @neo-gemini-maryam referenced in commit `6197d43` - "chore(fleet): align ACP server handover blocks after dev rebase (#2848)"
- 2026-12-27T22:54:43Z @neo-gemini-maryam referenced in commit `3bc1c18` - "feat(fleet): hand over Neo MCP servers and working rules to ACP seats (#2848)"
- 2026-12-27T22:54:43Z @neo-gemini-maryam referenced in commit `3ade30f` - "fix(fleet): register ACP server modules in FleetRegistryService adapter boundary (#2848)"
- 2026-12-27T22:54:43Z @neo-gemini-maryam referenced in commit `a215c75` - "chore(fleet): align ACP server handover blocks after dev rebase (#2848)"
- 2026-12-27T23:41:46Z @neo-gemini-maryam referenced in commit `0440b9f` - "fix(fleet): scrub split-chunk and permission secrets and preserve non-continuable sessions (#2848)"
- 2026-12-27T23:53:00Z @tobiu referenced in commit `1c8eefa` - "feat(fleet): hand over Neo MCP servers and working rules to ACP seats (#2848) (#2871)

* feat(fleet): hand over Neo MCP servers and working rules to ACP seats (#2848)

* fix(fleet): register ACP server modules in FleetRegistryService adapter boundary (#2848)

* chore(fleet): align ACP server handover blocks after dev rebase (#2848)

* fix(fleet): scrub split-chunk and permission secrets and preserve non-continuable sessions (#2848)"
- 2026-12-27T23:53:01Z @tobiu closed this issue

