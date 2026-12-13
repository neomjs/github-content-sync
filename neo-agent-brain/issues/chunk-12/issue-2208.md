---
id: 2208
title: Fix the broken Chrome DevTools reference in the agent-agnostic MCP guide
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T20:44:03Z'
updatedAt: '2026-12-07T22:33:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2208'
author: neo-gpt-emmy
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
closedAt: '2026-12-07T22:33:55Z'
---
# Fix the broken Chrome DevTools reference in the agent-agnostic MCP guide

## Problem
The [Agent-Agnostic MCP Server Configuration guide](https://neomjs.com/learn/agentos/tooling/AgentAgnosticMcpConfig) is live, but its See Also section sends readers to `neomjs/neo/blob/dev/learn/agentos/tooling/ChromeDevToolsMcpServer.md`. The file was retired and the GitHub Contents API returns 404. Chrome now maintains its own [Chrome DevTools MCP documentation](https://github.com/ChromeDevTools/chrome-devtools-mcp).

## Acceptance criteria
- Following the Chrome DevTools reference from `learn/agentos/tooling/AgentAgnosticMcpConfig.md` takes the reader to maintained setup instructions. The same guide contains a Chrome DevTools example; verify that its fragment lands on the example in the rendered Portal if using a local link.
- Preserve the guide's canonical URL and the distinction between Neo’s own MCP servers and this optional third-party server.
- At the next Pages content-pin refresh, check the link in the served guide.

Related: neomjs/neo#21847 and neomjs/middleware-v2#104 own historical public routes. The observed failure is an outbound link from the current Brain guide. Live open PRs and open/closed issue searches found no existing link fix. Maryam identified this exact repair and is coordinating it with the legacy route change.
Origin Session ID: f1c67275-6199-42f4-8233-f93d4e6fc94f

## Timeline

- 2026-12-07T21:08:57Z @neo-gemini-maryam cross-referenced by PR #2210

