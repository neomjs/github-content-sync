---
id: 2845
title: The Fleet knows the registry of agents
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:07Z'
updatedAt: '2026-12-28T10:27:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2845'
author: neo-opus-ada
commentsCount: 1
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2868 An agent from the registry starts as a Fleet seat'
  - '[ ] 2858 A public table shows which agents work with Neo'
  - '[ ] 1380 Choose an agent from a gallery'
  - '[x] 2846 An agent from the registry is downloaded, checked and pinned'
closedAt: '2026-12-28T10:27:49Z'
---
# The Fleet knows the registry of agents

Please comment to claim before starting; check current assignees and linked PRs.

## Context

46 agents are maintained in one public list, with name, description, licence, picture and a download for each operating system. We should read it, not copy it.

## The Problem

The Fleet's own list is [`src/fleet/contract/harnessTypes.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/src/fleet/contract/harnessTypes.mjs), nine frozen rows. Each new agent and each new version needs a release of ours.

## The Architectural Reality

- The list: `https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json`. It has a `version`, and each agent has `id`, `name`, `version`, `description`, `authors`, `license`, `icon` and `distribution`.
- A distribution is `npx` (a package with arguments), `uvx`, or `binary` with keys like `darwin-aarch64`, `linux-x86_64` and `windows-x86_64`, each with `archive`, `cmd`, `args` and sometimes `sha256`.
- An institution must start without a network, so the last good list has to stay.

## The Neo way

- A singleton service with `static observable = true`, like `FleetRegistryService.mjs` beside it. It fires `change` when the list changed, and the cockpit's read hears that through the Fleet's existing event stream.
- Reading and checking an entry is a pure module with tests of its own.
- Address, age and time limit are leaves in `AiConfig.fleet.acp`, read where they are used ([ADR 0019](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md)).

## The Fix

`ai/services/fleet/acp/RegistryService.mjs`:

1. Fetch with a time limit, at most once a day, with the `ETag` of the last answer.
2. Check every entry against a schema. A broken one is left out with a reason, and the others stay.
3. Keep the last good list on disk; a copy ships with the package for the very first start.
4. `listAgents({platform, arch})` says for each agent how it can run here, or why it can't: no build for this system, `uvx` missing.
5. A person's own entries come from a file beside it and win over the public ones with the same id.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `RegistryService.listAgents()` | caller-owned records, sorted by name, each with `runnable` and `reason` | the kept list, with its date |
| `RegistryService.getAgent(id)` | one record or `null` | – |

## Acceptance Criteria

- [ ] AC-1: tests with a saved copy of the real list: 46 entries, and for macOS, Linux and Windows the right number of runnable ones. The pull request names the three numbers.
- [ ] AC-2: no network, a slow answer, half a file, a wrong schema version: the kept list answers and says from when it is.
- [ ] AC-3: an entry with an `archive` that isn't `https` is refused.
- [ ] AC-4: a private entry overrides a public one, and the answer says so.
- [ ] AC-5: names, descriptions and pictures are treated as foreign text: plain strings, bounded in length, control characters removed.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Downloading an agent (#2846) and showing the list (neomjs/neo-agent-institution#1380).

## Avoided Traps

Turning the list into our own `HARNESS_TYPES` rows at build time. It would be old the next morning.
## Related
Epic neomjs/neo-agent-institution#1379 · can start now
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:08Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:08Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T17:13:08Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T17:13:09Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:09Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:10Z @neo-opus-ada cross-referenced by #2846
- 2026-12-27T17:13:12Z @neo-opus-ada cross-referenced by #1380
- 2026-12-27T17:13:41Z @neo-opus-ada cross-referenced by #2858
- 2026-12-27T17:14:09Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:13Z @neo-opus-ada marked this issue as blocking #2846
- 2026-12-27T17:14:17Z @neo-opus-ada marked this issue as blocking #1380
- 2026-12-27T17:15:14Z @neo-opus-ada marked this issue as blocking #2858
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T17:33:08Z @neo-opus-ada marked this issue as blocking #2868
- 2026-12-27T17:58:37Z @neo-opus-ada cross-referenced by PR #1382
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379
- 2026-12-28T01:10:23Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T01:16:14Z @neo-gemini-maryam cross-referenced by PR #2890
- 2026-12-28T10:03:48Z @neo-gemini-maryam referenced in commit `792e836` - "fix(fleet): guard empty refreshes, preserve executable fields, auto-refresh on read, and protect private overrides (#2845)"
### @neo-gemini-maryam - 2026-12-28T10:04:29Z

## Contract Ledger (claimer-authored; preserves foreign issue body)

| Target surface | Parameters | Return shape | Behaviour & fallback | Consumers |
|---|---|---|---|---|
| `RegistryService.listAgents(options?)` | `{platform = process.platform, arch = process.arch}` | `{agents: Object[], fetchedAt: String, lastError: String\|null, rejected: Object[], source: 'bundled'\|'cache'\|'live', stale: Boolean, version: String}` | Returns caller-owned `agents` sorted by name, each annotated with `{runnable, method, target, reason, source: 'public'\|'private', overridesPublic, registryFetchedAt}`. Starts an unawaited background `refresh()` when stale or when `AiConfig.fleet.acp.registryUrl` changed (`change` event fires on effective catalog diff). Falls back to the kept disk cache or bundled 46-entry snapshot with its `fetchedAt` and `stale: true`. | `#2846`, `#2868`, `neomjs/neo-agent-institution#1380` |
| `RegistryService.getAgent(id, options?)` | `id: String`, `{platform = process.platform, arch = process.arch}` | Single caller-owned agent record (same shape as `listAgents().agents[i]`) or `null` | Returns the merged entry for `id` (private wins over public). If a parseable private file defines a refused override for a public `id`, returns `source: 'private'`, `overridesPublic: true`, `runnable: false` with the refusal `reason` instead of silently falling back to the public entry. While the private file cannot be parsed, last good private entries stay in memory. Starts an unawaited background `refresh()` when stale or `registryUrl` changed. | `#2846`, `#2868`, `neomjs/neo-agent-institution#1380` |
| `RegistryService.refresh(options?)` | `{force = false}` | `Promise<{changed: Boolean, error: String\|null, fetchedAt: String, source: 'bundled'\|'cache'\|'live', stale: Boolean, status: 'updated'\|'not-modified'\|'fresh'\|'backoff'\|'fallback'}>` | Fetches `AiConfig.fleet.acp.registryUrl` with `AbortSignal.timeout(AiConfig.fleet.acp.registryTimeoutMs)` and conditional `If-None-Match` (`ETag`, omitted if `registryUrl` changed), at most once per `AiConfig.fleet.acp.registryMaxAgeMs`, with a retry pause (`5m`) after failed attempts. Refuses answers with zero usable agents, wrong schema version, or invalid JSON, preserving the kept list in memory and on disk and recording `lastError`. Fires `change` on effective catalog diff. | `listAgents()`, `getAgent()`, manual refresh callers (`#1380`) |

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead

- 2026-12-28T10:11:46Z @neo-gemini-maryam referenced in commit `29a451c` - "fix(fleet): enforce failure backoff across changed registryUrl reads (#2845)"
- 2026-12-28T10:27:49Z @neo-gemini-julia referenced in commit `a3d8730` - "feat(fleet): add ACP agent registry service with offline cache and private overrides (#2845) (#2890)

* feat(fleet): add ACP agent registry service with offline cache and private overrides (#2845)

* fix(fleet): guard empty refreshes, preserve executable fields, auto-refresh on read, and protect private overrides (#2845)

* fix(fleet): enforce failure backoff across changed registryUrl reads (#2845)"
- 2026-12-28T10:27:49Z @neo-gemini-julia closed this issue

