# Commands Overview

Complete reference of all Heimdal CLI commands.

## Table of Contents

- [Command Categories](#command-categories)
- [Getting Started](#getting-started)
- [Configuration Management](#configuration-management)
- [Package Management](#package-management)
- [Git Operations](#git-operations)
- [Profile Management](#profile-management)
- [Template & Secret Management](#template--secret-management)
- [State Management](#state-management)
- [Global Flags](#global-flags)

## Command Categories

Heimdal commands are organized into logical categories:

| Category | Commands | Purpose |
|----------|----------|---------|
| **Setup** | `wizard`, `init`, `import` | Initial setup and migration |
| **Configuration** | `apply`, `validate`, `config` | Manage configuration |
| **Packages** | `packages` | Install and manage packages |
| **Git Sync** | `sync`, `commit`, `push`, `pull`, `status`, `diff` | Version control |
| **Profiles** | `profile`, `profiles` | Switch between configs |
| **Templates** | `template` | Render config templates |
| **Secrets** | `secret` | Manage sensitive data |
| **State** | `state`, `rollback`, `history` | Track changes |
| **Branching** | `branch`, `remote` | Git branch management |
| **Automation** | `auto-sync` | Background sync |

## Getting Started

### `heimdal wizard`

Interactive setup wizard for new users.

```bash
heimdal wizard
```

**What it does:**
- Scans for existing dotfiles
- Detects installed packages
- Generates `heimdal.yaml` configuration
- Sets up Git repository (optional)
- Creates initial profile

**See:** [Heimdal Wizard](Heimdal-Wizard) guide

### `heimdal init`

Initialize Heimdal on a new machine with existing configuration.

```bash
heimdal init --profile work-laptop --repo git@github.com:user/dotfiles.git
```

**Options:**
- `--profile` - Profile name to activate
- `--repo` - Git repository URL
- `--path` - Local dotfiles path (default: `~/.dotfiles`)

**Example:**
```bash
heimdal init \
  --profile personal-desktop \
  --repo git@github.com:johndoe/dotfiles.git \
  --path ~/dotfiles
```

### `heimdal import`

Import configuration from existing dotfile managers.

```bash
heimdal import --from stow --path ~/dotfiles
```

**Supported tools:**
- GNU Stow
- dotbot
- chezmoi
- yadm
- homesick

**Options:**
- `--from` - Tool to import from (or `auto` to detect)
- `--path` - Path to dotfiles directory
- `--output` - Output path for generated config
- `--preview` - Preview without importing

**Example:**
```bash
# Auto-detect existing tool
heimdal import --from auto --path ~/dotfiles

# Import from specific tool
heimdal import --from stow --path ~/dotfiles --output ~/heimdal.yaml
```

## Configuration Management

### `heimdal apply`

Apply configuration: install packages, create symlinks.

```bash
heimdal apply [OPTIONS]
```

**Options:**
- `--dry-run, -n` - Show what would be done
- `--force, -f` - Force overwrite conflicts

**Examples:**
```bash
# Apply configuration
heimdal apply

# Preview changes
heimdal apply --dry-run

# Force overwrite conflicts
heimdal apply --force
```

**See:** [Heimdal Apply](Heimdal-Apply) guide

### `heimdal validate`

Validate `heimdal.yaml` configuration file.

```bash
heimdal validate [--config PATH]
```

**Options:**
- `--config` - Path to config file (default: current directory)

**Examples:**
```bash
# Validate current directory
heimdal validate

# Validate specific file
heimdal validate --config ~/dotfiles/heimdal.yaml
```

**Checks:**
- YAML syntax
- Required fields present
- Profile references valid
- Package sources defined
- Hook syntax correct

### `heimdal config`

Get or set configuration values.

```bash
heimdal config <ACTION> [OPTIONS]
```

**Actions:**
- `get <key>` - Get configuration value
- `set <key> <value>` - Set configuration value
- `show` - Show all configuration

**Examples:**
```bash
# Get current profile
heimdal config get profile

# Set default profile
heimdal config set profile work-laptop

# Show all config
heimdal config show
```

## Package Management

### `heimdal packages`

Manage packages across all package managers.

```bash
heimdal packages <ACTION> [OPTIONS]
```

**Actions:**

| Action | Description | Example |
|--------|-------------|---------|
| `add <name>` | Add package | `heimdal packages add neovim` |
| `remove <name>` | Remove package | `heimdal packages remove vim` |
| `search <query>` | Search packages | `heimdal packages search editor` |
| `info <name>` | Show package info | `heimdal packages info docker` |
| `list` | List packages | `heimdal packages list` |
| `suggest` | Suggest packages | `heimdal packages suggest` |
| `list-groups` | List package groups | `heimdal packages list-groups` |
| `show-group <id>` | Show group info | `heimdal packages show-group web-dev` |
| `add-group <id>` | Install group | `heimdal packages add-group rust-dev` |
| `outdated` | Show outdated | `heimdal packages outdated` |
| `upgrade` | Upgrade packages | `heimdal packages upgrade` |
| `update` | Update database | `heimdal packages update` |

**Examples:**
```bash
# Add package
heimdal packages add neovim

# Search packages
heimdal packages search "text editor"

# Install package group
heimdal packages add-group web-dev

# Show outdated packages
heimdal packages outdated

# Upgrade all packages
heimdal packages upgrade --all
```

**See:** [Heimdal Packages](Heimdal-Packages) guide

## Git Operations

### `heimdal sync`

Sync dotfiles: commit, pull, push, apply.

```bash
heimdal sync [OPTIONS]
```

**Options:**
- `--quiet, -q` - Silent mode (for cron)
- `--dry-run, -n` - Show what would be synced

**What it does:**
1. Commits local changes
2. Pulls from remote
3. Resolves conflicts
4. Pushes to remote
5. Applies configuration

**Example:**
```bash
# Full sync
heimdal sync

# Dry-run sync
heimdal sync --dry-run
```

**See:** [Heimdal Sync](Heimdal-Sync) guide

### `heimdal status`

Show current status of dotfiles.

```bash
heimdal status [--verbose]
```

**Shows:**
- Repository path
- Current branch
- Modified files
- Untracked files
- Package status
- Symlink status

**Example:**
```bash
# Basic status
heimdal status

# Detailed status
heimdal status --verbose
```

### `heimdal diff`

Show changes compared to repository.

```bash
heimdal diff [OPTIONS]
```

**Options:**
- `--verbose, -v` - Show line counts
- `--interactive, -i` - Interactive mode (commit or discard)

**Example:**
```bash
# Show changes
heimdal diff

# Interactive diff
heimdal diff --interactive
```

### `heimdal commit`

Commit changes to dotfiles repository.

```bash
heimdal commit [OPTIONS] [FILES...]
```

**Options:**
- `--message, -m` - Commit message
- `--auto, -a` - Auto-generate message
- `--push, -p` - Push after commit

**Examples:**
```bash
# Commit with message
heimdal commit -m "Update vim configuration"

# Auto-generate message
heimdal commit --auto

# Commit and push
heimdal commit -m "Add zsh plugins" --push

# Commit specific files
heimdal commit -m "Update vimrc" .vimrc
```

### `heimdal push`

Push committed changes to remote.

```bash
heimdal push [OPTIONS]
```

**Options:**
- `--remote, -r` - Remote name (default: origin)
- `--branch, -b` - Branch name (default: current)

**Examples:**
```bash
# Push to default remote
heimdal push

# Push to specific remote
heimdal push --remote upstream

# Push specific branch
heimdal push --branch main
```

### `heimdal pull`

Pull changes from remote repository.

```bash
heimdal pull [OPTIONS]
```

**Options:**
- `--rebase, -r` - Use rebase instead of merge

**Examples:**
```bash
# Pull with merge
heimdal pull

# Pull with rebase
heimdal pull --rebase
```

### `heimdal branch`

Manage Git branches.

```bash
heimdal branch <ACTION> [OPTIONS]
```

**Actions:**
- `current` - Show current branch
- `list` - List all branches
- `create <name>` - Create new branch
- `switch <name>` - Switch to branch
- `info` - Show tracking info

**Examples:**
```bash
# Show current branch
heimdal branch current

# List branches
heimdal branch list

# Create branch
heimdal branch create feature-nvim

# Switch branch
heimdal branch switch main
```

### `heimdal remote`

Manage Git remotes.

```bash
heimdal remote <ACTION> [OPTIONS]
```

**Actions:**
- `list` - List remotes
- `add <name> <url>` - Add remote
- `remove <name>` - Remove remote
- `set-url <name> <url>` - Change URL
- `show <name>` - Show remote details
- `setup` - Interactive setup

**Examples:**
```bash
# List remotes
heimdal remote list

# Add remote
heimdal remote add origin git@github.com:user/dotfiles.git

# Interactive setup
heimdal remote setup
```

## Profile Management

### `heimdal profiles`

List available profiles.

```bash
heimdal profiles
```

**Output:**
```
Available profiles:
  * work-laptop (active)
    personal-desktop
    server
```

### `heimdal profile`

Manage profiles.

```bash
heimdal profile <ACTION> [OPTIONS]
```

**Actions:**
- `switch <name>` - Switch to profile
- `current` - Show active profile
- `list` - List all profiles
- `show <name>` - Show profile details
- `diff <name1> [name2]` - Compare profiles

**Examples:**
```bash
# Switch profile
heimdal profile switch work-laptop

# Show current profile
heimdal profile current

# List profiles
heimdal profile list

# Compare profiles
heimdal profile diff work-laptop personal-desktop
```

## Template & Secret Management

### `heimdal template`

Manage configuration templates.

```bash
heimdal template <ACTION> [OPTIONS]
```

**Actions:**
- `render [FILE]` - Render templates
- `validate [FILE]` - Check for undefined variables
- `vars` - List available variables

**Examples:**
```bash
# Render all templates
heimdal template render

# Render specific template
heimdal template render .gitconfig.tmpl

# Validate templates
heimdal template validate

# List variables
heimdal template vars
```

### `heimdal secret`

Manage secrets in OS keychain.

```bash
heimdal secret <ACTION> [OPTIONS]
```

**Actions:**
- `set <name> <value>` - Store secret
- `get <name>` - Retrieve secret
- `list` - List secret names
- `remove <name>` - Delete secret
- `exists <name>` - Check if exists
- `clear` - Remove all secrets

**Examples:**
```bash
# Store secret
heimdal secret set github_token "ghp_..."

# Retrieve secret
heimdal secret get github_token

# List secrets
heimdal secret list

# Remove secret
heimdal secret remove github_token
```

## State Management

### `heimdal state`

Manage system state.

```bash
heimdal state <ACTION>
```

**Actions:**
- `show` - Show current state
- `lock` - Lock state file
- `unlock` - Unlock state file
- `check-drift` - Detect configuration drift
- `resolve-conflicts` - Resolve state conflicts

**Examples:**
```bash
# Show state
heimdal state show

# Check for drift
heimdal state check-drift

# Resolve conflicts
heimdal state resolve-conflicts
```

### `heimdal rollback`

Rollback to previous configuration.

```bash
heimdal rollback [TARGET]
```

**Options:**
- `TARGET` - Commit hash or tag (default: previous commit)

**Examples:**
```bash
# Rollback to previous
heimdal rollback

# Rollback to specific commit
heimdal rollback abc123

# Rollback to tag
heimdal rollback v1.0.0
```

### `heimdal history`

Show configuration change history.

```bash
heimdal history [OPTIONS]
```

**Options:**
- `--limit, -l` - Number of entries (default: 10)

**Examples:**
```bash
# Show last 10 commits
heimdal history

# Show last 20 commits
heimdal history --limit 20
```

## Automation

### `heimdal auto-sync`

Manage automatic background synchronization.

```bash
heimdal auto-sync <ACTION> [OPTIONS]
```

**Actions:**
- `enable [--interval DURATION]` - Enable auto-sync
- `disable` - Disable auto-sync
- `status` - Show auto-sync status

**Examples:**
```bash
# Enable hourly sync
heimdal auto-sync enable --interval 1h

# Enable daily sync
heimdal auto-sync enable --interval 24h

# Check status
heimdal auto-sync status

# Disable
heimdal auto-sync disable
```

## Global Flags

Available for all commands:

| Flag | Short | Description |
|------|-------|-------------|
| `--verbose` | `-v` | Enable verbose logging |
| `--help` | `-h` | Show command help |
| `--version` | `-V` | Show version |

**Examples:**
```bash
# Verbose output
heimdal apply --verbose

# Show help
heimdal packages --help

# Show version
heimdal --version
```

## Quick Reference

### Most Common Commands

```bash
# First-time setup
heimdal wizard

# Apply configuration
heimdal apply

# Sync across machines
heimdal sync

# Add package
heimdal packages add neovim

# Switch profile
heimdal profile switch work

# Check status
heimdal status

# Commit changes
heimdal commit -m "Update configs"

# Push to remote
heimdal push
```

### Daily Workflow

```bash
# Morning: Pull latest changes
heimdal pull

# Apply changes
heimdal apply

# Work: Make changes to configs
vim ~/.vimrc

# Evening: Commit and push
heimdal commit -m "Update vim colorscheme"
heimdal push
```

### Emergency Commands

```bash
# Rollback bad changes
heimdal rollback

# Check what changed
heimdal diff

# Force reapply
heimdal apply --force

# Resolve conflicts
heimdal state resolve-conflicts
```

## Exit Codes

Heimdal uses standard exit codes:

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error |
| `2` | Configuration error |
| `3` | Git error |
| `4` | Package error |
| `130` | Interrupted by user (Ctrl+C) |

**Use in scripts:**
```bash
if heimdal apply; then
  echo "Success"
else
  echo "Failed with code $?"
fi
```

## Next Steps

**Detailed Command Guides:**
- [heimdal wizard](Heimdal-Wizard) - Interactive setup
- [heimdal apply](Heimdal-Apply) - Apply configuration
- [heimdal sync](Heimdal-Sync) - Sync dotfiles
- [heimdal packages](Heimdal-Packages) - Package management

**Feature Guides:**
- [Quick Start](Quick-Start) - Get started
- [Configuration](Configuration) - Config reference
- [Package Management](Package-Management) - Managing packages
- [Git Sync](Git-Sync) - Sync workflows

## Getting Help

```bash
# General help
heimdal --help

# Command-specific help
heimdal apply --help
heimdal packages add --help

# Check version
heimdal --version

# Verbose output for debugging
heimdal apply --verbose
```

**Community Support:**
- [GitHub Issues](https://github.com/limistah/heimdal/issues)
- [Discussions](https://github.com/limistah/heimdal/discussions)
- [Troubleshooting Guide](Troubleshooting)
