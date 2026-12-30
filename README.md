# runsascoded/.rc – dotfiles

Bash aliases and helper scripts

## Quickstart
```bash
. <(curl -L https://j.mp/_rc) runsascoded/.rc
```

This downloads [`clone-and-source.sh`] and runs it on this repo, cloning into `.rc/` (with all submodules), appending to `.bashrc` (to `source` [`.rc`] in new sessions), and `source`ing [`.rc`] in the current session.

Every module is a registered submodule on the one branch ([srv]); [`.rc`]'s `load_helpers` silently skips module dirs that aren't checked out, so a machine only needs the subset it uses. For a leaner install (e.g. on servers, skipping mac-only modules):

```bash
git clone https://github.com/runsascoded/.rc.git ~/.rc
~/.rc/init-modules -s   # skips hammerspoon, iterm, osx, whisper
echo '. ~/.rc/.rc' >> ~/.bashrc
```

To update a lean install, use `git pull && git submodule update` (only touches modules that are already initialized). `prs` runs `git submodule update --init --recursive`, which pulls in every module.

[This repo][gl .rc] and [its submodules][gl rc] are also mirrored on GitLab.

## Install dependencies (optional)

A few submodules require additional setup steps (but can be ignored if unused):
- [hammerspoon](./hammerspoon) → [Hammerspoon]
- [java](./java) → [jenv](https://www.jenv.be/)
- [js](./js) → [nvm](https://github.com/nvm-sh/nvm)
- [parallel](./parallel) → [GNU Parallel](https://www.gnu.org/software/parallel/)
- [python](./py): doesn't install Python, but provides [`install_pyenv`] and [`install_conda`] helpers.
- [ruby](./ruby) → [rbenv](https://github.com/rbenv/rbenv)

### OSX

On OSX, these brew packages should cover most or all of the above:

```bash
brew install \
    1password-cli \
    autoconf \
    coreutils \
    gettext \
    git \
    grep \
    htop \
    jenv \
    mysql \
    ncurses \
    nvm \
    openssl \
    parallel \
    pcre \
    pcre2 \
    pkg-config \
    pyenv \
    pyenv-virtualenv \
    rbenv \
    readline \
    ruby-build \
    sqlite \
    xz \
    zlib
```

## Configs

### `git`
I typically run [git/config/init-instance] once per instance, to initialize global configs:
```bash
. .rc/git/config/init-instance
```

[`git/.git-rc`] automatically adds several configuration paths, if they exist:
- `core.excludesfile`: `~/git/ignore`, `~/global.gitignore`
- `core.attributesfile`: `~/git/attributes`, `~/.gitattributes`

### `htop`
Configure custom `htop` format ([`htoprc`]) for `root` user:
```
sudo mkdir -p /root/.config/htop
sudo ln $HOME/.rc/linux/htoprc /root/.config/htop/
```


[`clone-and-source.sh`]: https://github.com/ryan-williams/git-helpers/blob/main/clone/clone-and-source.sh
[`.rc`]: .rc
[srv]: https://github.com/runsascoded/.rc/tree/srv
[gl .rc]: https://gitlab.com/runsascoded/.rc
[gl rc]: https://gitlab.com/runsascoded/rc

[`install_pyenv`]: https://github.com/ryan-williams/py-helpers/blob/2d87d1e9268eb0306ca9a9a6608d90ee500d92b5/.py-rc#L163-L202
[`install_conda`]: https://github.com/ryan-williams/py-helpers/blob/2d87d1e9268eb0306ca9a9a6608d90ee500d92b5/.conda-rc#L16-L49
[Hammerspoon]: https://www.hammerspoon.org/
[git-helpers]: https://github.com/ryan-williams/git-helpers

[`git/.git-rc`]: https://github.com/ryan-williams/git-helpers/blob/main/.git-rc
[git/config/init-instance]: https://github.com/ryan-williams/git-helpers/blob/main/config/init-instance
[`htoprc`]: https://github.com/ryan-williams/linux-helpers/blob/main/htoprc
