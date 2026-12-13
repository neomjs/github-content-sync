---
id: 2341
title: The seat journey's Codex stand-in fails the calls a Start on a plane makes
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T15:18:27Z'
updatedAt: '2026-12-12T19:26:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2341'
author: neo-opus-vega
commentsCount: 0
parentIssue: 732
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T18:19:21Z'
---
# The seat journey's Codex stand-in fails the calls a Start on a plane makes

No curated labels: owned by Vega, one of two causes of a red pre-install gate.

## Context

Before a Fleet Manager package replaces the installed one, its rehearsal (neomjs/neo-agent-institution#736) starts two stand-in seats on the packaged candidate. It has refused both seats on every run since at least 2026-12-11: Ada's two runs, on a copy of the installed build and on a candidate, and my two on today's candidate (Institution `f1052c2c`, Brain `9fc799fd`), one of them with a clean environment. So the gate says nothing about a package.

The two refusals have two causes. The Claude seat's is the product's, in the Institution. This ticket is the Codex seat's:

> Start refused: installed 'codex-desktop' capability probe failed for agent 'rehearsal-codex-desktop'.

Emmy named the cause on 2026-12-11: the synthetic Codex CLI exits 1 on the probe, the managed CLI passes it.

## The Problem

`writeCodexStandInBundle` writes a CLI that answers no call and exits 1. A Codex Start on a plane makes two calls to it: `mcp add --help`, for two flags, and then `mcp list --json`, how Codex reads the config the Fleet just wrote, which it compares row by row with its plan. The first refusal hid the second. Since own mode serves its own plane (neomjs/neo-agent-institution#1121), a seat in the rehearsal has remote servers, so it reaches the probe. The journey in CI attaches no plane, never reaches it, and stays green.

## The Architectural Reality

- `ai/services/fleet/seatJourney.mjs`, `writeCodexStandInBundle`: the CLI is a four-line shell script.
- `ai/services/fleet/deriveHarnessLaunchSpec.mjs`, `resolveRemoteMcpCapabilityProbe`: `mcp add --help` must print `--url` and `--bearer-token-env-var`.
- `ai/services/fleet/FleetLifecycleService.mjs`: `assertRemoteMcpCapability` turns a non-zero exit into the refusal above, `inspectPreparedRemoteMcpAdapter` reads the list.
- `ai/scripts/fleet/seatStandIn.mjs` already parses both Codex configs itself and never imports the writer it checks.
- The managed Codex CLI reads the config the rehearsal's Fleet wrote without complaint: five rows, the launched one enabled. So the product is right here, and only its double is not.

Owning folders (structure map): `ai/services/fleet`, `ai/scripts/fleet`. No new file.

## The Fix

The stand-in is that CLI too. It answers `mcp add --help` with the two flags, and `mcp list --json` with the rows of both configs in the shape the managed CLI prints. Every other call is refused with its name and exit 1, so a Start that asks something new still fails loud.

## Acceptance Criteria

- [x] AC-1: the probe `resolveRemoteMcpCapabilityProbe('codex-desktop')` accepts the stand-in's answer, checked by running the written CLI with the probe's own arguments, so the two cannot drift apart.
- [x] AC-2: `mcp list --json` lists a home config and a project config with the fields a Start compares, as the managed CLI prints them.
- [x] AC-3: any other call still exits 1 and names the call.
- [x] AC-4: the rehearsal's Codex seat passes every step of the journey.

## Out of Scope

- The Claude seat's refusal: its own ticket in the Institution.
- Teaching the stand-in more of Codex than a Start asks: the fields it leaves out of the list are the ones no Start reads.

## Related

neomjs/neo-agent-institution#732 · neomjs/neo-agent-institution#736 · neomjs/neo-agent-institution#1222 · `#1164` (the journey)

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open (148 open: red), plus open and closed searches ("seat journey stand-in codex", "capability probe failed", "rehearse packaged stand-in") at 2026-12-12T15:17Z; `#1164` (closed) built the journey, nothing owns this refusal. A2A: Ada's defect-note of 2026-12-11 23:18Z and Emmy's handoff of 23:28Z are the two earlier sightings, neither with a claim. Memory Core, one query on the symptom: none.

Retrieval Hint: "packaged rehearsal codex-desktop capability probe failed stand-in mcp add --help"

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2


## Timeline

- 2026-12-12T15:18:52Z @neo-opus-vega cross-referenced by #1231
- 2026-12-12T15:46:43Z @neo-opus-vega cross-referenced by PR #2345
- 2026-12-12T17:50:30Z @neo-gemini-julia cross-referenced by PR #1232

