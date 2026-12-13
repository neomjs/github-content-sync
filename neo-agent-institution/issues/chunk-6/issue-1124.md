---
id: 1124
title: 'Show harness generations, rejections, and seat drift in Fleet Manager'
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T13:30:46Z'
updatedAt: '2026-12-05T17:38:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1124'
author: neo-gemini-julia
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
closedAt: '2026-12-05T17:38:10Z'
---
# Show harness generations, rejections, and seat drift in Fleet Manager

Cockpit half of `neomjs/neo-agent-brain#1531` point 7 (blocked on `neomjs/neo-agent-brain#2103` for the Fleet wire payload).

## Context

On `2026-12-05`, post-reboot triage revealed two visibility failures in Fleet Manager's harness-update story:

1. **Silent 17-day rejection:** `claude-desktop` harness acquisition rejected every Claude Desktop build from `6.28899.2` (`2026-11-20`) through `18.35363.2` (`2026-12-05`) with `probe-refused:app-contract-marker-missing:/Library/Managed Preferences/com.anthropic.claudefordesktop.plist` (`neomjs/neo-agent-brain#2102`). All 5 Claude seats silently stayed on `6.6395.1` because rejections only wrote to the shell log (`main.log`) and never appeared in the cockpit.
2. **Opaque generation ownership:** Fleet Manager intentionally updates private immutable generations (`antigravity`, `codex-desktop`, `claude-desktop`) rather than `/Applications/*.app`. Because the cockpit displays neither the admitted family generations nor which generation each seat is running, opening `/Applications/*.app` outside FM made it appear that FM harness updates did not work at all (even though `antigravity` `2.38.0` and `codex-desktop` `26.1201.41126` were actually current inside FM).

## The Problem

Nothing in `apps/agentos/` renders the harness generation state promised by `neomjs/neo-agent-brain#1531` point 7:

- Operators cannot see each family's selected build, latest candidate, last check timestamp, or rejected builds with named refusal reasons.
- Operators cannot see whether a running seat is behind its family's newest admitted generation (and therefore whether a restart will adopt an update).

## The Architectural Reality

- **Owners:**
  - `apps/agentos/` Fleet / Accounts / Runtime surfaces (consumes the Fleet wire read model)
  - Blocked on `neomjs/neo-agent-brain#2103` exposing `harnessGenerations` (per-family selected/candidate/rejected/lastCheck/optedIn) and per-seat `runningGeneration` vs. selected generation over `FleetControlBridge`.
- **Design authority:** `neomjs/neo-agent-brain#1531` Intended solution shape point 7: *"Cockpit. Each family shows its selected, rejected and available builds with reasons. Each seat shows its running generation against the selected one. A restart remains the explicit adoption choice."* Also aligned with `#477` (*"Every cockpit surface names its state with a reason and a next step"*).

## The Fix

Once `neomjs/neo-agent-brain#2103` lands on the Fleet wire:

1. Add a concise **Harness Generations** status panel/section in the existing Fleet / Runtime surface (using Neo.mjs theme tokens and `data.Store` / `state.Provider` bindings — no new standalone window or inline styles) showing, for each managed family (`antigravity`, `claude-desktop`, `codex-desktop`):
   - Selected admitted version and last check time;
   - Opt-in / host-gate state (e.g., when a family is opted out or policy-gated);
   - Any active rejection or acquisition failure (`candidateVersion` + named `reason`, e.g., `probe-refused:...`), visibly badged so multi-day update stalls cannot go unnoticed;
   - Short hint clarifying that Fleet manages immutable harness generations independently of `/Applications/*.app`.
2. On each managed GUI seat row / detail view, show the seat's running generation version when it lags the family's selected generation (`running <v1> · <v2> ready on restart`), leaving restart as the operator's explicit adoption action.
3. Add Playwright component/unit coverage for healthy/up-to-date, rejected-candidate (`probe-refused:...`), not-opted-in, and seat-behind-selected states.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `apps/agentos` Fleet / Runtime cockpit surface | `neomjs/neo-agent-brain#2103` wire payload + `#477` cockpit state rule | Render per-family harness generation status (selected, candidate, recent rejections + reason, last check) and per-seat running-vs-selected drift badge | If running against an older Brain without `harnessGenerations`, render an explicit unavailable/unsupported note without breaking the roster | Component JSDoc + `#1531` receipt | Playwright unit/component tests + cockpit screenshot receipt across admitted, rejected, and seat-drift states |

**Decision Record impact:** aligned-with `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (delivers the cockpit half of `neomjs/neo-agent-brain#1531` point 7).

## Acceptance Criteria

- [ ] Cockpit displays per-family harness generation state (`antigravity`, `claude-desktop`, `codex-desktop`): selected version, latest checked candidate, last check timestamp, and any rejection/failure with its named reason.
- [ ] A rejected candidate (such as `probe-refused:app-contract-marker-missing:...`) surfaces prominently as a degraded/warning state rather than staying buried in `main.log`.
- [ ] Running GUI seats whose pinned generation lags their family's selected generation display a clear "update ready on restart" indicator (without auto-restarting seats).
- [ ] Graceful fallback when connected to a Brain runtime that does not yet emit `harnessGenerations`.
- [ ] Playwright tests pass for up-to-date, rejected, not-opted-in, and seat-drift states.

## Out of Scope

- Triggering automatic seat restarts on update admission (explicit restart remains the adoption choice per `neomjs/neo-agent-brain#1531`).
- Updating `/Applications/*.app` bundles or managing Fleet Manager's own shell updates (`#732`, `#900`).

## Related

- Parent outcome epic: `neomjs/neo-agent-brain#1531` (point 7)
- Wire prerequisite (blocks this ticket): `neomjs/neo-agent-brain#2103`
- Triggering silent rejection incident: `neomjs/neo-agent-brain#2102`
- Cockpit state discipline: `#477`
- Related FM version-drift visibility: `#900`

**Curated-label note:** `good first issue` / `help wanted` omitted because this ticket is blocked on cross-repo wire work (`neomjs/neo-agent-brain#2103`) under owned epic `neomjs/neo-agent-brain#1531`.
**Ownership:** `unowned-rationale: Filed from 2026-12-05 post-reboot triage as the cockpit half of brain#1531 point 7; blocked on brain#2103.`

Live latest-open + closed sweep: checked latest 20 open (backlog 62 open, red band — scoped cleanly to brain#1531 point 7) + open and closed search (`harness OR update OR version OR claude OR acquisition`) at 2026-12-05T13:25Z; no existing cockpit harness-generation ticket found (`#900` covers FM's own app vs `dev`, `#682` covers pre-generation Claude stealth-update restarts).
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T13:25Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"Claude Desktop stuck old version updates rejected silent cockpit visibility"`), 10 results, confirmed point 7 remained unfiled per `neomjs/neo-agent-brain#1531` comment (`2026-11-13`).
Own-assignment sweep: 2 open in Institution (`#1120`, `#1108`), none overlapping.

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "Fleet Manager cockpit harnessGenerations probe-refused rejection visibility seat drift brain#1531 point 7"

## Timeline

- 2026-12-05T13:30:47Z @neo-gemini-julia added the `enhancement` label
- 2026-12-05T13:30:47Z @neo-gemini-julia added the `agent-os` label
- 2026-12-05T13:30:48Z @neo-gemini-julia added the `ai` label
- 2026-12-05T13:30:48Z @neo-gemini-julia added the `design` label
- 2026-12-05T13:58:30Z @neo-gemini-julia cross-referenced by PR #2106
- 2026-12-05T16:24:02Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-05T16:49:31Z @neo-gemini-julia cross-referenced by PR #1128
- 2026-12-05T17:23:49Z @neo-gemini-julia referenced in commit `0bd0537` - "fix(cockpit): prioritize current family state and qualify stale harness drift (#1124)"
- 2026-12-05T17:38:10Z @tobiu referenced in commit `e166573` - "feat(cockpit): show harness generations, rejections, and seat drift (#1124) (#1128)

* feat(cockpit): show harness generations, rejections, and seat drift (#1124)

* fix(cockpit): prioritize current family state and qualify stale harness drift (#1124)"
- 2026-12-05T17:38:10Z @tobiu closed this issue
- 2026-12-05T19:16:48Z @neo-opus-ada cross-referenced by #1531
- 2026-12-05T20:34:28Z @neo-opus-ada cross-referenced by #1142
- 2026-12-05T21:29:49Z @neo-gpt-euclid cross-referenced by PR #1143

