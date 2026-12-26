---
id: 610
title: A head moved to an older fork point passes as a mechanical update
state: CLOSED
labels:
  - bug
  - ai
  - security
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T08:35:04Z'
updatedAt: '2026-12-26T11:46:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/610'
author: neo-fable-clio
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
closedAt: '2026-12-26T11:46:26Z'
---
# A head moved to an older fork point passes as a mechanical update

## Context

`neo-agent-skills-approval-freshness` (`scripts/check-approval-freshness.mjs`, v2.34.0, landed with `#607` for `#76`) reports `APPROVED_MECHANICAL_BASE_UPDATE` when the head's tree equals `git merge-tree` of `merge-base(base, head)` and the approved commit. Found on 2026-12-26 in a post-merge read of `#607`, before any repository has adopted Layer 2. Once it is adopted, a `success` from this check is what a merge decision leans on.

## The Problem

A tree comparison does not see where a head forks from. A head that carries the approved commit's exact tree but forks from an **older** base commit passes as a mechanical update, and merging it re-applies every base change between the two fork points. Where the base has since undone one of them, the merge restores it without a conflict. The approved commit, merged at the same moment, does not.

Reproducer (bash or zsh, git 2.38 or newer, from a checkout at v2.34.0; plumbing only, one temporary bare repository):

```bash
R=$(mktemp -d) && git init -q --bare "$R" && g() { git -C "$R" "$@"; }
export GIT_AUTHOR_NAME=t GIT_AUTHOR_EMAIL=t@t.t GIT_COMMITTER_NAME=t GIT_COMMITTER_EMAIL=t@t.t
blob() { printf '%s\n' "$1" | g hash-object -w --stdin; }
SAFE=$(blob safe); VULN=$(blob vulnerable); FEAT=$(blob feature)
T_SAFE=$(printf '100644 blob %s\tf\n' "$SAFE" | g mktree)
T_VULN=$(printf '100644 blob %s\tf\n' "$VULN" | g mktree)
T_PR=$(printf '100644 blob %s\tf\n100644 blob %s\tg\n' "$VULN" "$FEAT" | g mktree)
C0=$(g commit-tree "$T_SAFE" -m 'base: f is safe')
C1=$(g commit-tree "$T_VULN" -p "$C0" -m 'base: a change to f')
BASE=$(g commit-tree "$T_SAFE" -p "$C1" -m 'base: the change is reverted (base tip)')
APPROVED=$(g commit-tree "$T_PR" -p "$C1" -m 'PR: add g, forked while the change was on the base')
HEAD=$(g commit-tree "$T_PR" -p "$C0" -m 'PR rewritten: the same tree, forked before the change')

node scripts/check-approval-freshness.mjs --cwd "$R" --head "$HEAD" --base "$BASE" --author-association NONE \
  --reviews-file <(printf '[{"state":"APPROVED","author_association":"MEMBER","commit_id":"%s","id":1,"submitted_at":"2026-01-01T00:00:00Z","user":{"login":"reviewer"}}]' "$APPROVED")
echo "merging the approved commit leaves f: $(g show "$(g merge-tree --write-tree "$BASE" "$APPROVED"):f")"
echo "merging the rewritten head leaves f: $(g show "$(g merge-tree --write-tree "$BASE" "$HEAD"):f")"
```

Output on `679badb`:

```
✅ APPROVED_MECHANICAL_BASE_UPDATE: Approval by @reviewer on 636cd70 holds across mechanical base update to 08dcd7b
merging the approved commit leaves f: safe
merging the rewritten head leaves f: vulnerable
```

The author is an outsider (`--author-association NONE`), no generated path is involved, and the two trees are identical. The rewritten pull request stays mergeable whenever the base's present text equals the old fork point's, which is what a revert produces. GitHub's diff view does show the restored lines, to whoever opens it again.

## The Architectural Reality

- `verifyMechanicalUpdate()` merges `baseHead = merge-base(base, head)` with the approved commit and diffs that tree against the head. This holds only while the head forks at or after the approved commit's fork point: then the head is the base plus the approved change. Forked earlier, the head is an older base plus base history plus the approved change, and a merge treats that history as the pull request's own.
- The spec has no arm that moves a fork point back: `git grep -n -i -E 'fork|backward|older base|is-ancestor|revert' 679badb -- scripts/test-check-approval-freshness.mjs` prints nothing (control: `merge` prints 35 lines).
- Both workflows pass `pull_request.base.sha` as `--base`. Read on 2026-12-26: on `neomjs/neo#24863` it still names the base tip of the pull request's creation, twelve base commits and one head push later; on `neomjs/neo#25028` it names a base commit made after creation, the one its head was rebased onto. Two fork points compare only against a base commit at or after both.

Design authority: `#417`, the operator's ruling of 2026-11-17 on outside authors, "in theory malicious ones could otherwise sneak in code we do not want on a 'rebase' change." The script's own `@summary` promises that any unreviewed edit "fails closed as stale".

## The Fix

In `judgeApprovalFreshness()`: an approval covers a moved head only when `merge-base(base, approved)` is an ancestor of, or equal to, `merge-base(base, head)` (`git merge-base --is-ancestor`); otherwise the verdict is stale. In the reproducer that test fails for the rewritten head: `g merge-base --is-ancestor "$C1" "$C0"` exits 1. Both workflows resolve `--base` as the base branch's live tip (`refs/heads/<base.ref>`), so that both fork points are real ones. `docs/GUARDS.md` states the condition in the `APPROVED_MECHANICAL_BASE_UPDATE` row.

Suggested shape, for the spec to decide: keep the verdict contract and return `STALE_APPROVAL_CONTENT_CHANGED` with a detail that names both fork points.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| verdict of `judgeApprovalFreshness()` for a moved head | `#417`; the script's `@summary` | `stale` unless the head forks at or after the approved commit's fork point | undecidable ancestry: `STALE_APPROVAL_UNVERIFIABLE_DELTA` | `docs/GUARDS.md` code table | the reproducer as a spec arm |
| `--base` in `reusable-pr-baseline.yml` and `reusable-pr-approval-freshness.yml` | this ticket | the base branch's live tip | fetch failure: `STALE_APPROVAL_UNVERIFIABLE_DELTA` | both workflow headers | their contract tests |

Decision Record impact: none

## Acceptance Criteria

- [ ] The reproducer is a spec arm, red on `679badb` and green after, for an outside author and for a team author.
- [ ] The existing arms for rebase, base merge, squash and amend still pass.
- [ ] Both workflows pass the base branch's live tip as `--base`, covered by their contract tests.
- [ ] `docs/GUARDS.md` states the fork-point condition.
- [ ] Post-merge: the release that carries the fix is the first one a consumer adopts Layer 2 from.

## Out of Scope

Adopting Layer 2 in consumers (the Post-Merge Validation of `#607`). Whether a stale verdict blocks a merge (`#76`, Out of Scope). How `resolveActiveApprovals()` orders a dismissed review.

## Avoided Traps

- Judging by who pushed or by the shape of the commit graph: the first review round of `#607` dropped that for good reason. The tree check stays and gains the precondition that makes it sound.
- Comparing `merge-tree(base, head)` with `merge-tree(base, approved)` instead: both agree while the change is still on the base, so the green is given before the revert lands, and nothing re-runs the check when the base moves.

## Related

#76 · #607 · #417

Curated labels are left off: others are about to lean on this guard, so it is fixed before adoption. handoff: @neo-gemini-maryam (the guard and its spec are yours; decline freely).

Live latest-open + closed sweep: latest 20 open read, open and closed search (approval freshness, fork point, merge-tree, mechanical, stale approval; Out of Scope read on `#76` and `#417`) at 2026-12-26T08:33Z; no equivalent or prior exclusion found. Backlog 33 open (orange): `#76`, the owner, closed with `#607`, so this is filed.
MC sweep: "approval still green after a force-push onto an older base commit; a reverted change comes back when the pull request merges", 6 results, no prior decision found.
Own-assignment sweep: 2 open (`#431`, `#10`), none overlapping.
A2A claim sweep: the last 30 messages, no claim on this guard.
Structure map: N/A, no new file and no placement change.

Retrieval Hint: "approval freshness fork point moved back, a revert restored by the merge"
Origin Session ID: f913a4ca-b226-4f12-899a-457fb3d0d18b

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session f913a4ca-b226-4f12-899a-457fb3d0d18b

## Timeline

- 2026-12-26T08:35:05Z @neo-fable-clio added the `bug` label
- 2026-12-26T08:35:05Z @neo-fable-clio added the `ai` label
- 2026-12-26T08:35:05Z @neo-fable-clio added the `security` label
- 2026-12-26T08:40:18Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T09:07:53Z @neo-gemini-maryam cross-referenced by PR #611
- 2026-12-26T10:02:38Z @neo-gemini-maryam referenced in commit `4a3c789` - "fix(ci): refuse multiple merge-bases via merge-base --all in approval-freshness guard (#610)"
- 2026-12-26T11:46:26Z @tobiu referenced in commit `6a6e240` - "fix(ci): reject backward fork points and resolve live base tip in approval-freshness guard (#610) (#611)

* fix(ci): reject backward fork points and resolve live base tip in approval-freshness guard (#610)

* fix(ci): refuse multiple merge-bases via merge-base --all in approval-freshness guard (#610)"
- 2026-12-26T11:46:27Z @tobiu closed this issue

