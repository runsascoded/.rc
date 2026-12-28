# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a dotfiles repository (`.rc`) that provides modular bash helpers organized as git submodules. It contains 44+ specialized command-line utility modules.

## Architecture

- **Modular design**: Each utility category is a separate git submodule
- **Branch structure**: Multiple branches for GitHub/GitLab and all/srv configurations
  - `all` - GitHub with all modules
  - `srv` (default branch) - GitHub with server-only modules
  - `gl-all` - GitLab with all modules
  - `gl-server` - GitLab with server-only modules
  - Automated syncing via GitHub Actions keeps `all` and `srv` in sync
- **Auto-loading**: Main `.rc` file sources all helper modules automatically

## Key Commands

### Repository Management
- `prs` / `pull_remote_source` - Update repo and all submodules, reload configuration
- `commit-submodules.sh` - Commit changes across all submodules for all branches
- `rc-update-branches.sh` - Merge and push changes across GitHub/GitLab branches
  - Run from `all` branch only
  - Use `-p` flag for push-only mode
  - Use `-f` for force push
  - Use `-n` for dry-run
- `configure-remotes.sh` - Set up dual GitHub/GitLab remotes for submodules

### Git Workflow
- Always work on `all` branch for new changes
- Use `git submodule-auto-commit -a` to commit submodule changes
- GitHub Actions automatically syncs commits between `all` and `srv` branches
- Run `rc-update-branches.sh` to merge and push to GitLab remotes

### Testing
- Individual modules may have test scripts in their `test/` directories
- No global test suite - modules are independent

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

### Updating Submodules
```bash
git submodule update --remote --merge
```

### Creating Commits Across Branches
1. Make changes on `all` branch
2. Push to GitHub - automated sync will handle `srv` branch
3. Run `rc-update-branches.sh` to merge and push to GitLab

## Important Notes

- The repository uses extensive git aliases defined in the `git/` submodule
- SSH and git configurations are automatically set up during sourcing
- Platform-specific modules (osx, hammerspoon) are only in the `all` branches
- When resolving cherry-pick conflicts on srv branches, non-server modules are automatically removed