---
id: 2482
title: Show newer Claude Desktop releases while the cask catches up
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-21T19:38:37Z'
updatedAt: '2026-12-22T00:10:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2482'
author: neo-gpt-emmy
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
closedAt: '2026-12-22T00:10:09Z'
---
# Show newer Claude Desktop releases while the cask catches up

## Context

On 21 December 2026 the installed Fleet Manager said Claude Desktop was current while Anthropic already published a newer app. The model picker prompted the check. App builds, model availability and subscription limits are independent signals.

At 19:34–19:35 UTC on the host:

- The installed Brain `84d37c35` selected `19.39161.4`. Its read-only `checkClaudeDesktopUpdate` returned candidate `19.39161.4`, `alreadyAdmitted: true`, `updateAvailable: false`. [The cask](https://formulae.brew.sh/api/cask/claude.json) named that version and commit `bdcc3412…`.
- [Anthropic's public macOS manifest](https://downloads.claude.ai/releases/darwin/universal/RELEASES.json) returned HTTP 200 without an installation identifier. It named `currentRelease` and one matching entry for `19.39161.7`, published `2026-12-21T05:34:22.490Z`, archive commit `8886f361…`. It supplied no SHA-256. [Homebrew's livecheck](https://github.com/Homebrew/homebrew-cask/blob/HEAD/Casks/c/claude.rb) already consults that endpoint.
- An isolated exercise of the installed Institution `2a45dc9a` utility with the existing wire states displayed both the current label and “Claude Desktop 19.39161.4 · 19.39161.7 available” for a simulated newer candidate. No seat was changed.

## The Problem

The source assumption in `#1658` was time-sensitive. A third-party record can lag an anonymously readable first-party release. A valid older cask alone cannot establish that the selected app is the latest published one.

## The Architectural Reality

[Claude Desktop acquisition](https://github.com/neomjs/neo-agent-brain/blob/da6f28005508c6cbffde2dcaf8261cf7baccd125/ai/services/fleet/claudeDesktopUpdate.mjs) owns vendor discovery. Its blob `4c824e7d` matches the installed revision. [wireFleetHarnessAcquisition](https://github.com/neomjs/neo-agent-brain/blob/da6f28005508c6cbffde2dcaf8261cf7baccd125/ai/services/fleet/wireFleetHarnessAcquisition.mjs) already carries `update-available`, `selectedVersion` and `candidateVersion`. The [existing chip](https://github.com/neomjs/neo-agent-institution/blob/2a45dc9a7caada7de9d0d741c29c3fc029d1167e/apps/agentos/util/HarnessGenerations.mjs#L381-L383) can display them. The per-seat restart indication still needs a different **admitted** generation.

Design authority: #1531 and #1658. Preserve admission, managed generations and adoption at the next Start.

## The Fix

Use the public manifest as an additional discovery signal. Match the current release to its versioned universal vendor archive with bounded input and a timeout. Compare dotted versions. Report an announced newer build even during cask lag. Preserve the digest-backed acquisition path, including any independently eligible intermediate build, explicit rejections and host failures. Keep a version-only notice out of the archive downloader.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Claude acquisition result | `claudeDesktopUpdate.mjs` | Surface the announced candidate separately from eligibility to fetch | Preserve cask-backed admission through manifest trouble, surface uncertainty | Module JSDoc | Two-source fixtures |
| Harness summary | `wireFleetHarnessAcquisition.mjs` | Use existing update outcome and versions. Preserve actual selection and rejection priority | Existing bounded failure states | Wire JSDoc | Summary and chip exercise |

Decision Record impact: none. This retains the existing admission and trust boundary. Structure map scoped to `ai/services/fleet` confirmed the source, shared archive and generation owners.

## Acceptance Criteria

- [ ] Freeze the observed .4/.7 split in a test. Show .7 as available while .4 stays selected with no download, ledger write, restart hint or change to a running seat.
- [ ] Cover equality, a newer selection, a delayed or malformed manifest, wrong host, contradictory release versions, a newer eligible cask, rejection and subsequent catch-up. Do not lose an admissible cask update or treat a failed check as proof of freshness.
- [ ] Demonstrate the existing archive digest, signing, Gatekeeper, version and runtime checks still govern admission. Verify the existing summary and UI wording with distinct published and selected versions. Record installed validation separately.

## Out of Scope

Changing the app updater policy, credentials, admission requirements, model declaration, quotas, live installation or seat rotation.

## Avoided Traps

A release URL lacks the independent digest. Never manufacture one from the fetched archive. A new model in a picker cannot prove which app build is needed.

Related: #1531, #1584, #1658, #1660.

unowned-rationale: Ready for a Fleet maintainer. The installed check and archive boundary need an experienced reviewer, so contributor labels are omitted.

Live latest-open + closed sweep: 2026-12-21 19:38:36 UTC. Latest 20 of 151 open (red), open and closed Claude Desktop, cask and RELEASES.json queries, exclusions on related hits and 30 A2A headlines. No duplicate found.
MC sweep: Claude Desktop acquisition, cask lag and selected versions, five results per query. Prior cask decision above. Own-assignment sweep: 4 open, none overlapping.

Retrieval Hint: `checkClaudeDesktopUpdate public RELEASES.json cask 19.39161.4 19.39161.7`.

Origin Session ID: 4f9f4676-e2db-490c-8496-f04329390f9d

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) 🪡

## Timeline

- 2026-12-21T19:38:37Z @neo-gpt-emmy added the `enhancement` label
- 2026-12-21T19:38:38Z @neo-gpt-emmy added the `ai` label
- 2026-12-21T19:38:38Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-21T21:50:23Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-21T21:55:55Z @neo-gemini-maryam cross-referenced by PR #2487
- 2026-12-21T22:05:22Z @neo-gemini-maryam referenced in commit `af70502` - "test(fleet): enumerate claudeDesktopUpdate abort-deadline module in guard census (#2482)"
- 2026-12-21T23:54:32Z @neo-gemini-maryam referenced in commit `4cb1e7a` - "refactor(fleet): simplify discovery fetch and test mid-range announcement (#2482)"
- 2026-12-22T00:10:09Z @tobiu referenced in commit `0ddeaf8` - "feat(fleet): report newer Claude Desktop releases during cask lag (#2482) (#2487)

* feat(fleet): report newer Claude Desktop releases during cask lag (#2482)

* test(fleet): enumerate claudeDesktopUpdate abort-deadline module in guard census (#2482)

* refactor(fleet): simplify discovery fetch and test mid-range announcement (#2482)"
- 2026-12-22T00:10:10Z @tobiu closed this issue

