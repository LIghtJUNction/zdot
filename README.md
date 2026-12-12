# zdot

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1464549207.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872112196&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Small, explicit dotfile deployments and Git synchronization.

zdot links files from a repository into your home directory. You preview the
changes, apply them, and can restore any originals you chose to back up.
The native Linux executable uses Rust `no_std`, Project Z's
[zclap](https://github.com/LIghtJUNction/zclap), and direct system calls.
It has no allocator, libc dependency, daemon, or background network activity.

## Install

Download a matching archive and `SHA256SUMS` from
[Releases](https://github.com/LIghtJUNction/zdot/releases), verify the checksum,
and extract it into `~/.local`. The archive contains `bin/zdot`, its manual,
completion, and license. Linux x86_64 and aarch64 are supported.

From source, install Rust 1.100 and a C-compatible linker, then:

```sh
make check
make install PREFIX="$HOME/.local"
```

The linker produces a static ELF; no C library is linked.
Use `make uninstall PREFIX="$HOME/.local"` to remove the installed program,
manual and completion. Remove deployments separately with `zdot remove`.

## Use

```sh
zdot init --root "$HOME/dotfiles"
cp "$HOME/.zshrc" "$HOME/dotfiles/files/zshrc"
printf 'files/zshrc\t.zshrc\n' > "$HOME/dotfiles/profile.zdot"

zdot plan --root "$HOME/dotfiles" --target "$HOME" --json
zdot apply --root "$HOME/dotfiles" --target "$HOME" --backup
zdot status --root "$HOME/dotfiles" --target "$HOME"
zdot remove --root "$HOME/dotfiles" --target "$HOME"
```

Each profile line has `source<TAB>destination`. Paths are relative to the
repository and target respectively. Files, whole directories, spaces and
Unicode names work. Empty lines and `#` comments are ignored.

`plan` only reads. `apply` refuses existing files unless `--backup` is explicit.
Repeated application keeps matching links. `remove` uses the saved deployment
profile, restores originals, and refuses to remove a destination you replaced.
Edits made through a managed symlink edit the repository's source file.

## Keep recovery data in XDG state

Use one stable, private state directory for a deployment when the home directory
should contain only the chosen configuration links:

```sh
zdot plan --root "$HOME/dotfiles" --target "$HOME" \
  --state-dir "$HOME/.local/state/zdot/desktop" --backup --json
zdot apply --root "$HOME/dotfiles" --target "$HOME" \
  --state-dir "$HOME/.local/state/zdot/desktop" --backup
zdot status --root "$HOME/dotfiles" --target "$HOME" \
  --state-dir "$HOME/.local/state/zdot/desktop"
zdot remove --root "$HOME/dotfiles" --target "$HOME" \
  --state-dir "$HOME/.local/state/zdot/desktop"
```

Pass the same `--state-dir` on every command. `plan` and `status` never create
it. `apply` creates missing directories with mode `0700`; recovery metadata and
original files stay there. This mode adds no `.zdot-state` or `.zdot.lock` to
the target's top level. The JSON plan reports the selected `state_dir`.

The state directory must be absolute, private, and outside the source repository
and every managed source or destination. Existing directory components must be
real directories. Original files move without copying, so `--backup` requires
the state directory and those originals to share a filesystem. A failed move
rolls back earlier changes. Omitting `--state-dir` keeps the original layout.

## Sync

Initialize your repository and choose its remote using normal Git commands.
`zdot init` creates the file layout; it does not run Git or configure an account.

```sh
git -C "$HOME/dotfiles" init
git -C "$HOME/dotfiles" add profile.zdot files
git -C "$HOME/dotfiles" commit -m "Add chosen dotfiles"
git -C "$HOME/dotfiles" remote add origin YOUR_REMOTE

zdot sync --root "$HOME/dotfiles" status
zdot sync --root "$HOME/dotfiles" pull
zdot sync --root "$HOME/dotfiles" push
```

Sync uses the installed Git at `/usr/bin/git` or `/bin/git`.
Pull only fast-forwards. Commit creation, remote selection, merge resolution
and credentials stay with Git. A pull does not automatically deploy a changed
profile. No shell is used to construct Git arguments.

## Boundaries

- Up to 128 mappings and 64 KiB per profile; limits fail before deployment.
- Parent symlinks, source symlinks, traversal, overlapping destinations and
  source/destination containment are rejected.
- Change a profile by removing its previous deployment, editing it, then applying
  it again. Keep the repository at its original path until removal.
- Metadata defaults to the target's `.zdot-state` directory; `--state-dir`
  selects an explicit recovery store. A target directory lock serializes new
  zdot processes. Default mode also retains the legacy `.zdot.lock` contract.
  State is never uploaded by zdot.
- Ordinary apply failures roll back newly created links and moved originals.
  An interrupted deployment retains its journal for `remove` recovery.
  Concurrent edits by other programs are outside this transaction model.
- Linux 4.11 or later and mounted `/proc` are required.

[Design and recovery](docs/design.md) ·
[Performance measurements](docs/performance.md) ·
[Contributing](CONTRIBUTING.md) ·
[oh-my-ztty](https://github.com/LIghtJUNction/oh-my-ztty)

MIT.
