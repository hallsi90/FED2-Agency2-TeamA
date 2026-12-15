# Contributing – Team B

How we branch, commit, review and merge. Agreed by the team in a poll on 14 December 2026. If something doesn't work for us, propose a change in a PR.

## Branches

| Branch                      | Purpose                                                             | Rules                                                                |
| --------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `main`                      | Production – what is deployed and shown at the Friday Sprint Review | Protected. Only updated by merging `develop` via PR before each demo |
| `develop`                   | Integration – all finished features land here                       | Protected. Default branch. Only updated via PR                       |
| `feat/<short-name>`         | New feature, e.g. `feat/recipe-search`                              | Branch from `develop`, PR into `develop`                             |
| `fix/<short-name>`          | Bug fix, e.g. `fix/empty-search-state`                              | Branch from `develop`, PR into `develop`                             |
| `docs/`, `chore/`, `style/` | Docs, config, styling-only changes                                  | Branch from `develop`, PR into `develop`                             |

Nobody pushes directly to `main` or `develop`.

## Workflow

```bash
git switch develop
git pull
git switch -c feat/recipe-search
# work, commit often
git push -u origin feat/recipe-search
# open a PR into develop on GitHub
```

Before opening a PR, update your branch with the latest `develop`:

```bash
git switch develop
git pull
git switch feat/recipe-search
git merge develop
```

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type: short description` in lowercase and imperative mood ("add", not "added").

| Type       | Use for                           | Example                                   |
| ---------- | --------------------------------- | ----------------------------------------- |
| `feat`     | New feature                       | `feat: add recipe search`                 |
| `fix`      | Bug fix                           | `fix: handle empty search results`        |
| `style`    | CSS/visual changes, no logic      | `style: adjust recipe card spacing`       |
| `refactor` | Code change without new behaviour | `refactor: extract filter logic to utils` |
| `docs`     | Documentation                     | `docs: add QA test plan`                  |
| `chore`    | Config, dependencies, tooling     | `chore: add eslint config`                |
| `test`     | Tests                             | `test: add search filter tests`           |

Since we keep all commits when merging, every commit message ends up in `develop` and `main`. Keep them meaningful.

## Pull requests

Every PR must:

- Target `develop` (except the release PR from `develop` to `main`)
- Link its issue in the description, e.g. `Closes #12`
- Describe what changed and how to test it
- Include screenshots for UI changes

### Review and merge rules

1. **Peer approval:** at least one teammate who didn't write the code reviews and approves. Usually the Scrum Master, since they merge; the designer can review UI changes.
2. **QA sign-off:** the QA Lead tests the PR against the test plan and approves it with a comment starting with `QA: Approved` and the devices tested. If it fails, QA requests changes and opens bug issues. For PRs made by the QA Lead, two other teammates approve.
3. **Merging:** the **Scrum Master** merges once both approvals are in, using **Create a merge commit**. After merging, delete the temporary working branch (e.g. `feat/...`, `docs/...`). `develop` and `main` are never deleted.
4. **Release to `main`:** before each Sprint Review (Friday), the Scrum Master opens a PR from `develop` to `main`. QA does a final smoke test on `develop`, then the Scrum Master merges it and the site is deployed.

Branch protection on `main` and `develop` requires 2 approvals (peer + QA) and blocks direct pushes.
