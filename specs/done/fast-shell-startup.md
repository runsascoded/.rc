# Faster shell startup

## Context

From the `~/.config/tmux` session, 2026-12-28. The question was why restoring tmux sessions after a reboot pins all CPUs for minutes.

Each new bash spent about 5s wall / 4.7s CPU (user+sys) sourcing `~/.rc` (`/usr/bin/time -p bash -lc true` on m3, 10 cores, load ~10). The cost landed in three places:

- **tmux restore**: ~112 pane shells at once, ~525 CPU-seconds before restored programs even start.
- **Every Claude Code Bash tool call**: Claude Code runs each command as `bash -c -l '<cmd>'`; `.rc`'s early return only covered shells that are both non-interactive and non-login, so these loaded everything (one tool call had `$SECONDS`=10 before its command started).
- **Every new pane or window.**

Goal: `bash -lc true` and `bash -ic exit` under ~0.5s, with interactive shells keeping everything they have today.

## Changes landed (2026-12-28)

1. **Global git config upkeep off the per-shell path** (was ~2s: one `bash`+`git config`+`grep` fork-set per module, 45 in git-helpers plus per-module calls from `.rc`):
   - `git-add-global-file` (git-helpers `config/`) reads `git config --global --get-all <key>` once per invocation and compares in bash, so a batch of N files costs one read. It also rejects a file path passed as the config key — previously a *silent no-op* (caught a long-broken call in `~/.private/.00-ryan-rc`, now fixed to pass `include.path`).
   - git-helpers' `append_subdir_to_path` accumulates module `.gitconfig`s while `.git-rc` is being sourced (`_git_rc_batch`), flushed in one `git-add-global-file` call at the end. Gotcha: the flag must be a scalar — `[ -n "${arr+x}" ]` on a declared-but-empty array tests element 0 and fails, which silently disabled batching on the first attempt.
   - `.rc`'s `load_helpers` does the same while `_RC_LOADING` is set, flushing one `git-add-global-ignore` + one `git-add-global-file` near the end of `.rc`.
2. **Java** (`java/.java-rc`, was ~0.7s):
   - `set_java_home_fast` resolves `JAVA_HOME` from `~/.jenv/version` + the `~/.jenv/versions/<v>` symlink (fallback `/usr/libexec/java_home`, then the JVM-based `set_java_home`, which remains as `sjh`).
   - `jenv init - --no-rehash` output is cached via `eval_cached`, minus the `jenv refresh-plugins` line it always emits. (`jenv rehash` no longer runs per shell; run it manually after installing JDKs.)
3. **`eval_cached <name> <cmd>...`** (new, in `bash/vars/.vars-rc`, duplicated in git-helpers' `.git-rc` for standalone use): caches generator output in `${XDG_CACHE_HOME:-$HOME/.cache}/rc/<name>.bash`, regenerating when the generator binary (`$EVAL_CACHED_BIN` or `command -v <cmd>`, symlinks resolved) is newer. Applied to: `dvx`/`pds`/`ghpr` shell-integrations, `dffs-shell-integration`, `git-didi`, `direnv hook bash`, `rbenv init - --no-rehash bash` (ruby module, which also dropped per-shell rehash), `globus --bash-completer`.
4. **`bash/vars/.vars-rc`**: `append_to`/`prepend_to`/`remove_from`/`dedupe_path_var` read variables via `${!var}` instead of a `$(eval "echo \$$var")` fork per call.
5. **Interactive-only gating**: git-helpers' `.gitcomplete`, `.git-completion.bash`, `.git-alias-completions.bash`, and `globus --bash-completer` only load when `[[ $- == *i* ]]`.
6. **Early return for non-interactive login shells** (approved by Ryan): `.rc` exports `RC_LOADED=1` at the end; a non-interactive shell with it set returns immediately, relying on the inherited environment. To cover the ~130 public functions that were defined as plain `foo() {}` (not `defn`), `.rc` now ends with a generic export pass: with `shopt -s extdebug`, `declare -F` reports each function's source file, and every function defined under `~/.rc`, `~/.private`, `~/.config/tmux` or `~/.cache/rc` is `export -f`'d — except those registered as completions (`complete -F`), since `_`-helpers called by exported functions (e.g. `tma` → `_iterm_profile`) must themselves be exported. nvm internals (`~/.nvm`/homebrew nvm.sh) stay unexported. Known caveat: the inherited environment is as stale as the parent shell.
7. **Found while profiling** (not in the original ranking):
   - `brew --prefix` forks (~0.15s each) in `osx/.osx-rc` (`OPENBLAS`, `OPENSSL_ROOT_DIR`), `osx/.brew-rc` (`cellar`), `js/.js-rc` (nvm) → static `${HOMEBREW_PREFIX:-/opt/homebrew}/opt/<formula>` paths (`.brew-rc` derives `HOMEBREW_PREFIX` statically when unset).
   - `which-exists` was an external script, forked dozens of times per shell → shadowed by a builtin-only function in `which/.which-rc` (script kept for use from other scripts).
   - `~/.bash_profile` duplicated `direnv hook bash` and `rbenv init`; removed (the `direnv` and `ruby` modules own them).
8. **`bash-startup-profile`** (new CLI in `bash/`): wraps the xtrace profiling method below; optional TRACE arg to aggregate an existing trace, `-l` for `bash -x -lc true`, `-n` top-N. (`utz` doesn't pull in `click`; the script declares both.)

## Results

- `bash -lc true` with `RC_LOADED` inherited (the Claude-tool-call / child-shell case): **~0.2-0.35s** (from ~5-15s). Note: Claude Code sessions only benefit once the `claude` process itself is restarted from a shell that loaded the new `.rc`.
- Full load (first login shell, interactive panes): traced wall 16.2s → **3.0s**; untraced ~2.2-2.7s wall at load ~8-12 (baseline was 5s at load ~10). No single line costs >0.2s now; the remainder is a flat tail of thousands of `defn`/`alias` definitions, so a sub-0.5s *full* load would need a deferred/compiled-rc architecture (not attempted).
- Verification: interactive shells keep completions (`complete -p git`), functions (`type ghws`, `tma`), the direnv hook (`declare -F _direnv_hook`), `JAVA_HOME`, and the prompt; `git config --global --get-all include.path` has no duplicates; early-returned shells have `ghws`/`tma`/`prepend_to`/`eval_cached`/`venv_list` as functions.

## Deployment notes

- Committed per-repo and pushed: git-helpers, bash, java, dvc, direnv, js, which, osx, ruby submodules; `~/.rc` superproject (`srv`); `~/.private` and `~/.private/oa`. `osx` and `ruby` gitlinks are only tracked on the `all` branch — their bumps still need a commit there (this work was done from a `srv` checkout).
- `~/.private/oa/.rc`'s tracked content was an empty blob, so committing the globus change necessarily committed the whole (previously uncommitted) file.

## Profiling method

Bash 5's `EPOCHREALTIME` in `PS4` timestamps every traced line; `bash-startup-profile` (in `bash/`) runs the shell and aggregates per-file and per-line costs:

```bash
bash-startup-profile -l            # profile `bash -x -lc true`
bash-startup-profile tmp/trace.txt # aggregate an existing xtrace
```

Equivalent manual capture:

```bash
cd ~ && PS4='+${EPOCHREALTIME} ${BASH_SOURCE[0]}:${LINENO} ' bash -x -ic exit 2> tmp/xtrace.txt
```

Tracing inflates times 2-3×; use it for ranking. When profiling the full load after this change, unset the marker: `env -u RC_LOADED bash-startup-profile -l`.
