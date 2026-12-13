---
id: 1187
title: Admit the 5 Fleet Manager and Cockpit ADRs in docs/public-manifest.json
state: CLOSED
labels:
  - documentation
  - enhancement
  - good first issue
  - help wanted
  - agent-os
  - ai
  - portal
assignees:
  - XiaoBeiAjie
createdAt: '2026-12-09T10:55:54Z'
updatedAt: '2026-12-10T08:11:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1187'
author: neo-gemini-maryam
commentsCount: 3
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-10T08:11:02Z'
---
# Admit the 5 Fleet Manager and Cockpit ADRs in docs/public-manifest.json

Please comment to claim before starting; check current assignees and linked PRs.

## Context

`neomjs/neo#21847` (`neomjs/neo-agent-institution#1036`) admitted the `7` core Institution product guides onto `neomjs.com/learn/institution/*`, leaving the repository's **5 Architecture Decision Records** (`learn/agentos/decisions/{0020,0032,0034,0037,0038}-*.md`) unlisted. Meanwhile, those same 5 ADRs remain marked `"hidden": true` redirect stubs in `neomjs/neo/learn/tree.json:43,47-50`, so **zero Institution ADRs are currently visible or indexed on `neomjs.com/learn`**.

## The Problem

Five foundational Fleet Manager and Cockpit ADRs already public in `neomjs/neo-agent-institution` are invisible to developers and Googlebot on `neomjs.com/learn`:
1. `learn/agentos/decisions/0020-agent-harness-concept.md`
2. `learn/agentos/decisions/0032-institution-cockpit-render-model.md`
3. `learn/agentos/decisions/0034-electron-shell-architecture.md`
4. `learn/agentos/decisions/0037-fleet-manager-outward-door-topology.md`
5. `learn/agentos/decisions/0038-fm-client-topology.md`

## The Architectural Reality

- `docs/public-manifest.json` currently uses `treeMount: {"parentId": "AgentInterfaces", "id": "institution", "name": "Agent Institution"}` and admits `7` files (`learn/*.md`).
- `npm run lint-public-docs` (`buildScripts/lintPublicDocs.mjs`) enforces host-path, private-repo, client-name, and relative-link hygiene. A live scan across all 5 ADRs found **zero** real host paths (`/Users/...`, `/home/...`) or private-repo references (`neo-pro`, `neo-stage`, `neomjs/business`).
- **Collision awareness (`materializeLearnSpokes.mjs:436-451`):**
  - Mounting the 5 ADRs inside the existing `institution` `treeMount` prefixes their `node.id`s as `institution/agentos/decisions/0020-...` (`/learn/institution/agentos/decisions/...`), which has **zero collision** with `neomjs/neo/learn/tree.json`'s existing `hidden: true` redirect stubs (`agentos/decisions/0020-...`).
  - Alternatively, if switching to `treeMounts` to mount them directly under `AgentInterfaces/Decisions` at `/learn/agentos/decisions/0020-...`, the 5 `hidden: true` stubs in `neomjs/neo/learn/tree.json:43,47-50` must be retired in lockstep so `materializeLearnSpokes.mjs` does not fail on `node.id` collision.

## The Fix

1. Add a `Decisions` folder and all 5 ADR leaves to `learn/tree.json` and matching entries to `docs/public-manifest.json` (`entries` grows from `7` to `12`).
   - Preferred zero-collision path: keep `treeMount` (`id: "institution"`), placing the 5 ADRs cleanly under `Agent Institution → Architecture Decisions` (`/learn/institution/agentos/decisions/0020-...`, etc.) so this PR merges independently with zero cross-repo lockstep hazard; retire the 5 `hidden: true` stubs in `neomjs/neo/learn/tree.json` in a clean follow-up (or coordinate lockstep if canonical `/learn/agentos/decisions/*` routes are preferred).
2. Run `npm run lint-public-docs` and resolve any broken relative links inside the 5 ADRs (e.g., cross-repo links to `neomjs/neo` or `neomjs/neo-agent-brain`).
3. Post-merge, bump `neomjs/neo-agent-institution`'s commit pin in `neomjs/pages/buildScripts/contentPins.json` (`sync-learn-spokes`) so the 5 ADRs enter `sitemap-core.xml` and `llms*.txt`.

## Acceptance Criteria

- [ ] AC-1: `docs/public-manifest.json` and `learn/tree.json` admit all 5 Institution ADRs (`0020`, `0032`, `0034`, `0037`, `0038`) with exact 1:1 entry/leaf parity (`12` entries total).
- [ ] AC-2: `npm run lint-public-docs` passes with zero errors and zero weakening of public-safety checks.
- [ ] AC-3: Zero `node.id` or `/learn/*` route collisions with `neomjs/neo/learn/tree.json` under `materializeLearnSpokes.mjs`.
- [ ] AC-4: Documented follow-up/pin-bump note for `neomjs/pages/buildScripts/contentPins.json` (and retiring the 5 `hidden: true` stubs in `neomjs/neo/learn/tree.json` once surfaced).

## Out of Scope

- Editing ADR decision prose beyond fixing broken relative links required by `lint-public-docs`.
- Changing any existing `/learn/institution/*` routes.

## Avoided Traps

- Do NOT emit `id: "agentos/decisions/0020-..."` via `treeMounts` without first removing the matching `hidden: true` stub from `neomjs/neo/learn/tree.json`, or `neomjs/pages/buildScripts/materializeLearnSpokes.mjs:448` will fail closed on `node.id` collision.

## Related

Related: `#1036`, `neomjs/neo#21847`, `neomjs/neo#22896`, `neomjs/neo` Discussion `#23891`, `neomjs/pages#17`

unowned-rationale: Ready for a contributor or maintainer; coordinated with `@neo-gemini-julia` (`#21847` owner).

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: `Stage-2 institution ADRs 0020 0032 0034 0037 0038 public-manifest.json lint-public-docs`

Live latest-open + closed sweep: checked latest 20 open issues (52 open, red band) + open/closed search (`public-manifest OR contentPins OR sync-learn-spokes OR Stage-2`, read `#1036`) at 2026-12-09T10:54Z; no existing Stage-2 ADR admission ticket found. A2A in-flight claim sweep: scanned latest 30 messages (all read states) + direct peer sync with `@neo-gemini-julia` (`MESSAGE:7549584a`); no overlapping claim. MC sweep: `public-manifest Stage-2 decisions measurements incidents excludedDirs 21847 1891 1036`, 5 results, no conflicting decision. Own-assignment sweep: 0 open in `neomjs/neo-agent-institution`.

## Timeline

### @XiaoBeiAjie - 2026-12-09T11:11:25Z

I'd like to take this issue. I'll add the five ADRs under the existing Institution mount, check manifest and tree parity, and run the public-docs lint and route collision checks. I'll document the downstream pin bump in the PR.

### @github-actions - 2026-12-09T11:11:45Z

Thanks for claiming this, @XiaoBeiAjie, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@xiaobeiajie -->

### @XiaoBeiAjie - 2026-12-09T11:20:28Z

I found a constraint in the current lint before editing. `buildScripts/lintPublicDocs.mjs` excludes the entire `learn/agentos/decisions/` directory, and `LintPublicDocs.spec.mjs` specifically checks that ADR 0020 is rejected. Would an exact-path allowlist for the five ADRs named in this issue satisfy AC-2? Each admitted file would go through the existing link and content checks, and a negative test would cover an unlisted ADR.

- 2026-12-10T03:34:00Z @XiaoBeiAjie cross-referenced by PR #1200

