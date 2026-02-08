# Git Sync

Keep your dotfiles synchronized across multiple machines using Git with Heimdal.

> **v2.0.0 Update:** Heimdal focuses on dotfiles-specific workflows. Use native Git commands (`git push`, `git pull`, `git branch`, `git remote`) for version control operations. Heimdal provides:
> - `heimdal commit` - Smart commits with auto-generated messages
> - `heimdal sync` - Pull from remote + apply configs in one command
> - `heimdal status` - Dotfiles-aware status checking
> - `heimdal rollback` - Easy rollback to previous configurations

## Table of Contents

- [Overview](#overview)
- [Setup](#setup)
- [Heimdal Commands](#heimdal-commands)
- [Git Operations](#git-operations)
- [Sync Workflow](#sync-workflow)
- [Conflict Resolution](#conflict-resolution)
- [Auto-Sync](#auto-sync)
- [Rollback](#rollback)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Examples](#examples)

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
│  │  ~/.dotfiles │            │  ~/.dotfiles │            │
│  └──────┬──────┘            └──────┬──────┘            │
│         │                           │                   │
│         │ git push                  │ git pull          │
│         ▼                           ▼                   │
│  ┌──────────────────────────────────────────┐          │
│  │     GitHub / GitLab / Gitea             │          │
│  │     git@github.com:user/dotfiles        │          │
│  └──────────────────────────────────────────┘          │
│         ▲                           │                   │
│         │ git pull                  │ git push          │
│         │                           │                   │
│  ┌──────┴──────┐            ┌──────┴──────┐            │
│  │  Dotfiles   │            │  Dotfiles   │            │
│  │  ~/.dotfiles │            │  ~/.dotfiles │            │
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
cd ~/.dotfiles
git init
git add .
git commit -m "Initial dotfiles commit"
```

**2. Add remote:**

```bash
# GitHub, GitLab, or any Git hosting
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
git clone git@github.com:yourusername/dotfiles.git ~/.dotfiles

# Run Heimdal wizard
cd ~/.dotfiles
heimdal wizard

# Or apply directly
heimdal apply
```

## Heimdal Commands

These are dotfiles-specific commands provided by Heimdal.

### Check Status

See what has changed:

```bash
heimdal status
```

Output:
```
Repository: ~/.dotfiles
Branch: main
Status: Clean / Modified files: 3

Modified:
  M .vimrc
  M .zshrc

Untracked:
  ?? new-script.sh
```

### Commit Changes

Save your changes with auto-generated or custom messages:

```bash
# Commit with auto-generated message (v2.0.0 default)
heimdal commit

# Commit with custom message
heimdal commit -m "Update vim configuration"

# Commit specific files
heimdal commit -m "Update zsh config" .zshrc

# Commit and push
heimdal commit -m "Update configs" --push
```

The commit command:
- Auto-stages changed files
- Creates commit with message (auto-generated or custom)
- Shows summary of changes
- Optionally pushes to remote with `--push`

### Sync (Pull + Apply)

**The key Heimdal workflow command** - pulls from remote and applies configs in one step:

```bash
# Sync: pull from remote + apply configs
heimdal sync

# Sync with commit message (commits local changes first)
heimdal sync -m "Update shell configs"
```

This command:
1. Commits any local changes (if message provided)
2. Pulls from remote using Git
3. Resolves conflicts (if any)
4. Applies configuration with `heimdal apply`

## Git Operations

> **v2.0.0+:** Use native Git commands for push, pull, branch, and remote operations.

### Push & Pull

Use standard Git commands:

```bash
# Push to remote
git push

# Push specific branch
git push origin main

# Pull from remote
git pull

# Pull with rebase
git pull --rebase
```

### Branch Management

Use native Git for branches:

```bash
# List branches
git branch
git branch -a                    # Include remote branches

# Create branch
git branch feature-nvim
git checkout -b feature-nvim     # Create and switch

# Switch branches
git checkout main
git switch main                  # Modern Git syntax

# Merge branches
git merge feature-nvim

# Delete branch
git branch -d feature-nvim
```

**Example: Experiment Safely**

```bash
# Create experiment branch
git checkout -b experiment-starship

# Make changes
vim .config/starship.toml
heimdal commit -m "Try new prompt"
heimdal apply

# If good, merge to main
git checkout main
git merge experiment-starship
git push

# If bad, delete branch
git branch -D experiment-starship
git checkout main
```

### Remote Management

Use native Git for remotes:

```bash
# List remotes
git remote -v

# Add remote
git remote add upstream git@github.com:upstream/dotfiles.git

# Change remote URL
git remote set-url origin git@gitlab.com:user/dotfiles.git

# Remove remote
git remote remove upstream
```

## Sync Workflow

### Manual Sync

Sync changes between machines manually:

```bash
# On Machine A: Make changes and push
vim ~/.vimrc
heimdal commit -m "Update vimrc"
git push

# On Machine B: Pull and apply changes
heimdal sync
```

### One-Command Sync (Recommended)

```bash
# The easiest way: pull + apply in one command
heimdal sync
```

## Conflict Resolution

### Detecting Conflicts

When you run `heimdal sync` or `git pull`, conflicts may occur:

```bash
git pull
```

Output:
```
Auto-merging .vimrc
CONFLICT (content): Merge conflict in .vimrc
```

### Resolution Strategies

**Manual Merge:**

```bash
# Pull (stops on conflict)
git pull

# Edit conflicted file
vim .vimrc

# Look for conflict markers:
# <<<<<<< HEAD
# Your local changes
# =======
# Remote changes
# >>>>>>> origin/main

# After resolving, mark as resolved
git add .vimrc

# Complete the merge
git commit

# Apply the changes
heimdal apply
```

**Keep Local Changes:**

```bash
# During merge, choose local version
git checkout --ours .vimrc
git add .vimrc
git commit
```

**Keep Remote Changes:**

```bash
# During merge, choose remote version
git checkout --theirs .vimrc
git add .vimrc
git commit
```

### Conflict Strategy Configuration

Configure default behavior in `heimdal.yaml`:

```yaml
sync:
  enabled: true
  conflict_strategy: "prompt"  # Options: prompt, local, remote
```

Options:
- `prompt` - Ask user (default)
- `local` - Always keep local changes
- `remote` - Always keep remote changes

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
git push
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
git checkout -b experiment-theme
vim .vimrc
heimdal commit -m "Try new theme"
heimdal apply

# If good, merge
git checkout main
git merge experiment-theme
git push

# If bad, delete
git branch -D experiment-theme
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
git pull

# Then push
git push

# Or use sync
heimdal sync -m "My changes"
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

## Troubleshooting

### Merge Conflicts

**Problem:** "Merge conflict in .vimrc"

**Solution:**
```bash
# Edit conflicted file
vim .vimrc

# Resolve conflicts (remove markers)
# <<<<<<< HEAD
# =======
# >>>>>>> remote

# Mark as resolved
git add .vimrc

# Complete merge
git commit
```

### Push Rejected

**Problem:** "Updates were rejected because the tip of your current branch is behind"

**Solution:**
```bash
# Pull first
git pull

# Then push
git push

# Or force push (dangerous!)
git push --force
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
git pull --rebase

# Option 2: Merge (preserves both)
git pull

# Option 3: Reset to remote (lose local)
git fetch origin
git reset --hard origin/main
```

## Examples

### Example 1: Daily Workflow

```bash
# Morning: Pull and apply latest changes
heimdal sync

# During day: Make changes
vim .vimrc
vim .zshrc

# Evening: Commit and push
heimdal commit -m "Update vim and zsh configs"
git push
```

### Example 2: New Machine Setup

```bash
# Clone dotfiles
git clone git@github.com:user/dotfiles.git ~/.dotfiles

# Apply configuration
cd ~/.dotfiles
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

### Example 4: Experiment with Branches

```bash
# Create experiment branch
git checkout -b try-new-shell

# Make changes
vim .zshrc
heimdal commit -m "Switch to zsh with oh-my-zsh"
heimdal apply

# Test for a few days...

# If good, merge and push
git checkout main
git merge try-new-shell
git push

# Clean up
git branch -d try-new-shell
```

## Related Commands

```bash
# Heimdal-specific commands
heimdal sync                     # Pull + apply in one command
heimdal commit -m "message"      # Commit with auto-stage
heimdal status                   # Show dotfiles status
heimdal history                  # Show commit history
heimdal rollback                 # Rollback to previous
heimdal auto-sync enable 1h      # Enable auto-sync

# Use native Git for these
git push                         # Push to remote
git pull                         # Pull from remote
git branch                       # List/manage branches
git remote -v                    # List remotes
```

## Next Steps

- **[Quick Start](Quick-Start)** - Get started with Heimdal
- **[Dotfile Management](Dotfile-Management)** - Manage dotfiles
- **[Profile System](Profile-System)** - Multiple configurations
- **[Configuration](Configuration)** - Sync configuration reference
