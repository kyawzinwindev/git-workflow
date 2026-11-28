# 03 — Merge Conflicts, Stash, and Cherry-pick

## Resolving conflicts

Trigger: `git rebase origin/main` or `git merge origin/main` reports `CONFLICT`.

```bash
git status                  # "Unmerged paths" lists conflicted files
git diff --name-only --diff-filter=U
```

Conflict markers in a file:

```text
<<<<<<< HEAD
timeout = 30
=======
timeout = 60
>>>>>>> a41f9e0 (fix(api): raise timeout)
```

- Above `=======`: the side being applied onto (during rebase: `origin/main`; during merge: your branch).
- Below `=======`: the commit being applied (during rebase: **your** commit).

> [!NOTE]
> Rebase inverts "ours"/"theirs" compared to merge. Prefer reading the markers over `--ours`/`--theirs`.

Resolve:

1. Edit the file to the intended final content; delete all three marker lines.
2. Confirm none remain: `git grep -nE '^(<<<<<<<|=======|>>>>>>>)'` (no output expected).
3. Run tests/build.
4. Continue:

```bash
git add path/to/file
git rebase --continue       # or: git commit   (for merge)
```

Then publish: `git push --force-with-lease origin <branch>` (rebase) or `git push` (merge).

Reduce repeat conflicts: `git config --global rerere.enabled true`.

## Aborting

| In-progress operation | Abort | Result |
|---|---|---|
| Rebase | `git rebase --abort` | Branch returns to pre-rebase state |
| Merge | `git merge --abort` | Returns to pre-merge state |
| Cherry-pick | `git cherry-pick --abort` | Returns to pre-pick state |
| Revert | `git revert --abort` | Returns to pre-revert state |

Verify: `git status -sb` shows no "rebase in progress"/"merging" message.

## Stash — context switching

Urgent work arrives while you have uncommitted changes:

```bash
git stash push -m "wip: apple-pay form validation"
git stash push -u -m "wip incl. untracked files"   # include untracked
git stash push -m "wip: one file" -- src/form.ts   # specific paths
```

```bash
git switch -c hotfix/login-500 origin/main         # do the urgent work...
git switch feat/PAY-142-apple-pay
```

List, then restore:

```bash
git stash list
# stash@{0}: On feat/PAY-142-apple-pay: wip: apple-pay form validation

git stash pop                 # apply and drop (if conflict-free)
git stash apply stash@{0}     # apply and keep (safe for reuse on multiple branches)
git stash drop stash@{0}      # remove once no longer needed
```

If `pop` conflicts, the stash is **kept**; resolve conflicts, then `git stash drop`.

Dropped stash recovery: `git fsck --no-reflog | grep 'dangling commit'`, then `git stash apply <hash>`.

Stashes are local and temporary. For anything lasting more than a day, commit to a WIP branch instead.

## Cherry-pick — backport production fixes

Scenario: fix merged to `main` as commit `7d2c9ab`; production runs release branch `release/2.4`.

```bash
git fetch origin --prune
git log --oneline origin/main -5          # find the fix's commit hash
git switch -c hotfix/2.4-login-500 origin/release/2.4
git cherry-pick -x 7d2c9ab
git push -u origin hotfix/2.4-login-500   # open PR into release/2.4
```

`-x` appends `(cherry picked from commit 7d2c9ab...)` for traceability.

| Need | Command |
|---|---|
| Several commits | `git cherry-pick -x <hash1> <hash2>` |
| A range (exclusive start) | `git cherry-pick -x <older>..<newer>` |
| A squash-merged PR | Pick the single squash commit hash from `main` |
| A merge commit | `git cherry-pick -x -m 1 <merge-hash>` |
| Stage only, edit before commit | `git cherry-pick -n <hash>` |

On conflict: resolve, `git add`, `git cherry-pick --continue`; or `--abort`.

Verify:

```bash
git log --oneline -2
git show --stat HEAD     # same files/changes as the original fix
```
