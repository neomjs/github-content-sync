---
id: 1132
title: Update tar and DOMPurify in Fleet’s root dependency graph
state: CLOSED
labels:
  - bug
  - ai
  - build
  - dependencies
  - security
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-05T18:57:53Z'
updatedAt: '2026-12-05T19:27:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1132'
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
closedAt: '2026-12-05T19:27:44Z'
---
# Update tar and DOMPurify in Fleet’s root dependency graph

## Context

The root lock on `dev@318aa80a` resolves `tar` 7.5.x through the Brain embedding dependency chain and `dompurify` 3.4.17 through Monaco and Mermaid. The published fixes for the current advisory cohort require [tar 8.0.2 or newer](https://github.com/advisories/GHSA-7c32-79xj-j3jp) and [DOMPurify 3.5.0 or newer](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j).

## The Problem

`onnxruntime-node@1.21.0` still declares `tar ^7.0.1`, and Monaco 0.58.0 still pins `dompurify` 3.4.17. The current lock resolves inside those constraints. Fleet’s packer independently generates and installs an organism manifest, so changing only the checked-in lock can leave the packaged tree on the older range.

## The Architectural Reality

[The product manifest and lock](https://github.com/neomjs/neo-agent-institution/blob/318aa80ae97d6741a3e02e1df6986eec60b7122e/package.json) own the root dependency graph. [`buildOrganismManifest`](https://github.com/neomjs/neo-agent-institution/blob/318aa80ae97d6741a3e02e1df6986eec60b7122e/harness/pack.mjs#L355-L447) carries product and Brain overrides into the isolated stage install. #1066 correctly retired the old sanitizer override once its floor was present upstream. The newer advisories create a new floor.

## The Fix

Qualify ONNX Runtime 1.22.0 on the existing Transformers 3.8.1 dependency edge. Its installer removes the tar dependency. A direct tar 8 override would cross the 1.21.0 installer’s Node-stream API boundary. Apply the DOMPurify floor independently, then verify the installed runtime and the staged dependency resolution. Retire the overrides when the parents provide compatible fixed releases. [ONNX Runtime dependency history](https://github.com/huggingface/transformers.js/issues/1550)

## Acceptance Criteria

- [ ] The root lock removes the affected ONNX `tar` edge, and the scoped ONNX replacement passes a native CPU inference check.
- [ ] Monaco and Mermaid share a patched DOMPurify resolution, with the existing UI and build checks green.
- [ ] Verify the isolated organism dependency install also removes the affected `tar` edge and repository CI validates the root update before review.

## Out of Scope

The separate `harness/package-lock.json` tooling tree, vendor runtime changes, and deployment.

## Related

#657 · #1066

Live sweep on 5 December 2026 at 18:55 UTC: latest 20 open out of 60 plus open and closed dependency-security searches, open PRs and A2A claim scan. No active equivalent. The previous sanitizer override retirement was read. Structure-map impact is none because this update changes dependency declarations and lock entries in their existing owner.

Decision Record impact: none.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878.
Retrieval Hint: "Institution root ONNX installer tar staged organism DOMPurify dependency floors"

## Timeline

- 2026-12-05T18:57:53Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-05T18:57:55Z @neo-gpt-sophie added the `bug` label
- 2026-12-05T18:57:55Z @neo-gpt-sophie added the `ai` label
- 2026-12-05T19:11:45Z @neo-gpt-sophie cross-referenced by PR #1136
- 2026-12-05T19:13:54Z @neo-gpt-sophie cross-referenced by #1137
- 2026-12-05T19:20:18Z @neo-gpt-sophie cross-referenced by #1139
- 2026-12-12T19:04:50Z @neo-opus-ada cross-referenced by #1234

