# Package Management

Heimdal provides a unified interface for managing packages across multiple package managers. Packages are defined directly in `heimdal.yaml` under each profile's `packages:` section — there is no external package database.

## Table of Contents

- [Overview](#overview)
- [Supported Package Managers](#supported-package-managers)
- [Basic Commands](#basic-commands)
- [Package Search](#package-search)
- [Package Suggestions](#package-suggestions)
- [Configuration](#configuration)

## Overview

Heimdal's package system provides:

- **Config-driven** - Packages live in `heimdal.yaml` under each profile; `add`/`remove` modify the config
- **Native search** - `packages search` delegates to the native package manager (brew, apt, etc.)
- **Project detection** - `packages suggest` scans project files and recommends relevant packages
- **Per-manager lists** - Each package manager has its own list; no cross-platform name mapping

## Supported Package Managers

Heimdal automatically detects your platform and uses the appropriate package manager:

| Platform | Package Manager | Auto-detected | Notes |
|----------|----------------|---------------|-------|
| macOS | Homebrew | ✅ | Formulae + Casks |
| Debian/Ubuntu | APT | ✅ | apt-get |
| Fedora/RHEL/CentOS | DNF/YUM | ✅ | dnf or yum |
| Arch/Manjaro | Pacman | ✅ | pacman |
| Alpine Linux | APK | ✅ | apk |

You can see what was detected:

```bash
heimdal status
```

## Basic Commands

### List Configured Packages

```bash
# List packages configured in the current profile's heimdal.yaml
heimdal packages list
```

### Add a Package

```bash
# Add to config and install immediately
heimdal packages add neovim --manager homebrew

# Add to config only (skip immediate install)
heimdal packages add neovim --manager homebrew --no-install
```

### Remove a Package

```bash
# Remove from config only (package stays installed on system)
heimdal packages remove neovim --no-uninstall
```

> **Note:** `--no-uninstall` is the default behavior. Heimdal will warn you that the package was not uninstalled from the system.

### Get Package Information

```bash
# Heimdal will direct you to check the native package manager for detailed info
heimdal packages info neovim
```

### Manage Package Groups

```bash
# Heimdal will inform you that groups are managed directly in heimdal.yaml
heimdal packages groups
```

## Package Search

`packages search` shells out to the native package manager's search command:

```bash
# Search using the native package manager
heimdal packages search neovim
```

**What this does:**
- Runs the native package manager search (e.g., `brew search neovim`, `apt search neovim`)
- Returns results directly from the package manager
- No local database or fuzzy matching — results depend on the native tool

## Package Suggestions

`packages suggest` scans your project files and recommends packages to add:

```bash
# Scan current directory
heimdal packages suggest

# Scan a specific directory
heimdal packages suggest --dir ~/my-project
```

**Detected project types:**

| File | Suggested packages |
|------|-------------------|
| `Cargo.toml` | Rust toolchain |
| `package.json` | Node.js / npm |
| `Gemfile` | Ruby / bundler |
| `requirements.txt` / `pyproject.toml` | Python |
| `go.mod` | Go |

**Example output:**
```
Detected Rust project (Cargo.toml found)

Suggested packages for homebrew:
  - rust
  - cargo

Add these to your profile? (Y/n)
```

## Configuration

### In heimdal.yaml

Packages are listed under each profile's `packages:` section, organized by package manager:

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:user/dotfiles.git"  # optional

profiles:
  default:
    packages:
      homebrew: [git, vim, ripgrep]
      homebrew_casks: [iterm2]
      apt: [git, vim, ripgrep]
      dnf: [git, vim]
      pacman: [git, vim]
      apk: [git, vim]
```

Each package manager key holds its own list — there is no single canonical name that maps across managers.

### Profile-specific packages

```yaml
profiles:
  work:
    extends: default
    packages:
      homebrew: [docker, kubectl, terraform]
      homebrew_casks: [postman, zoom]

  personal:
    extends: default
    packages:
      homebrew: [spotify]
      homebrew_casks: [vlc]
```

## Troubleshooting

### Installation fails

**Check package manager:**
```bash
which brew  # or apt-get, dnf, pacman, apk
```

**Install Homebrew (macOS) if needed:**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Package not found

Use the native package manager search to find the correct package name:

```bash
heimdal packages search <partial-name>
# or directly:
brew search <name>
apt search <name>
```

---

**Next:** [Learn about Dotfile Management →](Dotfile-Management)

**See also:** [Configuration Reference →](Configuration)
