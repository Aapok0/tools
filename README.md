# tools

Personal shell scripts for small, repeatable tasks.

## Setup

```bash
git clone git@github.com:YOUR_USER/tools.git ~/Workspace/tools
chmod +x ~/Workspace/tools/*
```

Add to `PATH` in `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/Workspace/tools:$PATH"
```

Or symlink individual scripts into `~/bin`.

Each script supports `-h` / `--help` for full options.

## Scripts

| Script | Purpose |
|--------|---------|
| `check-swap-size` | Recommend swap size from RAM (GiB, matches `fallocate` / LVM) |
| `git-https-to-ssh` | Switch a GitHub repo origin from HTTPS to SSH |
| `strip-blank-spaces` | Find or fix trailing blanks and tabs under a directory |

### check-swap-size

Linux only. Reads `/proc/meminfo` (KiB), reports sizes in GiB.

```bash
check-swap-size                  # interactive hibernation prompt
check-swap-size -n               # no hibernation, system RAM
check-swap-size -H -r 32         # hibernation, simulate 32 GiB RAM
```

Formulas:

- **Hibernation:** RAM + sqrt(RAM) GiB
- **No hibernation:** max(2, sqrt(RAM)) GiB

Prints a ready-to-run `fallocate -l NG` example.

### git-https-to-ssh

```bash
git-https-to-ssh /path/to/repo
```

Converts `https://github.com/user/repo.git` → `git@github.com:user/repo.git`. Exits cleanly if already SSH. GitHub HTTPS only.

### strip-blank-spaces

```bash
strip-blank-spaces ./src              # report issues
strip-blank-spaces -f ./src           # fix in place
strip-blank-spaces -x legacy ./src    # skip extra paths
```

Skips common dependency, build, cache, and lock-file paths by default. With `-f`: strips trailing spaces/tabs and expands tabs to spaces (default tab width 4).

## Requirements

- bash 4+
- `check-swap-size`: Linux (`/proc/meminfo`)
- `strip-blank-spaces`: `find`, `grep`, `sed`, `expand`
