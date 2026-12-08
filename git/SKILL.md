---
name: git
description: >
  Use this skill for project-specific git workflows: initializing new repositories, formatting commits, executing git flow operations (feature, release, hotfix), summarizing branch changes, and determining version tags. Trigger on requests to initialize a repo, commit changes, summarize branch changes, tag releases, or manage git-flow branches. Skip for general git help or basic troubleshooting.
---

# Git Skill

Project-specific conventions for repository initialization, commits, versioning tags, and `git-flow-next` branching.

## 1. Initializing a New Repository

Create the directory, make an empty root commit tagged `v0.0.0` so `develop` can branch cleanly from `master` with an initial version baseline, then initialize `git-flow-next` non-interactively with `master` as the production branch and `v` as the version tag prefix:

```bash
# 1. Create the repository directory
mkdir "<path>"

# 2. Inside "<path>", initialize git, create and tag the empty root commit, and initialize git-flow
git init
git commit --allow-empty -m "Initial commit"
git tag v0.0.0
git flow init -d -m master -t v
```

This configures `master` (production), `develop` (integration), standard prefixes (`feature/`, `bugfix/`, `release/`, `hotfix/`, `support/`), and tag prefix `v`, and creates the `develop` branch.

## 2. Stage & Commit

Base commit messages strictly on the staged and unstaged changes. Stage only source and configuration changes; exclude generated files, build artifacts, and dependency directories (`node_modules/`, `bin/`, `obj/`).

### Message format

- **Simple change** (single area, obvious scope): Subject line only.
- **Complex change** (multiple areas, non-obvious motivation): Subject line, blank line, and a bulleted list of each significant change.
- Write plain-sentence subjects without Conventional Commit prefixes (avoid `fix:`, `feat:`, etc.).
- Omit AI tool attributions and `Co-Authored-By` trailers.

**Simple example:**
```text
Update grid styling. #123
```

**Complex example:**
```text
Update signature field behavior. #123

* Removed Sign button and moved onClick to grid
* Updated grid text styling
```

### Azure DevOps (ADO) work items

Append the work item ID with `#` in the subject line (e.g., `#123`; separate multiple items with commas: `#123, #124`). Avoid keywords like `Fixes`, `Fix`, or `Fixed` next to the ID, because ADO treats them as auto-close triggers that bypass the "Resolved" state.

## 3. Version Tags

Semver git tags matching `vMAJOR.MINOR.PATCH` (e.g., `v1.2.3`) are the single source of truth for version numbers. Read the current version from tags before starting a release or hotfix rather than assuming or hard-coding it:

```bash
# Most recent semver tag reachable from HEAD
git describe --tags --match "v*"

# Latest semver tag in the repo (first line is latest)
git tag --list "v*" --sort=-version:refname
```

Other than the initial `v0.0.0` tag during repository initialization, let `git flow release finish` and `git flow hotfix finish` create version tags automatically rather than running `git tag` manually, then push them:

```bash
git push origin --tags
```

## 4. Git Flow (`git-flow-next`)

Use the `git flow` CLI (`git-flow-next`) for all branching operations. If a command fails in an existing repo because git flow is not initialized, run `git flow init -d -t v` (add `-m master` if the production branch is `master` instead of `main`).

### Branch structure

| Branch | Purpose | Merges into |
|---|---|---|
| `master` / `main` | Production code | — |
| `develop` | Integration branch | `master` / `main` (via release) |
| `feature/*` | New features | `develop` |
| `bugfix/*` | Bugfixes for next release | `develop` |
| `release/*` | Release prep & bugfixes | `master` / `main` + `develop` |
| `hotfix/*` | Emergency prod fixes | `master` / `main` + `develop` |

### Common commands

```bash
# Inspect configured base branches, prefixes, and active topic branches
git flow overview

# Features
git flow feature start <name>                         # branch off develop
git flow feature finish <name>                        # merge back to develop, delete branch

# Releases (version without "v", e.g., 1.2.0)
git flow release start <version>                      # branch off develop
git flow release finish <version> -m "v<version>"     # merge to prod + develop, tag v<version>

# Hotfixes
git flow hotfix start <version>                       # branch off master/main
git flow hotfix finish <version> -m "v<version>"      # merge to prod + develop, tag v<version>

# Shorthand for the currently checked-out topic branch
git flow update                                       # merge/rebase latest from parent branch
git flow finish                                       # finish current topic branch
git flow publish                                      # push current topic branch to remote
git flow delete                                       # delete current topic branch
```

### Summarizing branch changes

`git-flow-next` has no `git flow log` subcommand. Check the parent branch with `git flow overview`, then use standard `git` commands against it (`develop` for `feature/*`, `bugfix/*`, `release/*`; `master` or `main` for `hotfix/*`):

```bash
# Commits unique to the current topic branch
git log develop..HEAD --oneline

# Full diff introduced since diverging from parent
git diff develop...HEAD
```
