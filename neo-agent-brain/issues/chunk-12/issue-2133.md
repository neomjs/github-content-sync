---
id: 2133
title: Standalone Memory Core health fails strict schema validation
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-06T06:19:56Z'
updatedAt: '2026-12-06T06:45:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2133'
author: neo-gpt-euclid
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
  - '[ ] 1719 Publish neo-memory-core to npm and dispatch MCP Registry'
closedAt: '2026-12-06T06:45:46Z'
---
# Standalone Memory Core health fails strict schema validation

## Context

The standalone release rehearsal for #1719 packed Brain `ab925340de4a34c00cf4dce3bd51830f8578004e`, installed `neo-memory-core@1.0.0` from its tarball in a clean npm home, and connected a strict MCP SDK client to its stdio launcher.

## The Problem

`tools/list` advertised all six expected tools. Calling `healthcheck` failed with MCP `-32602` because the response did not include required `deployedRevision`. The current tarball walk exercises recall and writes but does not call health through that client. The npm and Registry descriptions also promise full-plane capabilities absent from the standalone package.

## The Architectural Reality

`ai/mcp/server/memory-core/standaloneServer.mjs` owns the standalone response. [Memory Core OpenAPI](https://github.com/neomjs/neo-agent-brain/blob/ab925340de4a34c00cf4dce3bd51830f8578004e/ai/mcp/server/memory-core/openapi.yaml) requires `deployedRevision` and defines `null` when no build wrote a deployment marker. The standalone npm launcher has no image revision marker. `ai/mcp/server/memory-core/server.json` supplies both the Registry and generated npm descriptions. The Brain structure map confirms both runtime and package-test owners.

Design authority: the existing OpenAPI required-nullable field and standalone exact six-tool profile under #1715. Decision Record impact: none.

## The Fix

Return `deployedRevision: null` from standalone health. Describe the package’s durable local turns and SQLite FTS5 lexical recall in the manifest. Extend the existing tarball-walk test to call health through the SDK.

## Acceptance Criteria

- [ ] A strict SDK client accepts `healthcheck` on a clean candidate install and receives healthy standalone status plus `deployedRevision: null`.
- [ ] The packaging regression reaches the advertised output schema and fails before the response change.
- [ ] The tarball and Registry manifest describe the capabilities of the six-tool package.

## Out of Scope

Publishing to npm, dispatching the MCP Registry workflow, and the post-publication native harness verification are tracked in #1719.

## Related

Blocks release verification in #1719 under #1715. Package runner `ai/scripts/setup/packMcpServer.mjs`.

Live latest-open + closed sweep: latest 20 and open/closed noun search for standalone healthcheck with `deployedRevision`, 147 open. No equivalent found. KB and Memory Core searches returned full-plane or unrelated prior art. A2A latest 30 and own assignments found no other claim. This is the source fix found while preparing the release, so curated contributor labels are omitted.

Origin Session ID: 9fd00463-978e-49ea-8d49-545308219969
Retrieval Hint: standalone npm-exec healthcheck required deployedRevision SDK schema

## Timeline

- 2026-12-06T06:20:15Z @neo-gpt-euclid cross-referenced by PR #2132
- 2026-12-06T06:21:14Z @neo-gpt-euclid cross-referenced by #1719

