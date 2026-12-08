---
name: git
description: >
  Use this skill for project-specific git workflows: initializing new repositories, formatting commits, executing git flow operations (feature, release, hotfix), summarizing branch changes, and determining version tags. Trigger on requests to initialize a repo, commit changes, summarize branch changes, tag releases, or manage git-flow branches. Skip for general git help or basic troubleshooting.
---

# Git Skill

Project-specific conventions for repository initialization, commits, versioning tags, and `git-flow-next` branching.

## 1. Initializing a New Repository

Create the directory, initialize the repo on `master`, initialize `git-flow-next` non-interactively, and tag the initial commit `v0.0.0` as the version baseline. Always pass `-m master` because `git-flow-next -d` defaults the production branch to `main` regardless of git's `init.defaultBranch`:

```bash
# 1. Create the repository directory
mkdir "<path>"

# 2. Inside "<path>", initialize git, initialize git-flow (creates the initial commit, master, and develop), and tag v0.0.0
git init -b master
git flow init -d -m master -t v
git tag v0.0.0 master
```

This configures `master` (production), `develop` (integration), standard prefixes (`feature/`, `bugfix/`, `release/`, `hotfix/`, `support/`), and tag prefix `v`, and leaves the repo on `develop`.

## 2. Stage & Commit

Base the commit message strictly on the changes being committed (staged changes if anything is already staged, otherwise the files you stage). Stage only source and configuration changes; exclude generated files, build artifacts, and dependency directories (`node_modules/`, `bin/`, `obj/`).

### Message format

- **Simple change** (single area, obvious scope): Subject line only.
- **Complex change** (multiple areas, non-obvious motivation): Subject line, blank line, and a bulleted list of each significant change.
- Write plain-sentence subjects without Conventional Commit prefixes (avoid `fix:`, `feat:`, etc.).
- Omit AI tool attributions and `Co-Authored-By` trailers.

**Simple example (no work item):**
```text
Update grid styling.
```

**Simple example (with work item):**
```text
Update grid styling. #123
```

**Complex example:**
```text
Update signature field behavior. #123, #124

* Removed Sign button and moved onClick to grid
* Updated grid text styling
```

### Azure DevOps (ADO) work items

When an ADO work item applies, reference it with `#<id>` in the subject line (separate multiple items with commas: `#123, #124`). Use `Fixes #<id>` selectively because ADO treats `Fixes`/`Fix`/`Fixed` as auto-close triggers:

- **Individual commits:** Use `#<id>` to link work items without closing them. Use `Fixes #<task number>` when the commit completes an ADO Task, and avoid `Fixes`/`Fix`/`Fixed` on User Stories or Bugs so they are not closed prematurely (bypassing the "Resolved" state while work is still in progress).
- **`git flow finish` merge commits:** Use `Fixes #<id>` to close the completed User Story or Bug (Section 4).

## 3. Version Tags

Semver git tags matching `vMAJOR.MINOR.PATCH` (e.g., `v1.2.3`) are the single source of truth for version numbers. Read the current version from tags before starting a release or hotfix rather than assuming or hard-coding it:

```bash
# Most recent semver tag reachable from HEAD
git describe --tags --match "v*"

# Latest semver tag in the repo (first line is latest)
git tag --list "v*" --sort=-version:refname
```

Other than the initial `v0.0.0` tag during repository initialization, let `git flow release finish` and `git flow hotfix finish` create version tags automatically rather than running `git tag` manually. When pushing a finished release or hotfix to the remote, include tags:

```bash
git push origin --tags
```

## 4. Git Flow (`git-flow-next`)

Use the `git flow` CLI (`git-flow-next`) for all branching operations. If a command fails in an existing repo because git flow is not initialized, check the repo's production branch (`git branch -a`) and run `git flow init -d -m <prod-branch> -t v` (explicitly pass `-m master` when the production branch is `master`, since `-d` defaults to `main`).

### Branch structure

| Branch | Purpose | Merges into |
|---|---|---|
| `master` / `main` | Production code | — |
| `develop` | Integration branch | `master` / `main` (via release) |
| `feature/*` | New features | `develop` |
| `bugfix/*` | Bugfixes for next release | `develop` |
| `release/*` | Release prep & bugfixes | `master` / `main` + `develop` |
| `hotfix/*` | Emergency prod fixes | `master` / `main` + `develop` |

### Finishing branches

On `git flow finish` (and `feature`/`bugfix`/`release`/`hotfix finish`), `-M` (`--merge-message`) sets the merge commit message while `-m` (`--message`) sets the tag message:

- Pass `-M` using the simple commit message format from Section 2, appending `Fixes #<id>` when closing an ADO User Story or Bug (e.g., `-M "Add signature grid. Fixes #123"`).
- On `release` and `hotfix` finishes, also pass `-m "v<version>"` for the annotated tag so git does not open an interactive editor.

### Common commands

```bash
# Inspect configured base branches, prefixes, and active topic branches
git flow overview

# Features & bugfixes
git flow feature start <name>                                                # branch off develop
git flow feature finish <name> -M "<summary>. Fixes #<id>"                   # merge back to develop, delete branch
git flow bugfix start <name>                                                 # branch off develop
git flow bugfix finish <name> -M "<summary>. Fixes #<id>"                    # merge back to develop, delete branch

# Releases (version without "v", e.g., 1.2.0)
git flow release start <version>                                             # branch off develop
git flow release finish <version> -M "<summary>. Fixes #<id>" -m "v<version>"  # merge to prod + develop, tag v<version>

# Hotfixes
git flow hotfix start <version>                                              # branch off master/main
git flow hotfix finish <version> -M "<summary>. Fixes #<id>" -m "v<version>"   # merge to prod + develop, tag v<version>

# Shorthand for the currently checked-out topic branch
git flow update                                                              # merge/rebase latest from parent branch
git flow finish -M "<summary>. Fixes #<id>"                                  # finish current topic branch (add -m "v<version>" on release/hotfix)
git flow publish                                                             # push current topic branch to remote
git flow delete                                                              # delete current topic branch
```

### Summarizing branch changes

`git-flow-next` has no `git flow log` subcommand. Check the parent branch with `git flow overview`, then use standard `git` commands against `<parent>` (`develop` for `feature/*`, `bugfix/*`, `release/*`; `master` or `main` for `hotfix/*`):

```bash
# Commits unique to the current topic branch
git log <parent>..HEAD --oneline

# Full diff introduced since diverging from parent
git diff <parent>...HEAD
```
