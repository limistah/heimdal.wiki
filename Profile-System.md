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
  version: "1.0"
  repo: "git@github.com:user/dotfiles.git"

sources:
  packages:
    - git
    - vim
    - tmux

profiles:
  default:
    sources:
      - packages
    dotfiles:
      use_stowrc: true
```

Apply this profile:
```bash
heimdal apply
```

### Multiple Profiles

Define multiple profiles for different machines:

```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:user/dotfiles.git"

sources:
  packages:
    - git
    - vim
    - tmux

profiles:
  # Work laptop
  work-laptop:
    sources:
      - packages
      - name: homebrew
        packages:
          - kubectl
          - aws-cli
          - docker
    dotfiles:
      use_stowrc: true

  # Personal desktop
  personal-desktop:
    sources:
      - packages
      - name: apt
        packages:
          - steam
          - gimp
    dotfiles:
      use_stowrc: true

  # Minimal server
  server:
    sources:
      - packages
    dotfiles:
      use_stowrc: true
```

Apply specific profile:
```bash
heimdal apply --profile work-laptop
```

## Profile Inheritance

Profiles can extend other profiles to share common configuration.

### Base Profile Pattern

Create a base profile with shared configuration:

```yaml
profiles:
  # Base profile (shared config)
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true
      ignore:
        - "*.swp"
        - "*.tmp"

  # Work laptop extends base
  work-laptop:
    extends: base
    sources:
      - name: homebrew
        packages:
          - kubectl
          - aws-cli
    hooks:
      post_apply:
        - command: "echo 'Work laptop configured!'"

  # Personal desktop extends base
  personal-desktop:
    extends: base
    sources:
      - name: homebrew
        casks:
          - spotify
          - discord
```

**Inheritance is additive:**
- Child profiles **inherit** all config from parent
- Child profiles **add** their own config
- Child profiles **cannot remove** parent config

### Multi-Level Inheritance

You can chain inheritance:

```yaml
profiles:
  # Level 1: Base
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true

  # Level 2: Developer (extends base)
  developer:
    extends: base
    sources:
      - name: homebrew
        packages:
          - neovim
          - git
          - gh

  # Level 3: Web developer (extends developer)
  web-dev:
    extends: developer
    sources:
      - name: homebrew
        packages:
          - node
          - yarn
          - docker

  # Level 3: Rust developer (extends developer)
  rust-dev:
    extends: developer
    sources:
      - name: homebrew
        packages:
          - rust
          - cargo
```

### Resolved Configuration

See what a profile looks like after inheritance:

```bash
# Show resolved profile configuration
heimdal profile show work-laptop --resolved
```

Output:
```yaml
Profile: work-laptop (extends: base)
Resolved Configuration:
  Sources:
    - packages: git, vim, tmux
    - homebrew.packages: kubectl, aws-cli
  Dotfiles:
    use_stowrc: true
    ignore: ["*.swp", "*.tmp"]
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

### OS-Specific Configuration

Different config per operating system:

```yaml
profiles:
  universal:
    sources:
      - packages
      - name: homebrew     # macOS only
        packages:
          - neovim
      - name: apt          # Linux (Debian/Ubuntu)
        packages:
          - neovim
    hooks:
      post_apply:
        # macOS-specific
        - command: "defaults write com.apple.dock autohide -bool true"
          os: ["macos"]
          fail_on_error: false
        # Linux-specific
        - command: "sudo systemctl enable ssh"
          os: ["linux"]
          fail_on_error: false
```

Heimdal automatically:
- Installs from Homebrew only on macOS
- Installs from APT only on Linux
- Runs OS-specific hooks based on `os` field

### Hostname-Based Configuration

Apply different settings per hostname:

```yaml
profiles:
  work-laptop:
    sources:
      - packages
    hooks:
      post_apply:
        - command: "setup-vpn"
          when: "hostname | grep -q 'work-laptop'"
```

### Environment-Based Configuration

Use environment variables:

```yaml
profiles:
  developer:
    sources:
      - packages
    hooks:
      post_apply:
        - command: "setup-dev-environment"
          when: "[ \"$ENV\" = \"development\" ]"
```

## Best Practices

### 1. Use Base Profile for Common Config

Extract shared configuration into a base profile:

```yaml
profiles:
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true
      ignore:
        - "*.swp"
        - "*.tmp"

  work-laptop:
    extends: base
    # Only work-specific config here

  personal-desktop:
    extends: base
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
    extends: base
    sources:
      - name: homebrew
        packages: [node, yarn, docker]

  # ❌ Bad: Too broad
  everything:
    sources:
      - name: homebrew
        packages: [node, python, rust, kubectl, docker, steam, ...]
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
    extends: base
    sources:
      - name: homebrew
        packages:
          - kubectl    # Kubernetes CLI
          - aws-cli    # AWS management
          - docker     # Container runtime
```

### 6. Use Profile-Specific Dotfiles

Organize dotfiles by profile:

```
~/.dotfiles/
├── base/              # Shared dotfiles
│   ├── .bashrc
│   └── .vimrc
├── work/              # Work-specific
│   ├── .gitconfig
│   └── .ssh/config
└── personal/          # Personal-specific
    └── .gitconfig
```

Then configure profiles:

```yaml
profiles:
  work-laptop:
    dotfiles:
      files:
        - source: "base/.bashrc"
          target: "~/.bashrc"
        - source: "work/.gitconfig"
          target: "~/.gitconfig"

  personal-desktop:
    dotfiles:
      files:
        - source: "base/.bashrc"
          target: "~/.bashrc"
        - source: "personal/.gitconfig"
          target: "~/.gitconfig"
```

## Examples

### Example 1: Work vs Personal

```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:user/dotfiles.git"

sources:
  packages:
    - git
    - vim
    - tmux

profiles:
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true

  work:
    extends: base
    sources:
      - name: homebrew
        packages:
          - kubectl
          - aws-cli
          - terraform
        casks:
          - slack
          - zoom
    hooks:
      post_apply:
        - command: "setup-vpn"
          description: "Configure work VPN"

  personal:
    extends: base
    sources:
      - name: homebrew
        packages:
          - node
          - python
        casks:
          - spotify
          - discord
          - steam
```

### Example 2: Developer Specializations

```yaml
profiles:
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true

  developer:
    extends: base
    sources:
      - name: homebrew
        packages:
          - neovim
          - gh
          - docker

  web-dev:
    extends: developer
    sources:
      - name: homebrew
        packages:
          - node
          - yarn
          - nginx

  rust-dev:
    extends: developer
    sources:
      - name: homebrew
        packages:
          - rust
          - cargo-watch

  python-dev:
    extends: developer
    sources:
      - name: homebrew
        packages:
          - python
          - pipenv
```

### Example 3: Multi-Platform

```yaml
profiles:
  universal:
    sources:
      - packages           # Cross-platform
      - homebrew          # macOS
      - apt               # Linux (Debian/Ubuntu)
      - dnf               # Linux (Fedora)
      - pacman            # Linux (Arch)
    dotfiles:
      use_stowrc: true
    hooks:
      post_apply:
        # macOS
        - command: "defaults write com.apple.dock autohide -bool true && killall Dock"
          os: ["macos"]
          fail_on_error: false
        # Linux
        - command: "sudo systemctl enable ssh"
          os: ["linux"]
          fail_on_error: false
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
  base:          # ← Parent must exist
    sources: [...]
  
  child:
    extends: base  # ← References existing parent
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
