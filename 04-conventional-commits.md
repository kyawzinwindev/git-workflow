# 04 — Conventional Commits

Spec: <https://www.conventionalcommits.org/en/v1.0.0/>

## Format

```text
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

- `scope` is optional: the module/area affected (`api`, `auth`, `ci`).
- Description: imperative, lowercase, no trailing period, ≤ 72 chars.
- Body: explain *why*, wrapped at ~72 chars.
- Footers: `Refs: PAY-142`, `Closes #381`, `BREAKING CHANGE: ...`.

## Types

| Type | Use for | SemVer impact |
|---|---|---|
| `feat` | New user-facing capability | minor |
| `fix` | Bug fix | patch |
| `refactor` | Code change without behavior change | none |
| `perf` | Performance improvement | patch |
| `docs` | Documentation only | none |
| `test` | Add/fix tests | none |
| `chore` | Maintenance, deps, tooling | none |
| `ci` | CI/CD pipeline config | none |

Any type with `!` or a `BREAKING CHANGE:` footer → **major**.

## Examples

```text
feat(auth): add passkey login
fix(api): handle null customer id in checkout
refactor(db): extract query builder
perf(search): cache tokenized index
docs: add backport runbook
test(billing): cover proration edge cases
chore(deps): bump axios to 1.7.4
ci: cache node_modules in build job
```

## Breaking changes

Use `!` after the type/scope and explain in a footer:

```text
feat(api)!: remove v1 /orders endpoint

BREAKING CHANGE: clients must migrate to /v2/orders.
Refs: PLAT-88
```

## Enforce

Optional commit-msg linting with commitlint:

```bash
npm i -D @commitlint/cli @commitlint/config-conventional
echo "export default { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
echo "$(git log -1 --pretty=%B)" | npx commitlint     # verify last message
```

With squash-merge, lint the **PR title**; it becomes the commit on `main`.

## PR checklist

- [ ] Branch name uses `feat/`, `fix/`, `hotfix/`, or `chore/`
- [ ] Rebased on latest `origin/main` (`git fetch origin && git rebase origin/main`)
- [ ] PR title is a valid Conventional Commit
- [ ] Breaking changes marked with `!` and a `BREAKING CHANGE:` footer
- [ ] Tests added/updated and passing in CI
- [ ] Docs updated if behavior changed
- [ ] Ticket/issue linked (`Closes #123`)
- [ ] No secrets, debug code, or unrelated changes
- [ ] Merge strategy chosen (see [01-branching-and-rebase.md](01-branching-and-rebase.md))
