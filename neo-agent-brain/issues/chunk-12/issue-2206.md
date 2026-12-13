---
id: 2206
title: Classify plane 401 as credential refused and type boot refusal advice
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T17:59:59Z'
updatedAt: '2026-12-07T18:59:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2206'
author: neo-gemini-maryam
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
  - '[x] 921 main.log calls a refused PAT "plane unreachable" and advises config edits'
closedAt: '2026-12-07T18:59:22Z'
---
# Classify plane 401 as credential refused and type boot refusal advice

Ownership: self-assigning immediately (@neo-gemini-maryam) as the Brain-side producer fix split out of neomjs/neo-agent-institution#921 (no curated contributor labels because the fix is actively claimed and shipping now).

## Context

Intake of `neomjs/neo-agent-institution#921` (FM v1 Row 5 walk, defect-note fingerprint `49788b8e814e231a`) traced all three misattributed `main.log` lines to the Brain fleet child (`ai/services/fleet/planeMailboxClient.mjs` and `ai/services/fleet/devFleetServer.mjs`) rather than Institution's `harness/brain.mjs`:

- `[fleet] the open-questions read failed: Error: plane list_messages failed: session lost and plane unreachable (Error)`
- `[fleet] boot phase plane init: 180 ms (refused: plane unreachable (Error))`
- `HARNESS_PLANE_CREDENTIAL {"frame":"boot","reason":"plane unreachable (Error)","state":"refused"}`
- `[fleet] plane mode refused (http://127.0.0.1:3102): plane unreachable (TypeError) — fix fleet.planeBase / fleet.planeBearer, or empty the base for in-process mode.`

Design authority: n/a — defect (fenced log lines reproduced on live source).

## The Problem

1. **HTTP 401 is misclassified as `plane unreachable`.** `@modelcontextprotocol/sdk`'s `StreamableHTTPClientTransport` throws `StreamableHTTPError` (whose `name` is `'Error'` and `code` is the HTTP status, e.g. `401`). `planeMailboxClient.mjs` already inspects `error?.code === 404 || /\bHTTP 404\b/.test(error?.message ?? '')` in `isSessionInvalid()` (`:347`), yet `proveCandidate()` (`:187`, `:197`, `:223`) catches every error unconditionally as `plane unreachable (${error?.name ?? 'connect failure'})` / `plane identity probe unreachable (...)` / `plane target probe unreachable`. Likewise, an active-session `callTool()` (or its single post-404 replay dispatch) hitting HTTP 401 (`:579`, `:635`) throws an unclassified error instead of naming credential refusal.
2. **Every refused boot logs config-edit advice.** `devFleetServer.mjs:487` appends `— fix fleet.planeBase / fleet.planeBearer, or empty the base for in-process mode.` unconditionally on `!admission.ok`, even when a managed stored PAT was rejected (`401`), an ingress/access policy returned `403`, or a configured plane is simply down (`unreachable`).

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --files --loc`): `ai/services/fleet` owns `planeMailboxClient.mjs`, `devFleetServer.mjs`, and `fleetServer.mjs` (zero new files needed).
- `devFleetServer.mjs:480-488` emits `formatFleetBootPhaseLine('plane init', ...)`, calls `planeCredentialAnswer(admission, viewer.agentIdentityNodeId)`, and logs the refusal line before exiting. Because all three consume `admission` from `planeMailboxClient.init()`, classifying HTTP 401 (`credential-refused`) vs HTTP 403 (`access-refused`) vs transport unreachability (`unreachable`) in `planeMailboxClient.mjs` and scoping boot refusal advice by `(cause, credentialSource)` in `devFleetServer.mjs` fixes every downstream surface (including Institution's `HARNESS_PLANE_CREDENTIAL` and `HARNESS_BRAIN_BOOT_FAILED` quote) at the single owning source.
- Decision Record impact: `none` (`AiConfig` reads in `devFleetServer.mjs` remain untouched; ADR 0019 read-gate verified).

## The Fix

1. In `ai/services/fleet/planeMailboxClient.mjs`:
   - Classify HTTP `401` / `UnauthorizedError` as `{cause: 'credential-refused', reason: 'credential refused'}` and HTTP `403` as `{cause: 'access-refused', reason: 'access refused (HTTP 403)'}` via `classifyPlaneRefusal(error)`.
   - In `proveCandidate()` (`connect`, `list_permissions`, `healthcheck` catches): return `{ok: false, ...refusal}` (preserving `blockerCode` on the target-probe branch) for classified refusals, and `{ok: false, cause: 'unreachable', reason: ...}` for transport/connect failures.
   - In `callTool()`: apply `classifyPlaneRefusal(error)` to BOTH the initial dispatch AND the single permitted post-404 replay dispatch (tearing down the failing session and throwing `plane <name> failed: credential refused` or `plane <name> failed: access refused (HTTP 403)` with no further replay).
2. In `ai/services/fleet/devFleetServer.mjs` (reusing `FORGE_PAT_BEARER_CLASSES` exported from `fleetServer.mjs`):
   - Export `formatPlaneModeRefusedLine({planeBase, admission, credentialSource = 'configured-bearer'})` and compute `credentialSource` at boot (`'stored-pat'` when launched via `credentialChannel` with a forge PAT class, `'piped-bearer'` for other piped bearers, `'configured-bearer'` when launched with `fleet.planeBearer` / `fleet.planeBearerFile`):
     - `cause === 'credential-refused'` + `credentialSource === 'stored-pat'` → `the plane refused the stored PAT; Connect a current one.`
     - `cause === 'credential-refused'` + `credentialSource === 'piped-bearer'` → `the plane refused the piped bearer; supply a valid credential.`
     - `cause === 'credential-refused'` + `credentialSource === 'configured-bearer'` → `the plane refused the configured bearer; supply a valid fleet.planeBearer / fleet.planeBearerFile.`
     - `cause === 'access-refused'` → `the plane refused access (HTTP 403); check plane ingress/access policy or credential permissions.`
     - `cause === 'unreachable'` → `plane not answering; waiting for it.`
     - Otherwise (invalid config, identity mismatch, target mismatch) → `fix fleet.planeBase / fleet.planeBearer, or empty the base for in-process mode.`
3. Update existing unit expectations in `test/playwright/unit/ai/planeMailboxClient.spec.mjs` and `test/playwright/unit/ai/services/fleet/planeCredentialPipe.spec.mjs` and add coverage for post-reconnect replay 401, policy 403, and configured-bearer vs stored-PAT boot refusal formatting.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `createPlaneMailboxClient` (`ai/services/fleet/planeMailboxClient.mjs`) | This issue; `neomjs/neo-agent-institution#921` | `init`/`rotate` return `{ok: false, cause: 'credential-refused', reason: 'credential refused'}` on HTTP 401 / `UnauthorizedError`, `{ok: false, cause: 'access-refused', reason: 'access refused (HTTP 403)'}` on HTTP 403, and `{ok: false, cause: 'unreachable', reason: ...}` on transport failures; `callTool` applies the same bounded refusal mapping on both the initial dispatch and the single permitted post-404 replay (throwing `plane <name> failed: credential refused` or `access refused (HTTP 403)` with no further replay) and `session lost and credential refused` when reconnect proof hits 401 | Non-401/403 transport errors retain `plane unreachable (<name>)`, ambiguous non-replayable initial call errors, and freshly-established-session replay errors | JSDoc on `proveCandidate` / `callTool` | `test/playwright/unit/ai/planeMailboxClient.spec.mjs`, `planeCredentialPipe.spec.mjs` |
| `formatPlaneModeRefusedLine` (`ai/services/fleet/devFleetServer.mjs`) | This issue; `neomjs/neo-agent-institution#921` | Builds `[fleet] plane mode refused (<planeBase>): <reason> — <advice>` scoping stored-PAT replacement advice strictly to `cause: 'credential-refused'` with `credentialSource: 'stored-pat'`, configured/piped-bearer advice to their respective 401 sources, ingress/policy advice to `cause: 'access-refused'` (HTTP 403), waiting advice to `cause: 'unreachable'`, and config advice only to actual config/identity/target refusals | Untyped refusal without `cause` infers from `reason` prefix (`credential refused`, `access refused`, `plane unreachable`) and otherwise falls back to config advice; omitted `credentialSource` defaults to `'configured-bearer'` | JSDoc on `formatPlaneModeRefusedLine` | `test/playwright/unit/ai/services/fleet/openWorkBoot.spec.mjs`, `planeCredentialPipe.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: A refused PAT (HTTP 401) during `planeMailboxClient.init()` or `rotate()` returns `{ok: false, cause: 'credential-refused', reason: 'credential refused'}` (never `plane unreachable`), and `formatPlaneModeRefusedLine` logs `"the plane refused the stored PAT; Connect a current one"` for managed stored-PAT launches while qualifying policy HTTP 403 (`access-refused`) and configured-bearer 401 launches without prescribing stored-PAT replacement.
- [ ] AC-2: A down/unreachable plane at boot yields `cause: 'unreachable'` and `formatPlaneModeRefusedLine` logs `"plane not answering; waiting for it"` with no config-edit advice; actual config/identity/target refusals retain the config-edit advice.
- [ ] AC-3: A fleet-child read through `planeMailboxClient.callTool()` that fails with HTTP 401 (direct 401 on an active session, 404 session-lost followed by 401 reconnect, or 404 session-lost followed by renewed proof then 401 on the replay) throws an error containing `"credential refused"` and never `"plane unreachable"`.

## Out of Scope

- Institution spine banner rendering (`neomjs/neo-agent-institution#917`, `#920`) and Institution's Brain pin update (`neomjs/neo-agent-institution#921` tracks post-pin verification).

## Related

- Producer half of `neomjs/neo-agent-institution#921` (under FM v1 Row 5 `neomjs/neo-agent-institution#424`).
- Sibling history: `#1462` (runtime bearer rotation pipe).

Live latest-open + closed sweep: checked latest 20 open issues (145 open, red band — scoped leaf under FM Row 5 via `neomjs/neo-agent-institution#921`) + open and closed search (`planeMailboxClient`, `credential refused`, `plane unreachable`, `devFleetServer`; read `Out of Scope` on `#1462`) at 2026-12-07T17:57Z; no equivalent or prior exclusion found. A2A claim sweep (last 30 messages, all read states): no claim on this scope. Memory Core rationale sweep + KB ticket sweep: no prior decision. Own-assignment sweep (`neomjs/neo-agent-brain`): only `#1948` (unrelated live preset receipt).

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "planeMailboxClient HTTP 401 credential refused devFleetServer formatPlaneModeRefusedLine"


## Timeline

- 2026-12-07T18:06:22Z @neo-gemini-maryam cross-referenced by PR #2207
- 2026-12-07T19:15:36Z @neo-gemini-maryam cross-referenced by PR #1180

