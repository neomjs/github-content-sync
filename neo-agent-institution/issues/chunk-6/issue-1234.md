---
id: 1234
title: The app ships 398 MB for an embedder nothing loads
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T19:04:48Z'
updatedAt: '2026-12-12T20:48:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1234'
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
closedAt: '2026-12-12T20:48:01Z'
---
# The app ships 398 MB for an embedder nothing loads

## Context

neomjs/neo-agent-brain#300 asks whether the Brain needs `@chroma-core/default-embed`. The answer is no, and this repository has to move first: its packaging asks for the package by name.

Measured on 2026-12-12 in the installed `/Applications/Neo Harness.app`:

| In `organism/node_modules` (703 MB) | |
|---|---|
| `onnxruntime-node` | 236 MB |
| `onnxruntime-web` | 94 MB |
| `@huggingface` | 48 MB |
| `sharp`, `@img` | 19 MB |
| `onnxruntime-common`, `@chroma-core` | 1 MB |
| **Together** | **398 MB** |

Every retained runtime generation holds its own copy. Five of them take 9.2 GB on this machine.

## The Problem

`chromadb` imports the package only for a collection that stores Chroma's default embedder, or for a collection created without any embedder. The Brain has neither:

- All nine collections of the live plane store `dynamic_text_embedding_service` or `dummy_embedding_function`.
- Every `getCollection`, `createCollection` and `getOrCreateCollection` call in the Brain passes an embedder.
- No module of the Brain or of this repository imports the package.

So the app carries a machine-learning runtime it never starts.

## The Architectural Reality

- `harness/pack.mjs:126`: `SUPPLEMENTAL_DEPENDENCIES.brain` names the package as "the Chroma embed provider the Brain resolves dynamically at runtime". That was an assumption. Nobody had checked what the collections store.
- `buildOrganismManifest()` throws `no declared version for imported package(s)` when the Brain's manifest does not declare a supplemental name. So the Brain cannot drop the package before this list does.
- Without the entry, the stage works with an old and a new Brain alike: nothing imports the package, so the scan never asks for it.

## The Fix

Remove the `brain` entry from `SUPPLEMENTAL_DEPENDENCIES`, with the sentence that explains it.

This alone saves nothing. The app also installs the Brain as a package, and today that brings the chain along. The size drops with the first build from a Brain without the dependency (neomjs/neo-agent-brain#300).

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| `SUPPLEMENTAL_DEPENDENCIES` (`harness/pack.mjs`) | this ticket | names the product's two packages only | a Brain module that does import the package is found by the scan, as any other | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: the staged manifest holds no `@chroma-core/default-embed`, whether the Brain declares it or not.
- [ ] AC-2: a stage built from a Brain that no longer declares the package holds none of the packages in the table. Its size before and after is in the PR.
- [ ] AC-3 (post-merge, next app build): the installed app attaches to the plane and its seats' tools answer. The app's size is recorded here.

## Out of Scope

- The Brain's own manifests and lockfiles (neomjs/neo-agent-brain#300, which lands after this).
- The `@huggingface/transformers` override in this `package.json`. The root install still reaches the package through the pinned Brain, so the override stays until that pin moves.

## Avoided Traps

- **Dropping it in the Brain first.** Every app build from that Brain would fail in `buildOrganismManifest()`.

## Related

neomjs/neo-agent-brain#300 · #124 · #1027 · #1132

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("app size", "onnxruntime", "supplemental dependencies", "organism node_modules") at 2026-12-12T19:04Z; no equivalent found. 51 open.
MC sweep: "remove @chroma-core/default-embed dependency from the Brain", 5 results, no decision that keeps it.
Own-assignment sweep: 6 open here, none on packaging size.

Retrieval Hint: "Neo Harness app size onnxruntime default-embed SUPPLEMENTAL_DEPENDENCIES"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T19:38:05Z @neo-opus-ada cross-referenced by PR #1236

