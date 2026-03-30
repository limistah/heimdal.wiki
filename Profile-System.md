# Profile System

Manage different configurations for different machines and environments with Heimdal's profile system.

## Table of Contents

- [Overview](#overview)
- [Why Use Profiles?](#why-use-profiles)
- [Basic Profile Setup](#basic-profile-setup)
- [Profile Inheritance](#profile-inheritance)
- [Managing Profiles](#managing-profiles)
- [Profile Commands](#profile-commands)
- [Conditional Configuration](#conditional-configuration)
- [Best Practices](#best-practices)

## Overview

Profiles let you define different configurations for different contexts:

- **Work laptop** - Corporate tools, VPN configs, work-specific settings
- **Personal desktop** - Gaming tools, personal apps, media configs
- **Server** - Minimal setup, no GUI apps, server utilities
- **Development machine** - Full dev stack, IDEs, containers

**One dotfiles repository, multiple configurations.**

```
┌────────────────────────────────────────────────────┐
│            Single Dotfiles Repository              │
├────────────────────────────────────────────────────┤
│                                                    │
│  heimdal.yaml                                      │
│  ├── Profile: work-laptop                         │
│  │   ├── Packages: kubectl, aws-cli, docker       │
│  │   ├── Dotfiles: .zshrc, .vimrc, .gitconfig    │
│  │   └── Hooks: VPN setup, corp certificates     │
│  │                                                 │
│  ├── Profile: personal-desktop                    │
│  │   ├── Packages: steam, spotify, discord        │
│  │   ├── Dotfiles: .bashrc, .vimrc, .config/i3   │
│  │   └── Hooks: GPU setup, gaming tweaks         │
│  │                                                 │
│  └── Profile: server                              │
│      ├── Packages: tmux, vim, htop                │
│      ├── Dotfiles: .bashrc, .vimrc                │
│      └── Hooks: SSH hardening, firewall           │
│                                                    │
└────────────────────────────────────────────────────┘
```

## Why Use Profiles?

### Problem: One Config Doesn't Fit All

You have multiple machines with different needs:

- **Work laptop** needs Kubernetes tools but not gaming software
- **Personal desktop** needs Steam but not AWS CLI
- **Server** needs minimal setup without GUI apps

Without profiles, you'd need:
- ❌ Separate dotfiles repositories for each machine
- ❌ Manual cherry-picking of configurations
- ❌ Duplicated configurations across repos

### Solution: Profiles

With profiles, you get:
- ✅ **One repository** for all machines
- ✅ **Shared base configuration** with machine-specific overrides
- ✅ **Easy switching** between profiles
- ✅ **Inheritance** to reduce duplication

## Basic Profile Setup

### Single Profile

Simplest configuration with one profile:

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:user/dotfiles.git"

profiles:
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
```

Apply this profile:
```bash
heimdal apply
```

### Multiple Profiles

Define multiple profiles for different machines:

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:user/dotfiles.git"

profiles:
  # Work laptop
  work-laptop:
    packages:
      homebrew: [git, vim, tmux, kubectl, aws-cli, docker]
    dotfiles:
      - .vimrc
      - .zshrc

  # Personal desktop
  personal-desktop:
    packages:
      apt: [git, vim, tmux, steam, gimp]
    dotfiles:
      - .vimrc
      - .bashrc

  # Minimal server
  server:
    packages:
      apt: [git, vim, tmux, htop]
    dotfiles:
      - .vimrc
      - .bashrc
```

Apply specific profile:
```bash
heimdal apply --profile work-laptop
```

## Profile Inheritance

Profiles can extend other profiles to share common configuration.

When a child profile extends a parent:
- `dotfiles`, `packages`, `templates`, and `ignore` are **unioned** (merged)
- `hooks` are **replaced** by the child profile

### Base Profile Pattern

Create a base profile with shared configuration:

```yaml
profiles:
  # Base profile (shared config)
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
    ignore:
      - "*.swp"
      - "*.tmp"

  # Work laptop extends default
  work-laptop:
    extends: default
    packages:
      homebrew: [kubectl, aws-cli]
    hooks:
      post_apply:
        - "echo 'Work laptop configured!'"

  # Personal desktop extends default
  personal-desktop:
    extends: default
    packages:
      homebrew_casks: [spotify, discord]
```

**Inheritance behavior:**
- Child profiles **inherit and merge** packages, dotfiles, templates, and ignore from the parent
- Child profiles **replace** hooks from the parent
- Child packages are added on top of parent packages (same manager lists are unioned)

### Multi-Level Inheritance

You can chain inheritance:

```yaml
profiles:
  # Level 1: Base
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc

  # Level 2: Developer (extends default)
  developer:
    extends: default
    packages:
      homebrew: [neovim, gh]

  # Level 3: Web developer (extends developer)
  web-dev:
    extends: developer
    packages:
      homebrew: [node, yarn, docker]

  # Level 3: Rust developer (extends developer)
  rust-dev:
    extends: developer
    packages:
      homebrew: [rustup]
```

### Resolved Configuration

See what a profile looks like after inheritance:

```bash
# Show resolved profile configuration
heimdal profile show work-laptop --resolved
```

Output:
```yaml
Profile: work-laptop (extends: default)
Resolved Configuration:
  Packages:
    homebrew: [git, vim, tmux, kubectl, aws-cli]
    apt: [git, vim, tmux]
  Dotfiles:
    - .vimrc
    - .zshrc
  Ignore: ["*.swp", "*.tmp"]
  Hooks:
    post_apply:
      - echo 'Work laptop configured!'
```

## Managing Profiles

### Switching Profiles

Switch between profiles:

```bash
# Switch to profile (auto-applies)
heimdal profile switch work-laptop

# Switch without applying
heimdal profile switch work-laptop --no-apply

# Then apply manually
heimdal apply
```

### Current Profile

Check which profile is active:

```bash
heimdal profile current
```

Output:
```
Current profile: work-laptop
```

### List Profiles

View all available profiles:

```bash
# Simple list
heimdal profile list

# Detailed list
heimdal profile list --verbose
```

Output:
```
Available profiles:
  * work-laptop (active)
    personal-desktop
    server
```

### Profile Details

View profile configuration:

```bash
# Show profile
heimdal profile show work-laptop

# Show with inheritance resolved
heimdal profile show work-laptop --resolved
```

### Compare Profiles

Compare configurations between profiles:

```bash
# Compare with current profile
heimdal profile diff personal-desktop

# Compare two specific profiles
heimdal profile diff work-laptop personal-desktop
```

Output:
```
Profile Comparison: work-laptop vs personal-desktop

Common packages:
  ✓ git
  ✓ vim
  ✓ tmux

Only in work-laptop:
  + kubectl
  + aws-cli
  + docker

Only in personal-desktop:
  + steam
  + spotify
  + discord
```

## Profile Commands

### Switch Profile

```bash
# Switch and auto-apply
heimdal profile switch <profile-name>

# Switch without applying
heimdal profile switch <profile-name> --no-apply
```

### Show Profile

```bash
# Show profile configuration
heimdal profile show <profile-name>

# Show resolved (after inheritance)
heimdal profile show <profile-name> --resolved
```

### List Profiles

```bash
# List all profiles
heimdal profile list

# List with details
heimdal profile list --verbose
```

### Compare Profiles

```bash
# Compare with current
heimdal profile diff <profile-name>

# Compare two profiles
heimdal profile diff <profile1> <profile2>
```

### Current Profile

```bash
# Show active profile
heimdal profile current
```

## Conditional Configuration

Apply configuration conditionally based on environment.

### OS-Specific Dotfiles

Use `when` conditions on individual dotfile entries:

```yaml
profiles:
  default:
    dotfiles:
      - .vimrc
      - .zshrc
      - source: .config/nvim
        target: ~/.config/nvim
        when:
          os: [macos, linux]
```

Heimdal automatically installs packages only from the package manager native to the current OS. If a profile defines both `homebrew` and `apt` packages, only the appropriate manager's packages are installed.

### Hostname-Based Configuration

Use `when.hostname` on dotfile entries to restrict them to specific machines:

```yaml
profiles:
  work-laptop:
    dotfiles:
      - source: .ssh/config.work
        target: ~/.ssh/config
        when:
          hostname: "work-laptop-*"
```

### OS- and Profile-Scoped Dotfiles

```yaml
profiles:
  default:
    dotfiles:
      - source: .config/nvim
        target: ~/.config/nvim
        when:
          os: [macos]
          profile: [default, work-laptop]
```

## Best Practices

### 1. Use a Base Profile for Common Config

Extract shared configuration into a base profile:

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
    ignore:
      - "*.swp"
      - "*.tmp"

  work-laptop:
    extends: default
    # Only work-specific config here

  personal-desktop:
    extends: default
    # Only personal-specific config here
```

### 2. Name Profiles Descriptively

Use clear, descriptive names:

✅ Good names:
- `work-laptop`
- `personal-desktop`
- `linux-server`
- `macos-dev`

❌ Bad names:
- `profile1`
- `laptop`
- `config`

### 3. Keep Profiles Focused

Each profile should have a clear purpose:

```yaml
profiles:
  # ✅ Good: Clear purpose
  web-dev:
    extends: default
    packages:
      homebrew: [node, yarn, docker]

  # ❌ Bad: Too broad, hard to maintain
  everything:
    packages:
      homebrew: [node, python, rustup, kubectl, docker, ...]
```

### 4. Test Profile Switches

Always test switching between profiles:

```bash
# Dry-run first
heimdal profile switch work-laptop --no-apply
heimdal apply --dry-run

# Then apply
heimdal profile switch work-laptop
```

### 5. Document Your Profiles

Add comments to your configuration:

```yaml
profiles:
  # Work laptop configuration
  # Includes: Kubernetes tools, AWS CLI, Docker
  # Used on: MacBook Pro (work-laptop-2023)
  work-laptop:
    extends: default
    packages:
      homebrew:
        - kubectl    # Kubernetes CLI
        - aws-cli    # AWS management
        - docker     # Container runtime
```

### 6. Use Profile-Specific Dotfiles

Organize dotfiles by profile:

```
~/.dotfiles/
├── .bashrc            # Shared dotfiles
├── .vimrc
├── .ssh/
│   ├── config.work    # Profile-specific files
│   └── config.personal
```

Then configure profiles:

```yaml
profiles:
  work-laptop:
    dotfiles:
      - .bashrc
      - .vimrc
      - source: .ssh/config.work
        target: ~/.ssh/config

  personal-desktop:
    dotfiles:
      - .bashrc
      - .vimrc
      - source: .ssh/config.personal
        target: ~/.ssh/config
```

## Examples

### Example 1: Work vs Personal

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:user/dotfiles.git"

profiles:
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc

  work:
    extends: default
    packages:
      homebrew: [kubectl, aws-cli, terraform]
      homebrew_casks: [slack, zoom]
    hooks:
      post_apply:
        - "echo 'Configure work VPN'"

  personal:
    extends: default
    packages:
      homebrew: [node, python]
      homebrew_casks: [spotify, discord, steam]
```

### Example 2: Developer Specializations

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc

  developer:
    extends: default
    packages:
      homebrew: [neovim, gh, docker]

  web-dev:
    extends: developer
    packages:
      homebrew: [node, yarn, nginx]

  rust-dev:
    extends: developer
    packages:
      homebrew: [rustup, cargo-watch]

  python-dev:
    extends: developer
    packages:
      homebrew: [python, pipenv]
```

### Example 3: Multi-Platform

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim, tmux, neovim]    # macOS
      apt: [git, vim, tmux, neovim]          # Debian/Ubuntu
      dnf: [git, vim, tmux, neovim]          # Fedora
      pacman: [git, vim, tmux, neovim]       # Arch
    dotfiles:
      - .vimrc
      - .zshrc
    hooks:
      post_apply:
        - "echo 'Applied on $(hostname)'"
```

## Troubleshooting

### Profile Not Found

**Problem:** "Profile 'xyz' not found"

**Solution:**
```bash
# List available profiles
heimdal profile list

# Check spelling in heimdal.yaml
```

### Inheritance Chain Too Deep

**Problem:** Slow profile resolution due to deep inheritance

**Solution:**
```yaml
# ❌ Too deep (4 levels)
base -> developer -> web-dev -> react-dev

# ✅ Better (2-3 levels)
base -> web-dev
base -> rust-dev
```

### Profile Extends Missing Parent

**Problem:** "Parent profile 'xyz' not found"

**Solution:**
```yaml
# Ensure parent exists
profiles:
  default:          # ← Parent must exist
    packages:
      homebrew: [git]

  child:
    extends: default  # ← References existing parent
```

## Next Steps

- **[Configuration](Configuration)** - Full configuration reference
- **[Dotfile Management](Dotfile-Management)** - Manage dotfiles
- **[Template System](Template-System)** - Use variables in configs
- **[Git Sync](Git-Sync)** - Sync across machines

## Related Commands

```bash
# Profile management
heimdal profile list
heimdal profile show <name>
heimdal profile switch <name>
heimdal profile diff <name1> <name2>
heimdal profile current

# Apply profile
heimdal apply --profile <name>
heimdal apply --dry-run --profile <name>
```
