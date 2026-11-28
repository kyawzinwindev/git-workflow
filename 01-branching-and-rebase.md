# 01 — Branching and Rebase

Trunk-based workflow: `main` is always deployable. All changes land via GitHub Pull Requests.

## Branch naming

Format: `<type>/<short-kebab-description>` (optionally with a ticket: `feat/PAY-142-apple-pay`).

| Prefix | Use for | Branches from | Merges into |
|---|---|---|---|
| `feat/` | New functionality | `main` | `main` |
| `fix/` | Non-urgent bug fix | `main` | `main` |
| `hotfix/` | Urgent production fix | `main` (or release tag) | `main`, then backport |
| `chore/` | Tooling, deps, config, cleanup | `main` | `main` |

```bash
git fetch origin --prune
git switch -c feat/PAY-142-apple-pay origin/main
```

Verify:

```bash
git status -sb
# ## feat/PAY-142-apple-pay...origin/main
```

## Sync a feature branch with main

Run before opening a PR and whenever `main` moves:

```bash
git fetch origin --prune
git rebase origin/main
```

Verify:

```bash
git log --oneline origin/main..HEAD   # only your commits
git status -sb                        # ahead N, behind 0 relative to origin/main
```

If conflicts occur, see [03-merge-conflicts-and-stash.md](03-merge-conflicts-and-stash.md). To bail out: `git rebase --abort`.

## Safe force-push

Rebasing rewrites history, so the next push to your own feature branch must be forced. Never use bare `--force`.

```bash
git push --force-with-lease origin feat/PAY-142-apple-pay
```

`--force-with-lease` refuses to push if the remote branch has commits you have not fetched (e.g. a teammate or a GitHub suggestion commit). If rejected:

```bash
git fetch origin
git log --oneline HEAD..origin/feat/PAY-142-apple-pay   # inspect what you'd overwrite
git rebase origin/feat/PAY-142-apple-pay                # integrate, then retry the push
```

Rules:
- Force-push only branches you own. Never force-push `main` or shared release branches (enable branch protection).
- Do not rebase a branch someone else has based work on without coordinating.

## Merge vs. Rebase vs. Squash-merge

Local rebase is for syncing your branch. The GitHub PR merge button is a separate choice:

| Strategy | Result on `main` | Use when | Avoid when |
|---|---|---|---|
| **Squash and merge** (default) | One commit per PR | Many WIP/fixup commits; PR title is a Conventional Commit | Commits are individually meaningful and should be preserved |
| **Rebase and merge** | Linear, each commit kept (new hashes) | Clean, atomic, well-messaged commits | Commit messages are messy; hashes referenced elsewhere before merge |
| **Merge commit** | Merge bubble, original hashes kept | Long-lived integration branches; preserving exact history | Linear history is required |

Squash-merge convention: set the PR title to a Conventional Commit (see [04-conventional-commits.md](04-conventional-commits.md)); it becomes the commit message on `main`.

## After the PR merges

```bash
git switch main
git pull --ff-only origin main
git branch -d feat/PAY-142-apple-pay          # use -D after squash-merge (not detected as merged)
git fetch origin --prune                      # drop stale remote-tracking refs
```
