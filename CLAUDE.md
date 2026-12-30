# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a dotfiles repository (`.rc`) that provides modular bash helpers organized as git submodules. It contains 59 specialized command-line utility modules.

## Architecture

- **Modular design**: Each utility category is a separate git submodule, registered in `.gitmodules`
- **Single branch**: `srv` (the default; the name is historical — it previously meant "server-only modules", before the `all`/`srv` split was collapsed in Dec 2026)
- **Subset checkouts**: `load_helpers` (in `.rc`) silently skips module dirs that aren't checked out, so machines init only the modules they use; `init-modules [-s|--server]` inits everything (or everything minus mac-only modules: `hammerspoon`, `iterm`, `osx`, `whisper`)
- **Auto-loading**: Main `.rc` file sources all helper modules automatically
- **GitHub and GitLab are peers**: each is self-contained, and its viewers shouldn't be able to tell it isn't primary. See "GitHub / GitLab" below

## Key Commands

### Repository Management
- `prs` / `pull_remote_source` - Update repo and already-checked-out submodules, reload configuration (doesn't check out newly-added modules; use `init-modules` for that)
- `init-modules [-s]` - Initialize submodules (all, or server subset)
- `configure-remotes.sh` - Set up dual GitHub/GitLab remotes for submodules

### Git Workflow
- Work directly on `srv`; commit submodule changes, push them, then bump gitlinks in the superproject (commit messages like `` `aws+1, git+2` ``)
- Use `git submodule-auto-commit -a` to commit submodule changes

### Testing
- Individual modules may have test scripts in their `test/` directories
- No global test suite - modules are independent

## GitHub / GitLab

Some content intentionally differs between the two hosts, long-term. Never force-push one over the other.

- **This repo**: `srv` → `gh/srv`; `glm` → `gl/srv` (worktree: `wt/glm`). `glm` differs only in `.gitmodules` URLs, links and install commands in `README.md` / `CLAUDE.md`, and gitlinks of the forked modules
- **Forked modules** (`1pass`, `aws`, `dvc`, `parquet`, `py`): `ghm` → `gh/main`, `glm` → `gl/main`. READMEs differ, and in `dvc` / `parquet` CI does too. Cherry-pick between the branches
- **Other modules**: same history on both hosts; fast-forward GitLab's `main` to GitHub's

To update GitLab: push modules there first, then `git merge srv` in `wt/glm`, keeping GitLab URLs in `.gitmodules` (including for new modules) and pointing forked modules' gitlinks at their `glm`, and `git push gl glm:srv`.

## Module Structure

Each submodule typically contains:
- Executable scripts (added to PATH)
- `.*rc` files (sourced during initialization)
- Module-specific README.md documentation

## Common Development Tasks

### Adding a New Helper Script
1. Navigate to the appropriate submodule directory
2. Create executable script following existing naming conventions
3. Scripts are automatically available in PATH after reload

### Adding a New Module
1. Create the repo (`ryan-williams/<name>-helpers`), clone it under the repo root
2. Register it in `.gitmodules` (alphabetical), stage the gitlink
3. Add it to the `load_helpers` list in `.rc` (if it has rc files or PATH scripts); mac-only modules go in the Darwin-gated block

### Updating Submodules
```bash
git submodule update --remote --merge
```

## Important Notes

- The repository uses extensive git aliases defined in the `git/` submodule
- SSH and git configurations are automatically set up during sourcing
- Non-interactive shells take an `RC_LOADED` early-return fast path (see `specs/done/fast-shell-startup.md`); profile startup with `bash/bash-startup-profile`
