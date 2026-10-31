# Package Management

Heimdal provides a unified interface for managing packages across multiple package managers. Packages are defined directly in `heimdal.yaml` under each profile's `packages:` section — there is no external package database, no network fetching, and no local cache.

## Table of Contents

- [Overview](#overview)
- [Supported Package Managers](#supported-package-managers)
- [Basic Commands](#basic-commands)
- [Package Search](#package-search)
- [Configuration](#configuration)
- [Top-Level Packages](#top-level-packages)
- [Administrator Passwords (sudo)](#administrator-passwords-sudo)
- [Install Report](#install-report)
- [Troubleshooting](#troubleshooting)

## Overview

Heimdal's package system:

- **Config-driven** — packages live in `heimdal.yaml`; `add`/`remove` commands modify the config file directly
- **Native search** — `packages search` delegates to the native package manager (`brew search`, `apt-cache search`, etc.)
- **Per-manager lists** — each manager has its own list; no cross-platform name mapping
- **`common` key** — use `common:` for packages that share the same name on all platforms; Heimdal installs them via the first available package manager on the current OS

## Supported Package Managers

Heimdal automatically detects your platform and installs only from the appropriate manager(s):

| Key | Manager | Platform |
|-----|---------|----------|
| `common` | Detected PM | Any — installs via the first available PM |
| `homebrew` | Homebrew formulae | macOS / Linux |
| `homebrew_casks` | Homebrew casks | macOS |
| `apt` | APT | Debian / Ubuntu |
| `dnf` | DNF | Fedora / RHEL |
| `pacman` | Pacman | Arch Linux |
| `apk` | APK | Alpine Linux |
| `mas` | Mac App Store | macOS |

Keys for managers not available on the current OS are silently skipped.

## Basic Commands

### Add a Package

```bash
# Add to config and install immediately
heimdal packages add neovim --manager homebrew

# Add to config only (skip installation)
heimdal packages add neovim --manager homebrew --no-install
```

### Remove a Package

```bash
# Remove from config and uninstall from system
heimdal packages remove neovim

# Remove from config only (leave installed on system)
heimdal packages remove neovim --no-uninstall
```

### List Packages

```bash
# List all packages defined in the current profile's config
heimdal packages list

# List only packages that are currently installed on the system
heimdal packages list --installed
```

### Get Package Information

```bash
# Shells out to the native PM's info command
heimdal packages info neovim
```

### Show What the Last Apply Did

```bash
# Installed, already-installed and failed packages from the last `heimdal apply`
heimdal packages report

# Only failures (with their error messages), or the whole report as JSON
heimdal packages report --failed
heimdal packages report --json
```

See [Install Report](#install-report).

## Package Search

`packages search` shells out directly to the native package manager — there is no local database:

```bash
heimdal packages search ripgrep
```

**What this does per platform:**

| Platform | Command run |
|----------|------------|
| macOS | `brew search <query>` |
| Debian/Ubuntu | `apt-cache search <query>` |
| Fedora/RHEL | `dnf search <query>` |
| Arch Linux | `pacman -Ss <query>` |
| Alpine | `apk search <query>` |

If the native PM is not available on the current OS, Heimdal displays the command you would need to run manually.

## Configuration

### Packages in `heimdal.yaml`

Packages are organized under `packages:` within each profile:

```yaml
profiles:
  default:
    packages:
      common: [git, curl, vim]         # installed on any OS via detected PM
      homebrew: [ripgrep, fzf]         # macOS/Linux — Homebrew
      homebrew_casks: [iterm2]         # macOS only — Homebrew casks
      apt: [ripgrep, fzf, build-essential]  # Debian/Ubuntu
      dnf: [ripgrep, fzf, gcc]         # Fedora/RHEL
      pacman: [ripgrep, fzf, base-devel]    # Arch Linux
      apk: [ripgrep, fzf, alpine-sdk]  # Alpine Linux
      mas:
        - { id: 497799835, name: Xcode }
        - "Amphetamine"
```

### Profile-Specific Packages

Add packages only for certain profiles:

```yaml
profiles:
  work:
    extends: default
    packages:
      homebrew: [slack, zoom, kubectl]
      homebrew_casks: [postman]

  personal:
    extends: default
    packages:
      homebrew_casks: [spotify, discord]
```

When `work` extends `default`, packages are **unioned**: the effective `homebrew` list for `work` includes both the `default` packages and the `work`-specific ones.

## Top-Level Packages

You can define packages outside any profile, at the top level. These are applied to **every** profile:

```yaml
# Applied to ALL profiles on ALL machines
packages:
  common: [git, curl, vim]
  homebrew: [mas]

profiles:
  default:
    packages:
      common: [ripgrep]
  work:
    extends: default
    packages:
      homebrew: [slack]
```

On a macOS machine running the `work` profile, Heimdal installs: `git`, `curl`, `vim` (common), `mas` (homebrew top-level), `ripgrep` (common from default), and `slack` (homebrew from work).

## Administrator Passwords (sudo)

Run `heimdal apply` as your normal user — **not** with `sudo`.

Some installs need administrator rights: every `apt`, `dnf`, `pacman` and `apk` install, and Homebrew casks that ship a `.pkg` installer or write to `/Library`. When the planned installs include any of these, Heimdal:

1. Pauses the progress display and asks for your password **once**, before anything installs:
   ```
     🔐 Some packages need administrator rights to install.
        Password for you:
   ```
   If you already ran `sudo` recently, there is no prompt.
2. Keeps that sudo session alive in the background until installs finish, so long runs don't time out half-way.
3. Runs `apt-get`/`dnf`/`pacman`/`apk` through `sudo -n` (non-interactive), one at a time, so they don't fight over the package database lock. Homebrew, `mas` and language toolchains still run in parallel as your user.

Installs never read from the keyboard, so a password prompt can no longer hide behind the progress bar and hang the run. If no sudo session is available (wrong password, cancelled prompt, or a non-interactive run such as auto-sync), root-only packages are reported as failed with a clear message instead of being attempted, and everything else still installs. For non-interactive runs, run `sudo -v` first.

**If you do run `sudo heimdal apply`**, Heimdal warns and runs Homebrew, `mas` and toolchains as the user who invoked sudo (Homebrew refuses to run as root), and keeps `~/.heimdal` files owned by that user.

## Install Report

Every `heimdal apply` (and therefore `heimdal sync`) records what happened to each package:

- **Installed** — installed during this run
- **Already installed** — skipped because the package manager reports it present
- **Failed** — with the error message from the package manager

After the install stage, Heimdal prints a one-line summary such as `3 installed, 41 already installed, 1 failed`. Failures that share the same error are grouped into one line listing the affected packages, and long errors are trimmed in the terminal.

The full record is kept in two places:

| Where | What |
|-------|------|
| `heimdal packages report` | Last run's installed / already installed / failed lists, from `~/.heimdal/state.json` |
| `~/.heimdal/logs/install-<timestamp>.log` | Plain-text log with the **complete** stdout and stderr of every failed install (last 20 runs kept) |

## Troubleshooting

### Homebrew can't run as root

```
Error: Running Homebrew as root is extremely dangerous and no longer supported.
```

You ran `heimdal apply` with `sudo`. Run it without `sudo` — Heimdal asks for your password itself when a package needs it. (Current versions also drop Homebrew back to your user automatically when run under `sudo`.)

### Package manager not found

```bash
which brew    # or apt-get, dnf, pacman, apk
```

If Homebrew is missing on macOS:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Package not found

Use search to verify the correct package name:

```bash
heimdal packages search <partial-name>
# or directly:
brew search <name>
apt-cache search <name>
```

### Package already installed warning

This is informational — Heimdal skips packages that are already installed. It is not an error.

---

**Next:** [Dotfile Management](Dotfile-Management)

**See also:** [Configuration Reference](Configuration)
