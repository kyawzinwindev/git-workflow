# 02 — Undo and Recovery Playbook

First question: **has the commit been pushed to a shared branch?**

| Situation | Command | Rewrites history? |
|---|---|---|
| Discard unstaged edits to a file | `git restore <file>` | No |
| Unstage a file, keep edits | `git restore --staged <file>` | No |
| Undo last local commit, keep changes staged | `git reset --soft HEAD~1` | Yes (local) |
| Undo last local commit, keep changes unstaged | `git reset --mixed HEAD~1` | Yes (local) |
| Undo last local commit, discard changes | `git reset --hard HEAD~1` | Yes (local) |
| Undo commit already on `main` | `git revert <commit-hash>` | No |
| Recover lost commits/branches | `git reflog` + `git reset`/`git switch -c` | — |

## Working tree and index

```bash
git restore src/app.ts               # discard unstaged changes (irreversible)
git restore --staged src/app.ts      # unstage, keep edits
git restore --source=origin/main -- src/app.ts   # replace file with main's version
```

Verify: `git status --short` no longer lists the file as expected.

## Reset — unpushed local commits only

```bash
git log --oneline -3
# 9c1e4f2 feat(api): add retry
# 3b7a0d8 fix(api): handle timeout
# a41f9e0 chore: bump deps
```

| Mode | Moves HEAD | Index | Working tree |
|---|---|---|---|
| `--soft` | yes | kept | kept |
| `--mixed` (default) | yes | reset | kept |
| `--hard` | yes | reset | **discarded** |

```bash
git reset --soft HEAD~1      # re-commit with a better message/grouping
git reset --mixed HEAD~2     # re-stage selectively
git reset --hard a41f9e0     # drop everything after a41f9e0
```

Verify: `git log --oneline -3 && git status -sb`.

> [!WARNING]
> Never reset commits that exist on `origin`. If you already pushed to your own feature branch, follow with `git push --force-with-lease origin <branch>`. For `main`, use `git revert`.

## Reflog — disaster recovery

The reflog records every position of `HEAD` locally (default retention ~90 days for reachable, ~30 for unreachable entries). Use it after a bad `reset --hard`, botched rebase, or deleted branch.

```bash
git reflog
# a41f9e0 HEAD@{0}: reset: moving to a41f9e0
# 9c1e4f2 HEAD@{1}: commit: feat(api): add retry
# 3b7a0d8 HEAD@{2}: commit: fix(api): handle timeout
```

Restore by commit hash:

```bash
git show --stat 9c1e4f2                  # confirm it's the right commit
git reset --hard 9c1e4f2                 # move current branch back
# or, non-destructively, keep current state and rescue to a branch:
git switch -c rescue/api-retry 9c1e4f2
```

Recover a deleted branch:

```bash
git reflog | grep 'feat/PAY-142'         # find last commit hash
git switch -c feat/PAY-142-apple-pay <commit-hash>
```

Undo a bad rebase: find the entry just before `rebase (start)` and `git reset --hard <that-hash>`.

Verify: `git log --oneline -5` shows the recovered commits.

The reflog is local only; a fresh clone has none.

## Revert — undo pushed commits on `main`

Revert creates a new commit that inverts a previous one. History stays intact for everyone.

```bash
git fetch origin --prune
git switch -c fix/revert-9c1e4f2 origin/main
git revert 9c1e4f2                       # opens editor; keep "Revert ..." message
git push -u origin fix/revert-9c1e4f2    # open PR into main
```

Revert a range (oldest..newest, applied newest first):

```bash
git revert --no-commit a41f9e0..9c1e4f2
git commit -m "revert: roll back retry feature (INC-2041)"
```

Revert a merge commit (select mainline parent; `-m 1` = `main` side):

```bash
git revert -m 1 <merge-commit-hash>
```

> [!NOTE]
> After reverting a merge, re-merging the same branch later brings nothing in. Revert the revert first, or create a new branch with the fixed changes.

Verify:

```bash
git log --oneline -3
git diff origin/main --stat      # shows only the inverse of the bad commit
```

## Incident checklist

1. Stop: do not run further destructive commands. `git reflog` first.
2. Pushed to `main`? → `git revert` via PR (or fast-track hotfix PR).
3. Local only? → `reset` or reflog-restore.
4. Record the commit hashes involved in the incident ticket.
