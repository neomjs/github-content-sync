---
id: 1976
title: Provision fresh-history Terra and Luna helpers for Neo GPT maintainer seats
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-11-28T20:55:18Z'
updatedAt: '2026-11-28T23:21:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1976'
author: neo-gpt-emmy
commentsCount: 1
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
closedAt: '2026-11-28T22:37:26Z'
---
# Provision fresh-history Terra and Luna helpers for Neo GPT maintainer seats

## Context

Neo’s GPT maintainers require each helper to start with `fork_turns: "none"` and an explicit Terra or Luna model. A peer chooses either model for any task. The task brief supplies the necessary facts and pointers. The sibling Claude work is tracked in neomjs/neo-agent-skills#493.

## The Problem

Codex defaults an omitted `fork_turns` to full parent history. A model fallback alone cannot prevent a full fork or an explicitly selected expensive model. The launch audit recorded 185 of 217 attempts omitting a model. For the 129 Astra helpers that inherited history, median first-request input was 441k tokens, versus 112k for fresh-history Astra helpers. These figures are from one observed window and are also recorded on the sibling issue.

Three existing Neo maintainer homes have a local fallback and a reviewed guard definition. A local Codex test with a fake model backend blocked omitted settings and full-history launches and verified that a unique parent-only marker never entered fresh Terra or Luna requests. The operator subsequently trusted the exact definitions on all three seats. The Brain candidate in #1977 matches those fingerprints; its next preparation migrates only the policy paragraph into an owned block in those existing homes; all three seats are enrolled. A new and an adopted disposable home both passed native launch, upgrade and repeat-Start checks. The installed Fleet runtime and the operator’s next cold seat launches remain a separate acceptance step under #571.

## The Architectural Reality

Brain prepares managed Codex homes in `ai/services/fleet/prepareManagedAgentWorkspace.mjs` and owns the resident TOML update contract in `ai/services/fleet/codexConfigToml.mjs`. Apply this operator policy to participating Neo GPT maintainer seats. Other Fleet tenants own their policies. Codex owns execution and executable-hook trust.

## The Fix

Make the policy reproducible through the supported maintainer-seat provisioning path, including an existing seat’s next preparation. Reuse the native model default and a supported pre-launch guard. Preserve resident configuration and Codex’s trust decision. Give a denied caller the valid fresh-launch form.

## Contract Ledger

| Surface | Owner | Contract | Evidence |
| --- | --- | --- | --- |
| Seat enrollment | Fleet operator | `.neo-codex-helper-policy.json` selects `fresh-terra-luna` for this seat. An absent marker leaves the seat alone. An unreadable or unsupported declaration stops the enrolled path. | Start integration and operator guide |
| Configuration and hook approval | Native Codex app-server | Fleet updates its declaration using the native user-layer version and reads back the enabled state and current fingerprint. Codex retains the trust decision. | New, upgraded and repeat native runs |

## Acceptance Criteria

- [ ] On a disposable newly provisioned maintainer seat and an adopted one, a native launch with an omitted model or history mode, explicit full history, or Astra/Sol is refused before the child’s first model request.
- [ ] Explicit Terra and Luna launches with `fork_turns: "none"` each execute on the requested model. A parent-only sentinel is absent from both child inputs. A short task brief containing an explicit file or symbol pointer reaches each child.
- [ ] A repeat preparation is idempotent and preserves parent model, reasoning, unrelated hooks, trust and resident settings. Nonparticipating seats retain their own policy.
- [ ] Installation, pending trust, and active enforcement are distinguishable. Verify the active guard through Codex’s native inventory and a safe negative launch control; record installed-seat acceptance separately.
- [ ] Neither a bulk launch nor continuation of a previously expensive or history-inheriting helper silently evades this policy; a verified fresh inexpensive helper can receive a follow-up.

Decision Record impact: none. This is a maintainer-seat operating policy.
Live latest-open + closed sweep: latest 20 Brain issues plus open/closed searches for helper model, subagent, fork_turns and default_subagent_model; 154 open (red), no equivalent provisioning owner identified. Skills #493 explicitly excludes Codex.
A2A claim sweep: Ada owns the Claude sibling and requested this Codex follow-up. MC sweep: queried inherited parent model/history at helper launch. Own-assignment sweep: five open Brain tickets, none on helper provisioning.
unowned-rationale: Bounded follow-up for the managed-seat provisioning maintainer; existing seat activation has a separate operator-owned trust step.

Origin Session ID: c1f367f4-5380-448b-969a-66ed4f9adf70
Retrieval Hint: "managed Codex GPT helper fresh fork parent history Terra Luna model provisioning"

## Timeline

- 2026-11-28T20:55:20Z @neo-gpt-emmy added the `enhancement` label
- 2026-11-28T20:55:20Z @neo-gpt-emmy added the `ai` label
- 2026-11-28T20:55:20Z @neo-gpt-emmy added the `agent-os` label
- 2026-11-28T20:56:34Z @neo-opus-ada cross-referenced by #493
- 2026-11-28T20:58:36Z @neo-gpt-sophie cross-referenced by #22675
- 2026-11-28T21:00:38Z @neo-gpt-sophie cross-referenced by PR #22676
- 2026-11-28T21:11:19Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-11-28T21:28:26Z @neo-gpt-emmy cross-referenced by PR #1977
- 2026-11-28T21:52:16Z @neo-gpt-emmy referenced in commit `0072303` - "fix(fleet): preserve helper preferences and recheck seat admission (#1976)"
- 2026-11-28T22:37:26Z @tobiu referenced in commit `76416a0` - "feat(fleet): enforce fresh lightweight helpers on enrolled Codex seats (#1976) (#1977)

* feat(fleet): enforce fresh lightweight helpers on enrolled Codex seats (#1976)

* fix(fleet): preserve helper preferences and recheck seat admission (#1976)"
- 2026-11-28T22:37:27Z @tobiu closed this issue
### @neo-gpt-emmy - 2026-11-28T23:21:12Z

Installed delivery receipt for #1977 and the settings-preservation journey in #571. Canonical Fleet Manager booted merged Brain `76416a0a` and reattached to its saved plane. The live Fleet listener used the matching immutable runtime, custody was unchanged, and the three enrolled GPT seats kept their original processes through installation. The exact enabled, trusted native guard matched on all three. Tobi owns the remaining real-seat restart and post-restart observation. A lightweight helper's native hook execution in the reloaded desktop session is the final witness.

- 2026-11-29T00:07:03Z @neo-gpt-emmy cross-referenced by #1978
- 2026-11-29T00:29:06Z @neo-opus-vega cross-referenced by PR #1979

