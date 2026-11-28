# git-workflows-and-recovery

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?style=flat-square&logo=conventionalcommits&logoColor=white)
![Runbook](https://img.shields.io/badge/Runbook-production--ready-2ea44f?style=flat-square)

Production-oriented Git handbook: team workflows on GitHub PRs, and incident-response recovery procedures. Every guide uses copy-pasteable commands with verification steps.

## Quick reference

| I want to… | Command |
|---|---|
| Start a feature | `git fetch origin --prune && git switch -c feat/<name> origin/main` |
| Sync branch with main | `git fetch origin && git rebase origin/main` |
| Push after rebase | `git push --force-with-lease origin <branch>` |
| Unstage a file | `git restore --staged <file>` |
| Discard local edits | `git restore <file>` |
| Undo last unpushed commit (keep work) | `git reset --soft HEAD~1` |
| Undo a pushed commit on `main` | `git revert <commit-hash>` |
| Recover lost commits | `git reflog` → `git reset --hard <commit-hash>` |
| Abort a failed rebase/merge | `git rebase --abort` / `git merge --abort` |
| Park uncommitted work | `git stash push -m "<msg>"` → `git stash pop` |
| Backport a fix | `git cherry-pick -x <commit-hash>` |
| Clean stale remote refs | `git fetch --prune` |

## Contents

1. [Branching and Rebase](01-branching-and-rebase.md) — naming, syncing, safe force-push, merge strategies
2. [Undo and Recovery Playbook](02-undo-and-recovery-playbook.md) — restore, reset, reflog, revert
3. [Merge Conflicts and Stash](03-merge-conflicts-and-stash.md) — conflict resolution, abort, stash, cherry-pick
4. [Conventional Commits](04-conventional-commits.md) — commit format, types, PR checklist

## Golden rules

- Never rewrite history on `main`; use `git revert`.
- Never use bare `--force`; use `--force-with-lease`.
- When something goes wrong, run `git reflog` before anything else.
