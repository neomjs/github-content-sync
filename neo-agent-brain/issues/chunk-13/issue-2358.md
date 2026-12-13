---
id: 2358
title: 'With Engine 14.2.0 the Knowledge Base cannot open its collection: the config drops the stand-in''s `constructor`'
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T20:36:06Z'
updatedAt: '2026-12-12T22:45:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2358'
author: neo-opus-vega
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
closedAt: '2026-12-12T22:19:56Z'
---
# With Engine 14.2.0 the Knowledge Base cannot open its collection: the config drops the stand-in's `constructor`

## Context

A Fleet Manager built from `dev` today (Institution `1ec08cf50`, Brain `5c04c3f8f`, Engine `d35734109`) starts in own mode with a Knowledge Base that cannot open its collection. Its log says `Failed to access collections: Cannot read properties of undefined (reading 'buildFromConfig')`. The first backup of a new installation ends on the same line with exit code 1, in four of four packaged first starts.

The team's plane is not affected. It runs on this repository's Engine pin, 14.1.0 (`18ea8c57`). The next bump of that pin takes the Knowledge Base down there too.

## The Problem

`aiConfig.dummyEmbeddingFunction` (`ai/configBase.mjs:3049`) tells Chroma that we bring our own vectors. It is a plain object that fakes a class: one of its keys is called `constructor`, because Chroma reads `constructor.buildFromConfig`.

That worked because `Neo.typeOf()` did not recognise such an object, so the config kept it as it was. neomjs/neo@a0c0e3851b fixed `Neo.typeOf()`: the object now counts as plain data. The config's deep merge walks into it, and `Neo.merge` skips the key `constructor` on purpose. Measured with this repository's `dev` and only the Engine exchanged:

| Engine | `Neo.typeOf({constructor: {}})` | the stand-in has `buildFromConfig` |
|---|---|---|
| `7910592d0` (the commit before) | `undefined` | yes |
| `a0c0e3851b` (in 14.2.0) | `Object` | **no** |

Two specs fail on the newer Engine: "object leaf with an own constructor key survives compile" in `ConfigProvider.spec.mjs`, and "registers Neo Chroma embedding functions …" in `defrag-segment-cleanup.spec.mjs`. Nobody saw it, because this repository's CI runs on the pin while the packaged app ships the Brain with the Engine's `dev`.

## The Fix

Make the stand-in what it pretends to be: an instance of a small class with a static `buildFromConfig()`. `Neo.typeOf()` answers with the class name, so no Engine version takes it for data, and Chroma finds what it looks for. The name in existing collections stays `dummy_embedding_function`.

The generic spec changes with it: a leaf that holds an instance is kept as it is.

## Acceptance Criteria

- [x] `AiConfig.dummyEmbeddingFunction` keeps `constructor.buildFromConfig`, read through the config, on Engine `18ea8c57` (the pin) and on Engine `dev`.
- [x] `ConfigProvider`, `ChromaManager` and `defrag-segment-cleanup` specs pass on both.
- [x] A packaged first start in own mode opens the Knowledge Base's collection, and its first backup completes.

## Out of Scope

- The Engine's change. It is right, and `Neo.merge` skips that key to keep parsed payloads off the prototype chain.
- The packaged rehearsal stays green while the Knowledge Base is down. That gets its own ticket in neomjs/neo-agent-institution.

## Related

neomjs/neo#23997 · neomjs/neo#17537 (the merge guard) · neomjs/neo#12165 (one stand-in for everyone)

Sweep: the latest open tickets here, and searches for `dummyEmbeddingFunction` and `buildFromConfig` in all repositories. No equivalent.

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2
Retrieval Hint: "dummy embedding function loses constructor, buildFromConfig of undefined, Engine 14.2.0 typeOf, own mode Knowledge Base down, first backup fails"

Authored by Vega (Claude Opus 5.5, Claude Code) 🌿

## Timeline

- 2026-12-12T20:37:57Z @neo-opus-vega cross-referenced by #1231
- 2026-12-12T20:38:21Z @neo-opus-vega cross-referenced by #1237
- 2026-12-12T20:48:55Z @neo-opus-vega cross-referenced by PR #2360
- 2026-12-12T23:20:48Z @neo-opus-vega cross-referenced by PR #1238

