# Faster shell startup

## Context

From the `~/.config/tmux` session, 2026-12-28. The question was why restoring tmux sessions after a reboot pins all CPUs for minutes.

Each new bash spends about 5s wall / 4.7s CPU (user+sys) sourcing `~/.rc`. That's `/usr/bin/time -p bash -lc true` on m3 (10 cores) at load average ~10. `bash -ic exit` took 6–8s under heavier load. The cost lands in three places:

- **tmux restore**: ~112 pane shells start at once, about 525 CPU-seconds, so all 10 cores are busy for about a minute before the restored programs (including ~45 `claude -c --chrome`) even start.
- **Every Claude Code Bash tool call**: Claude Code runs each command as `bash -c -l '<cmd>'`, with no shell snapshot. `-l` sources `~/.bash_profile` → `~/.bashrc` → `~/.rc/.rc`. The early return at the top of `.rc` only covers shells that are both non-interactive and non-login, so these shells load everything. In one tool call, `$SECONDS` was already 10 when the command started. With ~50 Claude sessions, that's 5–10s of latency per command plus constant background CPU.
- **Every new pane or window.**

Goal: `bash -lc true` and `bash -ic exit` under ~0.5s, with interactive shells keeping everything they have today.

## Where the time goes

Measured directly, without tracing:

| Cost | Where | Per shell |
|---|---|---|
| `git-add-global-file include.path <module>/.gitconfig`, called 45 times (once per git-helpers module); each call forks `bash`, `git config --global --get-all` and `grep`, ~40ms | `git/.git-rc:58` (`append_subdir_to_path`) | 1.9s |
| `set_java_home` → `java_home` → `java -XshowSettings:properties -version`, which starts a JVM (multi-threaded, so CPU > wall) | `java/.java-rc:62` | 0.49s |
| `eval "$(jenv init -)"`, which runs `jenv rehash` and `jenv refresh-plugins` | `java/.java-rc:61` | 0.22s |
| Generated integrations: `dvx shell-integration` (0.15s), `pds shell-integration` (0.12s), `git-didi shell-integration bash` (0.12s), plus `ghpr shell-integration bash`, `dffs-shell-integration bash git-diff-x`, `globus --bash-completer` | `dvc/.dvc-rc:6`, `js/.js-rc:325`, `git/diff/.git-rc:74,98`, `git/github/.git-rc:731`, `~/.private/oa/.rc:25` | ~0.6s |

From the xtrace profile (see below; tracing inflates times 2–3×, so these numbers are for ranking only):

| Cost | Where | Traced |
|---|---|---|
| Other per-shell global git config upkeep: `git add-global-ignore` per `load_helpers` module with a `global.gitignore`, `git add-global-config-file`, `git add-global-file core.excludesfile` / `core.attributesfile` | `.rc:67`, `git/.git-rc:159,172,173` | ~0.8s |
| `prepend_to` / `append_to` read the variable with `$(eval "echo \$$var")`, a fork per call | `bash/vars/.vars-rc` | 1.2s |

Secondary costs:

- **Exported functions**: `define_function` runs `export -f` on everything, giving 2302 exported functions and ~197KB of environment. Every child `bash` starts in ~27ms instead of ~18ms with a clean environment, and every `exec` copies that environment.
- **Duplicate init**: `~/.bash_profile` also runs `eval "$(direnv hook bash)"` and `eval "$(rbenv init - --no-rehash bash)"`, while `direnv/.direnv-rc:7` and `ruby/.ruby-rc:19` (`rbenv init -`, with rehash) do the same.
- **`PATH`**: ~150 entries, with duplicates (`~/.rbenv/shims`, `~/.rc`, `~/.private` each appear twice).

## Proposed changes, by payoff

1. **Take global git config upkeep off the per-shell path.** It only changes anything when a module is added. Either:
   - read `git config --global --get-all include.path` once per shell, compare in bash, and fork only for missing entries; or
   - move it into an explicit setup command, or run it only when a stamp file is older than the modules' `.gitconfig` files.

   Either one saves ~2s or more.
2. **Java:**
   - Use `jenv init - --no-rehash`, which jenv 0.6.0 supports. Its `jenv-init` still always emits `jenv refresh-plugins`, so consider caching the init output without that line, and running it only when plugins change.
   - Set `JAVA_HOME` without starting a JVM, e.g. `/usr/libexec/java_home` on macOS, or resolve it from jenv's version file, or set it lazily.
3. **Cache generated integrations** with an `eval_cached <name> <cmd...>` helper. It writes `${XDG_CACHE_HOME:-$HOME/.cache}/rc/<name>.bash` and regenerates it when the generator binary (from `command -v`, symlinks resolved) is newer than the cache.
4. **`vars-rc`:** use `${!var}` instead of `$(eval "echo \$$var")`.
5. **Non-interactive login shells** (Claude's `bash -c -l`): skip completions and other interactive-only setup when `[[ $- != *i* ]]`. That covers `complete` calls, `.git-completion.bash`, `.git-alias-completions.bash`, and the completion halves of the integrations.
   - **Bigger option, needs Ryan's call:** these shells already inherit the parent's `PATH` and all 2302 exported functions. So `.rc` could return early when a marker exported by a fully loaded parent is present (e.g. `RC_LOADED=1`, exported at the end of `.rc`).
   - **What's lost:** ~495 unexported functions (e.g. `tma` and `tmk` from `~/.config/tmux/.tmux-rc`) and ~2000 aliases. The aliases don't matter, because `expand_aliases` is off in those shells and they never expand anyway.
   - **Risk:** the environment can be stale if `.rc` changed after the parent pane started.

## Verification

- Compare `/usr/bin/time -p bash -lc true` and `/usr/bin/time -p bash -ic exit` before and after, at similar load.
- Interactive shells still have:
  - completions (`complete -p tma`, `complete -p git`);
  - functions (`type ghws`);
  - the direnv hook (`declare -F _direnv_hook`);
  - `JAVA_HOME` set;
  - the prompt.
- From a Claude session, `echo $SECONDS` as the first thing in a Bash tool command prints ~0.
- Re-run the profile and confirm nothing new dominates.

## Notes

- **Scope:** git-helpers (`git/`, including `git/diff`, `git/github`, `git/config`), `java/`, `js/`, `dvc/`, `bash/vars/`, `.rc` itself, `~/.private/oa/.rc` and `~/.bash_profile`. Several of these submodules (`git`, `dvc`, `js`, …) had uncommitted changes on 2026-12-28.
- **tmux side:** nothing is needed there; `~/.config/tmux/.tmux-rc` isn't among the top costs.

## Profiling method

Bash 5's `EPOCHREALTIME` in `PS4` timestamps every traced line:

```bash
cd ~ && PS4='+${EPOCHREALTIME} ${BASH_SOURCE[0]}:${LINENO} ' bash -x -ic exit 2> tmp/xtrace.txt
```

Then charge each line the time until the next traced line, summed by file and by line. This is worth landing as a CLI (e.g. `bash-startup-profile`), since it'll be rerun after each change:

```python
import re, sys
from collections import Counter
pat = re.compile(r'^(\++)(\d+\.\d+) (\S*):(\d+) (.*)$')
ev = [m for line in open(sys.argv[1], errors='replace') if (m := pat.match(line.rstrip('\n')))]
by_file, by_line, text = Counter(), Counter(), {}
for a, b in zip(ev, ev[1:]):
    d = float(b[2]) - float(a[2])
    by_file[a[3]] += d
    by_line[(a[3], int(a[4]))] += d
    text[(a[3], int(a[4]))] = a[5][:110]
print(f"wall {float(ev[-1][2]) - float(ev[0][2]):.2f}s, {len(ev)} trace lines")
for f, d in by_file.most_common(25): print(f"{d:6.2f}s  {f}")
for k, d in by_line.most_common(25): print(f"{d:6.2f}s  {k[0]}:{k[1]}  {text[k]}")
```

Top files in the 2026-12-28 trace (16.2s wall under xtrace):

| Traced time | File |
|---|---|
| 5.50s | `git/.git-rc` |
| 3.11s | `java/.java-rc` |
| 1.22s | `bash/vars/.vars-rc` |
| 0.74s | `git/github/.git-rc` |
| 0.68s | `js/.js-rc` |
| 0.64s | `osx/.osx-rc` |
| 0.57s | `git/diff/.git-rc` |
| 0.50s | `.rc` |
| 0.44s | `dvc/.dvc-rc` |
| 0.37s | `py/venv-path-init.sh` |
