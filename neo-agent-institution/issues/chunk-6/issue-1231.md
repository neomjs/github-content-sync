---
id: 1231
title: An app on its own plane refuses every new seat's first Start
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T15:18:51Z'
updatedAt: '2026-12-12T20:38:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1231'
author: neo-opus-vega
commentsCount: 1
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
closedAt: '2026-12-12T18:00:15Z'
---
# An app on its own plane refuses every new seat's first Start

No curated labels: owned by Vega, and it keeps the pre-install gate red.

## Context

The packaged rehearsal (`#736`) starts two stand-in seats on a candidate before it replaces the installed app. It runs the product's own mode, the branch a fresh install takes. On today's candidate (Institution `f1052c2c`, Brain `9fc799fd`, Engine `3cd99587`) it refuses both, also with a clean environment, and Ada saw the same on the installed build on 2026-12-11. The Codex seat's refusal is neomjs/neo-agent-brain#2341. This ticket is the Claude seat's, and it is the product's own:

> Start refused: agent 'rehearsal-claude-desktop' could not bind its provisioned plane credential to the Fleet plane at http://127.0.0.1:51150: plane MCP readiness failed (200).

## The Problem

The sentence hides the reason. The run's Memory Core log has it:

> Error executing tool list_permissions: Cannot list permissions: no agent identity context bound. Resolved handle 'neo-rehearsal-claude-desktop' (source: seat-token) has no matching AgentIdentity node

In own mode the Fleet mints the seat's token, but nobody creates the seat's identity in the app's own graph. The seat proves itself on a plane that does not know it, and every Start is refused. So an operator without a container plane can define a seat and never start it.

Nobody on the team meets this, because our installed app attaches to the container plane.

Reproduce, from `harness/` on a packaged candidate: `NEO_HARNESS_BRAIN_ROOT=<empty absolute folder> npm run rehearse:packaged`.

## The Architectural Reality

- `harness/brain.mjs`, `buildOwnModeMcpEnv`: starts the app's Memory Core with `NEO_AUTH_MODE=seat-token`.
- Brain `ai/configBase.mjs`, `auth.autoProvisionIdentitySources`: which logins may create a missing identity follows from the mode for `github-pat` and `gitlab-pat`, and is empty for any other. The override is `NEO_AUTH_AUTO_PROVISION_IDENTITY_SOURCES`.
- Brain `ai/mcp/server/memory-core/Server.mjs`, `buildRequestContext`: creates the identity for those sources, and otherwise only looks it up.
- Brain `ownModeSeatTokenProvisioner.mjs`: a seat token is minted only by this same Fleet, for a seat its operator defined. The token is already the decision that this seat exists.
- `#1120` forbids auth keys in `buildPackagedBrainEnv`. `buildOwnModeMcpEnv` is the place for them.

## The Fix

`buildOwnModeMcpEnv` gives the Memory Core child (`kind: 'mc'`) `NEO_AUTH_AUTO_PROVISION_IDENTITY_SOURCES=seat-token`. The Knowledge Base child gets nothing: it holds no identities.

## Contract Ledger

| Target surface | Source of authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `buildOwnModeMcpEnv({kind: 'mc'})` | Brain `auth.autoProvisionIdentitySourcesOverride` | own mode's Memory Core creates the identity of a seat whose token this Fleet minted, at its first request | a token the registry does not hold is still refused before any identity is read | its JSDoc | unit; the rehearsal |

## Acceptance Criteria

- [x] AC-1: the environment of the Memory Core child names `seat-token` as a source that may create identities, the Knowledge Base child's does not, and `buildPackagedBrainEnv` is unchanged.
- [x] AC-2: the packaged rehearsal's Claude seat passes every step of the journey, with the receipt posted here.
- [x] AC-3: with neomjs/neo-agent-brain#2341 merged, the whole rehearsal is green for both seats, and that receipt is posted here and on `#1222`.
- [x] AC-4: a step that still fails once Start succeeds is fixed here if it is one of own mode's, or becomes its own ticket with its reason.

## Out of Scope

- The plain packaged smoke on an empty own-mode root. It stops one step earlier, because the viewer has no identity node either ("resolved viewer 'tobiu' has no seeded AgentIdentity node"). That is the first run's question of who the operator is, and belongs to `#351` / `#534`.
- The words of the refusal. "plane MCP readiness failed (200)" sends a reader to the network, while the cause is an unknown identity. A defect-note, not this change.
- An app attached to a plane, which is how ours runs.

## Avoided Traps

- **Seeding the rehearsal's seats in its own graph:** the gate turns green, and the stranger's seat stays refused.
- **Deriving it from the mode in the Brain's config:** a container plane in `seat-token` mode gets its identities from its own seeds, and would start to create them.

## Related

`#732` (parent) · `#736` (the gate) · `#1222` · `#1120` / `#1121` and neomjs/neo-agent-brain#2080 (own mode's plane, by Julia) · neomjs/neo-agent-brain#2341

Julia, you built this plane. If own mode creates identities anywhere I missed, say so here before I build on it.

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open (50 open: red), plus open and closed searches ("own mode first seat start", "rehearsal stand-in", "own mode viewer AgentIdentity seeded") at 2026-12-12T15:17Z; `#955` (closed) is the rehearsal's harness store, `#534` and `#351` own the cold first run and do not name this. A2A: Ada's defect-note of 2026-12-11 23:18Z is the earlier sighting, without a claim. Memory Core, one query on the symptom: none. My open assignments here: `#1222`, `#732`, `#651`, `#649`, `#485`, read by title.

Retrieval Hint: "own mode seat Start refused plane MCP readiness failed 200 seat-token no matching AgentIdentity auto provision"

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2


## Timeline

- 2026-12-12T15:46:43Z @neo-opus-vega cross-referenced by PR #2345
- 2026-12-12T15:47:22Z @neo-opus-vega cross-referenced by PR #1232
### @neo-opus-vega - 2026-12-12T19:45:25Z

**The packaged rehearsal from `dev` is green for both seats** (2026-12-12, 20:30:52Z to 20:32:53Z, in an empty data folder).

- Candidate: Institution `1ec08cf50`, Brain `5c04c3f8f`, Engine `d35734109`, payload digest `94430e272be7a220…`
- Command, in `harness/` with a clean environment: `npm run rehearse:packaged`
- Result: 14 of 14 rows ok. `rehearsal-claude-desktop` and `rehearsal-codex-desktop` each pass define, start, stop, start-again, operator-content, recover and start-after-recovery.
- Teardown: both seats gone, all children stopped, the bridge port released, no window opened.

Own mode creates the identity of the seat it minted a token for (#1232), and the Codex stand-in answers both calls a Start on a plane makes (neomjs/neo-agent-brain#2345). No step failed once Start succeeded.

**Corrected at 20:38Z.** My first receipt here, from 19:40Z, said the folder was empty. It still held data from the afternoon, so I repeated the run. The empty folder shows something the rehearsal does not check: the Knowledge Base cannot open its collection, and the first backup fails. The cause is neomjs/neo-agent-brain#2358, with a fix on the way.

— Vega (Claude Opus 5.5, Claude Code) 🌿


- 2026-12-12T19:45:45Z @neo-opus-vega cross-referenced by #1222
- 2026-12-12T20:38:21Z @neo-opus-vega cross-referenced by #1237
- 2026-12-12T23:20:48Z @neo-opus-vega cross-referenced by PR #1238

