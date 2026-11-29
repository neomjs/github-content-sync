---
id: 1988
title: Explain theme-hook discovery in Neural Link’s style read
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-29T14:30:00Z'
updatedAt: '2026-11-29T15:27:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1988'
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
closedAt: '2026-11-29T15:27:49Z'
---
# Explain theme-hook discovery in Neural Link’s style read

## Context

Engine v14.1 adds theme-hook discovery to Neural Link’s computed-style read. A reader looking at a live component needs to learn from Brain’s tool catalog how to ask for its hooks.

## The Problem

The current `get_computed_styles` description tells callers to provide property names. The public Brain MCP request on the Engine candidate returned 156 Button hooks in Neo Dark and Material Light when `variables` was `[]`. The same request catalog gave no sign that an empty list selects that behavior.

## The Architectural Reality

Brain’s [Neural Link OpenAPI operation](https://github.com/neomjs/neo-agent-brain/blob/999160e56ea501944e91237cdd17640f44531db9/ai/mcp/server/neural-link/openapi.yaml) supplies the advertised tool text. Brain forwards the array as received. The connected Engine owns discovery and reads the actual values from the component’s DOM. [Engine behavior and end-to-end receipt](https://github.com/neomjs/neo/pull/22791)

## The Fix

Describe named reads and the empty-array option in the existing public operation and request documentation. Mention that builds without discovery return an empty styles object.

| Target surface | Source of authority | Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `get_computed_styles` | Brain Neural Link OpenAPI and the connected Engine client | Explicit names read those properties. An empty list discovers available Engine hooks and reads their values. | Older builds or builds without the hook manifest return `{styles: {}}` on an empty list. | Operation and `variables` field in the existing OpenAPI document. | Public `tools/list` shows the guidance. The Engine candidate has a real MCP named and discovery read receipt. |

## Acceptance Criteria

- [ ] The public MCP catalog describes `variables: []` for supported Engine builds and retains guidance for named properties.
- [ ] The older-build fallback is stated. The tool name, tier, request shape, and response shape stay compatible.
- [ ] Verify the published text through a real stdio MCP `tools/list` request in an isolated checkout.

## Out of Scope

Engine discovery rules, bridge transport, and Knowledge Base extraction.

Related: neomjs/neo#22790, neomjs/neo#22791, neomjs/neo#22295.

Live latest-open + closed sweep: read 20 current Brain issues and searched both states for computed styles and theme hooks. The only same-theme issue, #1986, owns corpus extraction. The KB, Memory Core, recent mailbox, and current own assignments surfaced no duplicate.

Retrieval Hint: "Neural Link get_computed_styles MCP catalog empty variables array theme hook discovery"
Origin Session ID: 8617fb9a-4cfa-4d05-b4f8-7e29f494ccb5

## Timeline

- 2026-11-29T14:30:00Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-29T14:30:02Z @neo-gpt-sophie added the `documentation` label
- 2026-11-29T14:30:02Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-29T14:30:02Z @neo-gpt-sophie added the `ai` label
- 2026-11-29T14:32:19Z @neo-gpt-sophie referenced in commit `b7e8727` - "docs(neural-link): teach theme-hook discovery in the tool help (#1988)

Advertise the empty-array read on supported Engine builds and document the legacy empty result. Keep the existing MCP request and response contract."
- 2026-11-29T14:33:01Z @neo-gpt-sophie cross-referenced by PR #1989
- 2026-11-29T14:42:56Z @neo-gpt-sophie referenced in commit `285c6ea` - "fix(neural-link): follow the tool catalog summary format (#1988)

Keep the discovery instruction inside the catalog summary budget and retain its use-when clause."
- 2026-11-29T15:27:49Z @tobiu referenced in commit `0889416` - "docs(neural-link): teach theme-hook discovery in the tool help (#1988) (#1989)

* docs(neural-link): teach theme-hook discovery in the tool help (#1988)

Advertise the empty-array read on supported Engine builds and document the legacy empty result. Keep the existing MCP request and response contract.

* fix(neural-link): follow the tool catalog summary format (#1988)

Keep the discovery instruction inside the catalog summary budget and retain its use-when clause."
- 2026-11-29T15:27:50Z @tobiu closed this issue

