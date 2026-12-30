# Collapse the `all`/`srv` branch split into a single branch

## Motivation

The split existed so servers wouldn't carry mac-only modules, synced by a GHA workflow (`sync-branches.yml`). An audit (2026-12-28) found:

- The sync workflow has **never run once** (Actions enabled, workflow "active", `actions/runs` total_count = 0, including after a fresh push to `all`). The "automated syncing keeps `all` and `srv` in sync" story in `CLAUDE.md` has been fiction.
- The branches diverged from merge-base `9b05c7f`: `srv` ~309 commits ahead, `all` ~130 (inflated by manual cherry-pick echoes, but real: `all`'s `hammerspoon` gitlink was 39 commits stale).
- The documented convention ("always work on `all`") inverted in practice: `srv` is the GitHub default branch and where all work lands.
- The split is unnecessary anyway: submodules aren't cloned unless `submodule update --init`ed, and `load_helpers` silently skips missing module dirs — so a single branch can register every module while servers init only a subset.

## Plan

1. **Merge histories, keep `srv`'s tree**: on `srv`, `git merge -s ours all` — preserves `all`'s 130 commits as reachable history with zero content change.
2. **Register every module in `.gitmodules`**: add the 5 previously-all-only modules (`1pass`, `hammerspoon`, `osx`, `ruby`, `xlsx`) and 4 newly-created ones (`cf`, `gcloud`, `iterm`, `whisper` — repos created 2026-12-29 under `ryan-williams/*-helpers`), with gitlinks at current local HEADs (all pushed).
3. **`.rc`**: add `ruby`, `xlsx`, `cf` to the main `load_helpers` list (`1pass`/`gcloud` were already in it on both branches; `iterm` already loads in the Darwin block; `hammerspoon`/`whisper` are config/content-only, nothing to load).
4. **Server installs**: new `init-modules` script — default inits every submodule; `-s`/`--server` skips the mac-only set (`hammerspoon`, `iterm`, `osx`, `whisper`). README documents it.
5. **README**: drop the branch-split explanation; port `all`'s extra content (OSX brew-install section, `hammerspoon`/`ruby` dependency bullets); quickstart no longer branch-qualified.
6. **Delete dead branch machinery**: `.github/workflows/sync-branches.yml`, `.github/workflows/update-branches.yml`, `sync-branches.py`, `sync-branches-wrapper.sh`, `rc-update-branches.sh`, `commit-submodules.sh` (hardcodes `gh-all`/`gh-server`/`gl-all`/`gl-server`), `.githooks/post-checkout.sh` (branch-flip logic for branches that no longer exist). Keep `configure-remotes.sh` (GitLab submodule remotes are still real).
7. **`CLAUDE.md`**: rewrite the branch-structure / workflow sections for the single-branch world.
8. **Remote cleanup**: delete `all` on GitHub (history preserved via the merge). On GitLab (`gl`): push `srv`, make it the default, delete stale `server` and `all`.
9. **Branch name**: keep `srv` (the name is now merely historical) to avoid breaking every machine's tracking config; optionally rename to `main` later as a follow-up.

## Out of scope / flagged

- Legacy GitHub branches `docker`, `il`, `reduced`, `test-all`: not part of this change; reviewed and deleted afterwards (see Outcome).
- `gl-all`/`gl-server` style per-host submodule branch juggling: dies with the machinery above; submodule `gl` remotes remain for manual mirroring.

## Outcome (2026-12-29)

Implemented as planned, in superproject commits `21c5b6f` (spec), `e377fab` (`-s ours` merge of `all`), `3bd1ce3` (collapse). Deltas from the plan: none. `commit-submodules.sh` was also removed (hardcoded the dead `gh-all`/`gh-server`/`gl-all`/`gl-server` branches). `.githooks/post-checkout.sh` wasn't even wired locally (`core.hooksPath` points at pnpm-dep-source hooks). The old `gcloud` module was rebased onto the pre-existing `ryan-williams/gcloud-helpers` repo (2020 history preserved; default branch switched `master`→`main`).

Follow-up, same day: the legacy branches `docker` (`b9fcd5f`), `il` (`2dc66fe`), `reduced` (`eacb91b`) and `test-all` (`7bea2b5`) were reviewed (nothing missing from `srv`) and deleted, as were the local-only `gh-all` (`bf14719`), `gl-all` (`93ccbbc`) and `gl-server` (`cf6da53`). `srv` is the only branch left.

Correction, same day: replacing GitLab's `all` / `server` with a copy of `srv` left it pulling submodules from GitHub, losing an intentional difference. GitLab's `srv` is now built from a separate `glm` branch that merges `srv` (see "GitHub / GitLab" in `CLAUDE.md`), with `gl-all` and `gl-server` merged in for history.
