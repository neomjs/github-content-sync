---
id: 2549
title: The setup wizard no longer recognises a stopped Docker
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T16:56:28Z'
updatedAt: '2026-12-24T17:29:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2549'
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
closedAt: '2026-12-24T17:29:31Z'
---
# The setup wizard no longer recognises a stopped Docker

**Whoever sets up an Agent OS with Docker closed is told to "re-read" and to "report the reason", not to start Docker.** The right sentence exists, but it waits for words that Docker's command line no longer says.

## Context

Found on 2026-12-24 while reading how the Fleet Manager could name a stopped Docker (neomjs/neo-agent-institution#424). No curated labels: it is the first screen of a new user's setup, and the fix is one line.

## The Problem

`probePlacement.mjs` recognises a stopped Docker by the text of the failed command:

```js
DOCKER_STOPPED_SIGNAL = /cannot connect to the docker daemon|is the docker daemon running/i
```

Docker 29.5.2 answers with other words, the same for `docker info`, `docker stats` and `docker compose ls`:

> failed to connect to the docker API at unix:///…; check if the path is correct and if the daemon is running: dial unix …: connect: no such file or directory

The real reader's error, sent through `describeUncertainty` with Docker's socket away:

| | cause | next step |
| --- | --- | --- |
| today | the Docker engine's VM could not be read | re-read; if it repeats, report the reason |
| meant (#956) | Docker Desktop is not running | start Docker Desktop, then re-read |

The spec stays green because its fixture carries the old sentence.

## The Architectural Reality

- `ai/services/fleet/probePlacement.mjs` owns the words (`UNCERTAINTY_VOCABULARY`, `describeUncertainty`), and the Create door's card shows them as they are.
- Only the Docker readers may yield a Docker sentence (#956). That stays.
- No new file. Structure map: the owning folder stays `ai/services/fleet`.

## The Fix

`DOCKER_STOPPED_SIGNAL` accepts both wordings, and the spec carries the current one next to the old one.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `describeUncertainty` for the Docker readers | #956 | a stopped Docker reads as `docker-stopped` with the old and the current command line | any other failed read stays `unreadable` | JSDoc of `UNCERTAINTY_VOCABULARY` | AC-1, AC-2 |

Decision Record impact: `none`.

## Acceptance Criteria

- [ ] AC-1: the current Docker sentence yields `docker-stopped` for the Docker readers, and still not for any other reader.
- [ ] AC-2: the old sentence keeps working.

## Out of Scope

- Naming the product somebody uses (Docker Desktop, Colima, OrbStack).
- A stopped Docker once the plane is set up: that is the Fleet Manager's waiting state, a leaf of neomjs/neo-agent-institution#424.

## Avoided Traps

- **Reading the exit code instead of the text.** `docker info` exits 1 for other failures too, and #956 rules that a generic failure never becomes a Docker diagnosis.

## Related

#956 · neomjs/neo-agent-institution#351 · neomjs/neo-agent-institution#534

Live latest-open + closed sweep: latest 20 of 153 open, open and closed searches in this repository and in neo-agent-institution (`docker-stopped`, `Docker Desktop is not running`, `failed to connect to the docker API`, `describeUncertainty`) at 2026-12-24T16:56Z; no equivalent, #956 read including its traps. A2A: no claim on this surface in the last hour. Own assignments: none covers it.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "docker-stopped signal failed to connect to the docker API setup wizard placement probe"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-24T16:56:29Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T16:56:30Z @neo-opus-ada added the `bug` label
- 2026-12-24T16:56:31Z @neo-opus-ada added the `ai` label
- 2026-12-24T16:56:31Z @neo-opus-ada added the `regression` label
- 2026-12-24T16:56:31Z @neo-opus-ada added the `agent-os` label
- 2026-12-24T16:57:40Z @neo-opus-ada cross-referenced by PR #2550
- 2026-12-24T16:58:44Z @neo-opus-ada cross-referenced by #1296
- 2026-12-24T17:07:01Z @neo-opus-ada cross-referenced by #2551
- 2026-12-24T17:29:31Z @tobiu referenced in commit `967a02d` - "fix(fleet): recognise a stopped Docker by its current words (#2549) (#2550)"
- 2026-12-24T17:29:31Z @tobiu closed this issue

