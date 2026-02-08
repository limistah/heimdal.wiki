# Git Sync

Keep your dotfiles synchronized across multiple machines using Git with Heimdal.

> **Note (v2.0.0):** Heimdal no longer provides `push`, `pull`, `branch`, and `remote` commands. Use native Git commands (`git push`, `git pull`, `git branch`, `git remote`) for these operations. Heimdal focuses on `commit` (with auto-generated messages) and `sync` (pull + apply) for dotfiles-specific workflows.

## Table of Contents

- [Overview](#overview)
- [Setup](#setup)
- [Basic Operations](#basic-operations)
- [Sync Workflow](#sync-workflow)
- [Conflict Resolution](#conflict-resolution)
- [Branch Management](#branch-management)
- [Auto-Sync](#auto-sync)
- [Rollback](#rollback)
- [Best Practices](#best-practices)

## Overview

Heimdal uses Git to version control and synchronize your dotfiles across machines.

```
┌─────────────────────────────────────────────────────────┐
│                Git Sync Architecture                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Machine A                   Machine B                  │
│  ┌─────────────┐            ┌─────────────┐            │
│  │  Dotfiles   │            │  Dotfiles   │            │
│  │  ~/dotfiles │            │  ~/dotfiles │            │
│  └──────┬──────┘            └──────┬──────┘            │
│         │                           │                   │
│         │ push                      │ pull              │
│         ▼                           ▼                   │
│  ┌──────────────────────────────────────────┐          │
│  │     GitHub / GitLab / Gitea             │          │
│  │     git@github.com:user/dotfiles        │          │
│  └──────────────────────────────────────────┘          │
│         ▲                           │                   │
│         │ pull                      │ push              │
│         │                           │                   │
│  ┌──────┴──────┐            ┌──────┴──────┐            │
│  │  Dotfiles   │            │  Dotfiles   │            │
│  │  ~/dotfiles │            │  ~/dotfiles │            │
│  └─────────────┘            └─────────────┘            │
│  Machine C                   Machine D                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**Benefits:**
- ✅ Version control for all configuration changes
- ✅ Sync configs across unlimited machines
- ✅ Collaborate with others (share configs)
- ✅ Rollback to previous states
- ✅ Branch for experimentation

## Setup

### Initial Setup

**1. Create Git repository:**

```bash
cd ~/dotfiles
git init
git add .
git commit -m "Initial dotfiles commit"
```

**2. Add remote:**

```bash
# GitHub
git remote add origin git@github.com:yourusername/dotfiles.git

# Or add remote using Git
git remote add origin git@github.com:yourusername/dotfiles.git
```

**3. Push to remote:**

```bash
git push -u origin main
```

**4. Configure in heimdal.yaml:**

```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:yourusername/dotfiles.git"

sync:
  enabled: true
  interval: "1h"
```

### Clone Existing Dotfiles

On a new machine, clone your dotfiles:

```bash
# Clone repository
git clone git@github.com:yourusername/dotfiles.git ~/dotfiles

# Run Heimdal wizard
cd ~/dotfiles
heimdal wizard

# Or apply directly
heimdal apply
```

## Basic Operations

### Check Status

See what has changed:

```bash
heimdal status
```

Output:
```
Repository: ~/dotfiles
Branch: main
Status: Clean / Modified files: 3

Modified:
  M .vimrc
  M .zshrc

Untracked:
  ?? new-script.sh
```

### Commit Changes

Save your changes:

```bash
# Commit with message
heimdal commit -m "Update vim configuration"

# Commit with auto-generated message
heimdal commit --auto

# Commit specific files
heimdal commit -m "Update zsh config" .zshrc
```

The commit command:
- Auto-stages changed files
- Creates commit with message
- Shows summary of changes

### Push Changes

Upload changes to remote:

```bash
# Push to default remote (origin)
heimdal push

# Push to specific remote
heimdal push --remote upstream

# Push specific branch
heimdal push --branch main
```

### Pull Changes

Download changes from remote:

```bash
# Pull from remote
heimdal pull

# Pull with rebase
heimdal pull --rebase

# Pull and auto-apply
heimdal pull --apply
```

## Sync Workflow

### Manual Sync

Sync changes between machines manually:

```bash
# On Machine A: Make changes and push
vim ~/.vimrc
heimdal commit -m "Update vimrc"
heimdal push

# On Machine B: Pull changes
heimdal pull
heimdal apply
```

### One-Command Sync

```bash
heimdal sync
```

This command:
1. Commits any local changes
2. Pulls from remote
3. Resolves conflicts (if any)
4. Applies configuration

### Sync with Commit

```bash
# Sync with custom message
heimdal sync -m "Update shell configs"

# Sync and force push
heimdal sync --force
```

## Conflict Resolution

### Detecting Conflicts

Heimdal detects when changes conflict:

```bash
heimdal pull
```

Output:
```
⚠  Conflict detected in .vimrc

Local changes:
  - set number
  + set relativenumber

Remote changes:
  - set number
  + set nonumber

Choose resolution:
  1. Keep local changes
  2. Keep remote changes
  3. Manual merge
  4. Abort pull
```

### Resolution Strategies

**1. Keep Local**

Preserve your local changes:

```bash
heimdal pull --strategy local
```

**2. Keep Remote**

Use remote version:

```bash
heimdal pull --strategy remote
```

**3. Manual Merge**

Resolve conflicts manually:

```bash
# Pull (stops on conflict)
heimdal pull

# Fix conflicts in editor
vim .vimrc

# Mark as resolved
git add .vimrc

# Complete pull
git rebase --continue
```

### Auto-Resolution

Configure default conflict strategy:

```yaml
sync:
  enabled: true
  conflict_strategy: "prompt"  # Options: prompt, local, remote
```

Options:
- `prompt` - Ask user (default)
- `local` - Always keep local
- `remote` - Always keep remote

## Branch Management

### View Branches

```bash
# Show current branch
heimdal branch current

# List all branches
heimdal branch list

# Show tracking information
heimdal branch info
```

Output:
```
Current branch: main
Tracking: origin/main
Ahead: 2 commits
Behind: 0 commits
```

### Create Branch

```bash
# Create and switch to new branch
heimdal branch create feature-nvim-config

# Create from specific branch
heimdal branch create feature-nvim-config --from main
```

### Switch Branch

```bash
# Switch to existing branch
heimdal branch switch main

# Switch and apply
heimdal branch switch work --apply
```

### Merge Branches

```bash
# Merge feature into current branch
git merge feature-nvim-config

# Or use rebase
git rebase feature-nvim-config
```

### Example: Experiment Safely

```bash
# Create experiment branch
heimdal branch create experiment-zsh

# Make changes
vim .zshrc
heimdal commit -m "Try new zsh theme"
heimdal apply

# If good, merge to main
heimdal branch switch main
git merge experiment-zsh
heimdal push

# If bad, delete branch
git branch -D experiment-zsh
heimdal branch switch main
```

## Auto-Sync

Automatically sync dotfiles at regular intervals.

### Enable Auto-Sync

```bash
# Sync every hour
heimdal auto-sync enable 1h

# Sync every 30 minutes
heimdal auto-sync enable 30m

# Sync daily
heimdal auto-sync enable daily
```

### Check Status

```bash
heimdal auto-sync status
```

Output:
```
Auto-sync: Enabled
Interval: 1 hour
Last sync: 2026-02-07 10:30:00
Next sync: 2026-02-07 11:30:00
```

### Disable Auto-Sync

```bash
heimdal auto-sync disable
```

### Configuration

Configure auto-sync in `heimdal.yaml`:

```yaml
sync:
  enabled: true
  interval: "1h"           # Sync interval
  auto_apply: true         # Auto-apply after sync
  notify:
    desktop: true          # Show desktop notifications
    log: true              # Log to file
  rollback_on_error: true  # Rollback if sync fails
```

**Interval options:**
- `30s` - 30 seconds
- `5m` - 5 minutes
- `1h` - 1 hour
- `daily` - Once per day

## Rollback

Revert to a previous configuration state.

### Rollback to Previous

```bash
# Rollback to last commit
heimdal rollback

# Rollback and apply
heimdal rollback --apply
```

### Rollback to Specific Commit

```bash
# Show commit history
heimdal history

# Output:
# abc123 - Update vimrc (2 hours ago)
# def456 - Add zsh plugins (1 day ago)
# ghi789 - Initial config (1 week ago)

# Rollback to specific commit
heimdal rollback abc123
```

### Rollback to Tag

```bash
# Create tag first
git tag -a v1.0 -m "Stable config"
git push --tags

# Rollback to tag
heimdal rollback v1.0
```

### View History

```bash
# Show last 10 commits
heimdal history

# Show last 20 commits
heimdal history 20

# Show detailed history
heimdal history --verbose
```

## Best Practices

### 1. Commit Often, Push Daily

```bash
# Make a change
vim .vimrc

# Commit immediately
heimdal commit -m "Update vim colorscheme"

# Push at end of day
heimdal push
```

### 2. Use Descriptive Commit Messages

```bash
# ❌ Bad
heimdal commit -m "update"
heimdal commit -m "changes"
heimdal commit -m "fix"

# ✅ Good
heimdal commit -m "Add Nord colorscheme to vim"
heimdal commit -m "Configure tmux mouse support"
heimdal commit -m "Fix zsh completion path"
```

### 3. Keep Secrets Out of Git

```yaml
# .gitignore
.env
.aws/credentials
.ssh/id_*
.gnupg/

# Secrets should use Heimdal's secret management
# Store: heimdal secret set api_key "..."
# Reference: {{ secrets.api_key }}
```

### 4. Use Branches for Experiments

```bash
# Experiment with new config
heimdal branch create experiment-starship
vim .config/starship.toml
heimdal commit -m "Try new prompt"
heimdal apply

# If good, merge
heimdal branch switch main
git merge experiment-starship

# If bad, delete
git branch -D experiment-starship
```

### 5. Tag Stable Configurations

```bash
# Create stable release
git tag -a v1.0 -m "Stable configuration"
git push --tags

# Later, rollback if needed
heimdal rollback v1.0
```

### 6. Pull Before Push

```bash
# Always pull first
heimdal pull

# Then push
heimdal push
```

### 7. Use Auto-Sync Wisely

```yaml
# Good for work machines (frequent changes)
sync:
  interval: "1h"
  auto_apply: true

# Good for servers (infrequent changes)
sync:
  interval: "daily"
  auto_apply: false  # Review before applying
```

## Remote Management

### List Remotes

```bash
# List remotes
heimdal remote list

# List with URLs
heimdal remote list -v
```

Output:
```
origin    git@github.com:user/dotfiles.git (fetch)
origin    git@github.com:user/dotfiles.git (push)
upstream  git@github.com:upstream/dotfiles.git (fetch)
```

### Add Remote

```bash
# Add new remote
heimdal remote add upstream git@github.com:upstream/dotfiles.git

# Interactive setup
heimdal remote setup
```

### Change Remote URL

```bash
# Update remote URL
heimdal remote set-url origin git@gitlab.com:user/dotfiles.git
```

### Remove Remote

```bash
# Remove remote
heimdal remote remove upstream
```

## Troubleshooting

### Merge Conflicts

**Problem:** "Merge conflict in .vimrc"

**Solution:**
```bash
# Open conflicted file
vim .vimrc

# Resolve conflicts (remove markers)
# <<<<<<< HEAD
# =======
# >>>>>>> remote

# Mark as resolved
git add .vimrc

# Continue operation
git rebase --continue
```

### Push Rejected

**Problem:** "Updates were rejected because the tip of your current branch is behind"

**Solution:**
```bash
# Pull first
heimdal pull

# Then push
heimdal push

# Or force push (dangerous!)
heimdal push --force
```

### Detached HEAD

**Problem:** "You are in 'detached HEAD' state"

**Solution:**
```bash
# Create branch from current state
git checkout -b recovery-branch

# Or return to main
git checkout main
```

### Out of Sync

**Problem:** Local and remote have diverged

**Solution:**
```bash
# Option 1: Rebase (cleaner history)
heimdal pull --rebase

# Option 2: Merge (preserves both)
heimdal pull

# Option 3: Reset to remote (lose local)
git fetch origin
git reset --hard origin/main
```

## Next Steps

- **[Quick Start](Quick-Start)** - Get started with Heimdal
- **[Dotfile Management](Dotfile-Management)** - Manage dotfiles
- **[Profile System](Profile-System)** - Multiple configurations
- **[Configuration](Configuration)** - Sync configuration reference

## Related Commands

```bash
# Sync operations
heimdal sync                     # Full sync (commit, pull, push)
heimdal pull                     # Pull from remote
heimdal push                     # Push to remote
heimdal commit -m "message"      # Commit changes

# Status and history
heimdal status                   # Show status
heimdal history                  # Show commit history

# Branch management
heimdal branch list              # List branches
heimdal branch create <name>     # Create branch
heimdal branch switch <name>     # Switch branch

# Rollback
heimdal rollback                 # Rollback to previous
heimdal rollback <commit>        # Rollback to specific commit

# Auto-sync
heimdal auto-sync enable 1h      # Enable auto-sync
heimdal auto-sync status         # Check status
heimdal auto-sync disable        # Disable

# Remote management
heimdal remote list              # List remotes
heimdal remote add <name> <url>  # Add remote
heimdal remote setup             # Interactive setup
```

## Examples

### Example 1: Daily Workflow

```bash
# Morning: Pull latest changes
heimdal pull
heimdal apply

# During day: Make changes
vim .vimrc
vim .zshrc

# Evening: Commit and push
heimdal commit -m "Update vim and zsh configs"
heimdal push
```

### Example 2: New Machine Setup

```bash
# Clone dotfiles
git clone git@github.com:user/dotfiles.git ~/dotfiles

# Apply configuration
cd ~/dotfiles
heimdal apply

# Set secrets (per-machine)
heimdal secret set github_token "ghp_..."
heimdal secret set api_key "sk-..."

# Re-apply to use secrets
heimdal apply
```

### Example 3: Multi-Machine Sync

```bash
# Machine A: Make changes
vim ~/.vimrc
heimdal sync -m "Update vimrc colorscheme"

# Machine B: Sync changes (auto)
# (with auto-sync enabled, changes pull automatically)

# Or manually
heimdal sync
```
