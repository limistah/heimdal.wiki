# Dotfile Management

Heimdal manages your dotfiles using symbolic links. Files live in your dotfiles repository and are symlinked to their expected locations in your home directory.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Configuring Dotfiles](#configuring-dotfiles)
- [Conflict Resolution](#conflict-resolution)
- [Ignore Patterns](#ignore-patterns)
- [Conditional Dotfiles](#conditional-dotfiles)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

Dotfiles are configuration files (typically prefixed with `.`) that customize your environment. Heimdal:

- Centralizes all dotfiles in one repository
- Symlinks them to their expected locations in `~`
- Detects and handles conflicts safely
- Supports conditional application by OS, hostname, or profile

## How It Works

Heimdal creates symbolic links from files in your dotfiles repository to their expected home directory locations:

```
~/.dotfiles/.vimrc   →   ~/.vimrc    (symlink)
~/.dotfiles/.zshrc   →   ~/.zshrc    (symlink)
~/.dotfiles/.config/nvim   →   ~/.config/nvim   (symlink)
```

Changes you make in `~/.dotfiles/` are immediately visible at the symlink targets, since they point to the same file.

## Configuring Dotfiles

### Shorthand Syntax

List dotfiles as plain strings in your profile. Each string is a path relative to the dotfiles directory and is symlinked to the same path under `~`:

```yaml
profiles:
  default:
    dotfiles:
      - .vimrc            # creates ~/.vimrc -> <dotfiles>/.vimrc
      - .zshrc            # creates ~/.zshrc -> <dotfiles>/.zshrc
      - .config/nvim      # creates ~/.config/nvim -> <dotfiles>/.config/nvim
```

### Explicit Mapping

Use a `source`/`target` object to specify a custom destination:

```yaml
profiles:
  default:
    dotfiles:
      - source: .config/nvim
        target: ~/.config/nvim
```

### GNU Stow Fallback

If the `dotfiles:` list is **empty or omitted**, Heimdal falls back to a GNU Stow-style depth-1 walk: every top-level file and directory in the dotfiles repository (excluding `heimdal.yaml` and `.git`) is symlinked into `~`.

This means a repository that previously worked with GNU Stow will work with Heimdal out of the box.

## Conflict Resolution

A conflict occurs when a file already exists at a symlink target.

**Default behavior:** Heimdal exits with an error and reports the conflict.

**Resolution flags:**

| Flag | Behavior |
|------|----------|
| `--force` | Overwrite the existing file with the symlink |
| `--backup` | Move the existing file to a backup location, then create the symlink |

```bash
# Preview what would conflict
heimdal apply --dry-run

# Backup conflicting files and proceed
heimdal apply --backup

# Overwrite conflicting files
heimdal apply --force
```

**Backup location:** Backups are placed alongside the original file with a timestamp suffix, e.g., `~/.vimrc.backup.20260330-120000`.

## Ignore Patterns

Tell Heimdal which files to skip when symlinking. Supports glob patterns:

```yaml
profiles:
  default:
    ignore: [".DS_Store", "*.md", "*.swp"]
```

These patterns apply during the GNU Stow-style fallback walk and can also filter files during explicit dotfile application.

## Conditional Dotfiles

Use `when` conditions to apply a dotfile entry only on specific machines:

```yaml
profiles:
  default:
    dotfiles:
      - .vimrc
      - .zshrc

      # Only on macOS or Linux
      - source: .config/nvim
        target: ~/.config/nvim
        when:
          os: [macos, linux]

      # Only on machines whose hostname starts with "dev-"
      - source: .ssh/config.work
        target: ~/.ssh/config
        when:
          hostname: "dev-*"

      # Only when the active profile is "default" or "work"
      - source: .gitconfig.work
        target: ~/.gitconfig
        when:
          profile: [default, work]
```

### `when` Condition Fields

| Field | Type | Description |
|-------|------|-------------|
| `os` | string[] | `macos` or `linux` |
| `hostname` | string | Glob pattern matched against machine hostname |
| `profile` | string[] | Active profile must be one of these names |

All specified conditions must be true for the dotfile to be applied. Omitting a field means "match always" for that dimension.

## Best Practices

### Keep Secrets Out of Dotfiles

Never commit secrets to your dotfiles repository. Use Heimdal's secret management instead:

```yaml
# In heimdal.yaml — good patterns to ignore
profiles:
  default:
    ignore:
      - ".ssh/id_*"
      - ".gnupg/"
      - ".aws/credentials"
      - ".env"
```

Use templates with `{{ secrets.NAME }}` references for files that need secret values. See [Secret Management](Secret-Management) and [Template System](Template-System).

### Preview Before Applying

Always run a dry-run first when making changes:

```bash
heimdal apply --dry-run
```

### Organize Your Dotfiles Directory

A clean structure makes the stow-fallback mode predictable:

```
~/.dotfiles/
├── heimdal.yaml
├── .bashrc
├── .zshrc
├── .vimrc
└── .config/
    ├── nvim/
    └── tmux/
```

### Use `--backup` on New Machines

On a fresh machine where you already have default dotfiles, `--backup` prevents data loss:

```bash
heimdal apply --backup
```

## Troubleshooting

### File already exists at target

**Error:** Heimdal exits with a conflict error for `~/.vimrc`

**Fix:**
```bash
# Option 1: back up and proceed
heimdal apply --backup

# Option 2: manually remove the file then apply
rm ~/.vimrc
heimdal apply
```

### Broken symlinks

**Problem:** A symlink points to a file that no longer exists (e.g., dotfiles directory was moved).

**Fix:**
```bash
# Find broken symlinks in home
find ~ -maxdepth 2 -type l ! -exec test -e {} \; -print

# Remove broken ones
find ~ -maxdepth 2 -type l ! -exec test -e {} \; -delete

# Reapply
heimdal apply
```

### Permission denied creating symlink

**Fix:**
```bash
# Check that the target directory is writable
ls -la ~/

# Fix permissions if needed
chmod 755 ~/
```

### Expected stow-style fallback isn't happening

Make sure your `dotfiles:` key is either omitted or set to an empty list:

```yaml
profiles:
  default:
    dotfiles: []   # empty list triggers stow-style fallback
```

## Common Commands

```bash
# Apply dotfiles (create symlinks)
heimdal apply

# Preview without modifying anything
heimdal apply --dry-run

# Back up conflicts and apply
heimdal apply --backup

# Force-overwrite conflicts
heimdal apply --force

# Only manage dotfiles/symlinks, skip packages
heimdal apply --dotfiles-only

# Check status
heimdal status

# View changes in the repository
heimdal diff

# Roll back
heimdal rollback
```

## Next Steps

- [Profile System](Profile-System) - Manage multiple machine configurations
- [Template System](Template-System) - Generate files with variables
- [Secret Management](Secret-Management) - Store secrets securely
- [Configuration](Configuration) - Full configuration reference
