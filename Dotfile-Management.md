# Dotfile Management

Heimdal manages your dotfiles using intelligent symlinking with GNU Stow compatibility.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Directory Structure](#directory-structure)
- [Symlinking Strategies](#symlinking-strategies)
- [Using .stowrc](#using-stowrc)
- [Explicit File Mappings](#explicit-file-mappings)
- [Conflict Resolution](#conflict-resolution)
- [Ignore Patterns](#ignore-patterns)
- [Backup Management](#backup-management)
- [Best Practices](#best-practices)

## Overview

Dotfiles are configuration files (typically starting with `.`) that customize your development environment. Heimdal helps you:

- **Centralize** all dotfiles in one repository
- **Symlink** them to their proper locations
- **Sync** changes across multiple machines
- **Version control** your configurations
- **Avoid conflicts** with intelligent detection

## How It Works

Heimdal uses symbolic links (symlinks) to connect files in your dotfiles repository to their expected locations in your home directory:

```
┌─────────────────────────────────────────────────────────┐
│              Dotfiles Repository Structure               │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ~/.dotfiles/                                             │
│  ├── .bashrc           ──┐                              │
│  ├── .zshrc            ──┼──> Heimdal creates symlinks  │
│  ├── .vimrc            ──┘                              │
│  ├── .config/                                            │
│  │   ├── nvim/                                           │
│  │   └── tmux/                                           │
│  └── heimdal.yaml                                        │
│                                                          │
└─────────────────────────────────────────────────────────┘
                        │
                        │ Symlinks
                        ▼
┌─────────────────────────────────────────────────────────┐
│                  Home Directory (~/)                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ~/                                                      │
│  ├── .bashrc      ──> ~/.dotfiles/.bashrc                │
│  ├── .zshrc       ──> ~/.dotfiles/.zshrc                 │
│  ├── .vimrc       ──> ~/.dotfiles/.vimrc                 │
│  └── .config/                                            │
│      ├── nvim/    ──> ~/.dotfiles/.config/nvim/          │
│      └── tmux/    ──> ~/.dotfiles/.config/tmux/          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**Benefits:**
- Changes to dotfiles are immediately reflected
- Easy to version control (one repository)
- No file duplication
- Simple rollback with Git

## Directory Structure

### Recommended Layout

```
~/.dotfiles/                    # Your dotfiles repository
├── heimdal.yaml              # Heimdal configuration
├── .stowrc                   # Stow configuration (optional)
├── README.md                 # Documentation
│
├── .bashrc                   # Shell configs
├── .zshrc
├── .profile
│
├── .config/                  # XDG config directory
│   ├── nvim/                # Neovim config
│   ├── tmux/                # tmux config
│   ├── git/                 # Git config
│   └── starship.toml        # Starship prompt
│
├── .local/                   # Local binaries and data
│   └── bin/                 # Custom scripts
│
└── .ssh/                     # SSH configs (optional)
    └── config
```

### XDG Base Directory Compliance

Heimdal follows the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html):

```bash
~/.config/        # User configuration ($XDG_CONFIG_HOME)
~/.local/share/   # User data ($XDG_DATA_HOME)
~/.local/state/   # User state ($XDG_STATE_HOME)
~/.cache/         # User cache ($XDG_CACHE_HOME)
```

## Symlinking Strategies

Heimdal supports two symlinking strategies:

### 1. Auto-Symlink All (Recommended)

Symlink all files/directories in your dotfiles repository:

```yaml
profiles:
  default:
    dotfiles:
      use_stowrc: true      # Use .stowrc for configuration
      symlink_all: true     # Symlink everything (default)
```

**When to use:**
- Simple dotfiles structure
- You want everything synced
- GNU Stow compatibility

### 2. Explicit File Mappings

Manually specify which files to symlink:

```yaml
profiles:
  default:
    dotfiles:
      symlink_all: false
      files:
        - source: ".bashrc"
          target: "~/.bashrc"
        - source: ".config/nvim"
          target: "~/.config/nvim"
```

**When to use:**
- Complex directory structure
- Only specific files should be synced
- Fine-grained control needed

## Using .stowrc

Heimdal is compatible with [GNU Stow](https://www.gnu.org/software/stow/), a popular dotfile manager.

### What is .stowrc?

`.stowrc` is a configuration file that tells Heimdal how to symlink your dotfiles. It's placed in your dotfiles repository root.

### Example .stowrc

```bash
# Target directory for symlinks (usually $HOME)
--target=$HOME

# Enable dotfile mode (files starting with dot- become .)
--dotfiles

# Don't fold directories (create individual symlinks for files)
--no-folding

# Ignore patterns
--ignore=\.git
--ignore=\.gitignore
--ignore=README\.md
--ignore=\.DS_Store
--ignore=heimdal\.yaml
--ignore=\.stowrc
```

### Enable .stowrc in Configuration

```yaml
heimdal:
  version: "1.0"
  stow_compat: true          # Enable Stow compatibility globally

profiles:
  default:
    dotfiles:
      use_stowrc: true       # Use .stowrc for this profile
```

### .stowrc Options

| Option | Description | Example |
|--------|-------------|---------|
| `--target=PATH` | Symlink destination directory | `--target=$HOME` |
| `--dotfiles` | Enable dotfile renaming mode | `--dotfiles` |
| `--no-folding` | Create symlinks for individual files | `--no-folding` |
| `--ignore=PATTERN` | Ignore files matching pattern | `--ignore=\.git` |
| `--adopt` | Move existing files into dotfiles dir | `--adopt` |

See [GNU Stow documentation](https://www.gnu.org/software/stow/manual/stow.html) for all options.

## Explicit File Mappings

For more control, specify exact source-to-target mappings.

### Basic Mapping

```yaml
profiles:
  default:
    dotfiles:
      symlink_all: false
      files:
        - source: ".bashrc"
          target: "~/.bashrc"
        
        - source: ".zshrc"
          target: "~/.zshrc"
```

### Directory Mapping

```yaml
profiles:
  default:
    dotfiles:
      files:
        # Symlink entire directory
        - source: ".config/nvim"
          target: "~/.config/nvim"
        
        # Individual files within directory
        - source: ".config/git/config"
          target: "~/.config/git/config"
```

### Relative Paths

Source paths are relative to your dotfiles directory:

```yaml
# If dotfiles are in ~/.dotfiles/
profiles:
  default:
    dotfiles:
      files:
        # ~/.dotfiles/.vimrc -> ~/.vimrc
        - source: ".vimrc"
          target: "~/.vimrc"
        
        # ~/.dotfiles/config/tmux.conf -> ~/.config/tmux/tmux.conf
        - source: "config/tmux.conf"
          target: "~/.config/tmux/tmux.conf"
```

## Conflict Resolution

Heimdal detects conflicts when a file/directory already exists at the target location.

### Conflict Strategies

1. **Prompt (Default)** - Ask user what to do
2. **Backup** - Backup existing file, create symlink
3. **Overwrite** - Replace existing file with symlink
4. **Skip** - Don't create symlink

### Interactive Resolution

When a conflict is detected, Heimdal prompts:

```
⚠  Conflict detected: ~/.bashrc

  Existing file: ~/.bashrc (1.2 KB)
  New symlink to: ~/.dotfiles/.bashrc

  1. Backup existing file and create symlink
  2. Overwrite existing file
  3. Skip this file
  4. View diff

Choose [1-4]:
```

### Force Strategy via CLI

```bash
# Backup all conflicts
heimdal apply --force backup

# Overwrite all conflicts
heimdal apply --force overwrite

# Skip all conflicts
heimdal apply --force skip
```

### Dry-Run Mode

Preview changes without modifying files:

```bash
heimdal apply --dry-run
```

Output:
```
[DRY RUN] Would create symlink: ~/.bashrc -> ~/.dotfiles/.bashrc
[DRY RUN] Would backup: ~/.zshrc -> ~/.heimdal/backups/.zshrc.backup
[DRY RUN] Would skip: ~/.vimrc (user chose skip)
```

## Ignore Patterns

Tell Heimdal which files to skip when symlinking.

### Global Ignore

Applies to all profiles:

```yaml
heimdal:
  version: "1.0"

# Global ignore patterns
ignore:
  - .git
  - .gitignore
  - heimdal.yaml
  - .stowrc
  - "*.md"
  - LICENSE
  - .DS_Store
```

### Profile-Specific Ignore

Override per profile:

```yaml
profiles:
  default:
    dotfiles:
      use_stowrc: true
      ignore:
        - "*.swp"        # Vim swap files
        - "*.swo"
        - "*.tmp"
        - ".backup"
```

### Pattern Syntax

Supports glob patterns:

```yaml
ignore:
  - "*.md"              # All markdown files
  - ".*.swp"            # Vim swap files
  - "*.backup"          # Backup files
  - "node_modules/"     # Directories
  - ".DS_Store"         # macOS metadata
```

### Priority

Ignore patterns are evaluated in order:

1. `.stowrc` patterns (if using Stow mode)
2. Profile-specific ignore patterns
3. Global ignore patterns

## Backup Management

Heimdal automatically backs up conflicting files.

### Backup Location

Default backup directory: `~/.heimdal/backups/`

```
~/.heimdal/backups/
├── .bashrc.backup.20260207-120000
├── .zshrc.backup.20260207-120100
└── .vimrc.backup.20260207-120200
```

### Backup Naming

Format: `<filename>.backup.<timestamp>`

Example: `.bashrc.backup.20260207-120000`

### Restore from Backup

```bash
# List backups
ls -la ~/.heimdal/backups/

# Restore manually
cp ~/.heimdal/backups/.bashrc.backup.20260207-120000 ~/.bashrc

# Or use Heimdal rollback
heimdal rollback
```

### Cleanup Old Backups

```bash
# Remove backups older than 30 days
find ~/.heimdal/backups/ -type f -mtime +30 -delete

# Remove all backups
rm -rf ~/.heimdal/backups/
```

## Best Practices

### 1. Use Version Control

Always track your dotfiles with Git:

```bash
cd ~/.dotfiles
git init
git add .
git commit -m "Initial dotfiles"
git remote add origin git@github.com:user/dotfiles.git
git push -u origin main
```

### 2. Keep Secrets Out

Never commit secrets to your dotfiles repository:

```yaml
# Use Heimdal's secret management instead
ignore:
  - ".ssh/id_*"           # Private keys
  - ".gnupg/"             # GPG keys
  - ".aws/credentials"    # AWS credentials
  - ".env"                # Environment secrets
```

Store secrets with Heimdal:
```bash
heimdal secret set GITHUB_TOKEN "your-token"
```

See [Secret Management](Secret-Management) for details.

### 3. Use .stowrc for Simplicity

For most users, `.stowrc` provides the best balance of simplicity and control:

```bash
# .stowrc
--target=$HOME
--dotfiles
--no-folding
--ignore=\.git
--ignore=README\.md
--ignore=heimdal\.yaml
```

### 4. Test with Dry-Run

Always preview changes before applying:

```bash
heimdal apply --dry-run
```

### 5. Organize by Purpose

Group related configs:

```
~/.dotfiles/
├── shell/           # Shell configs
│   ├── .bashrc
│   └── .zshrc
├── editors/         # Editor configs
│   ├── .vimrc
│   └── nvim/
└── terminals/       # Terminal configs
    └── .config/alacritty/
```

### 6. Document Your Setup

Add a README to your dotfiles:

```markdown
# My Dotfiles

## Installation

\`\`\`bash
heimdal wizard
\`\`\`

## Structure

- `shell/` - Shell configurations
- `editors/` - Vim, Neovim configs
- `terminals/` - Terminal emulator configs
```

## Common Commands

```bash
# Apply dotfiles (create symlinks)
heimdal apply

# Dry-run (preview)
heimdal apply --dry-run

# Force backup conflicts
heimdal apply --force backup

# Check symlink status
heimdal status

# View what changed
heimdal diff

# Rollback changes
heimdal rollback
```

## Troubleshooting

### Symlink Already Exists

**Problem:** "Target already exists and is not a symlink"

**Solution:**
```bash
# Option 1: Use backup strategy
heimdal apply --force backup

# Option 2: Manually backup and retry
cp ~/.bashrc ~/.bashrc.backup
heimdal apply
```

### Permission Denied

**Problem:** "Permission denied when creating symlink"

**Solution:**
```bash
# Check target directory permissions
ls -la ~/

# Fix permissions
chmod 755 ~/
```

### Broken Symlinks

**Problem:** Symlink points to non-existent file

**Solution:**
```bash
# Check for broken symlinks
heimdal status

# Remove broken symlinks
find ~ -maxdepth 1 -type l ! -exec test -e {} \; -delete

# Reapply
heimdal apply
```

### .stowrc Not Found

**Problem:** "use_stowrc=true but .stowrc not found"

**Solution:**
```bash
# Create .stowrc in dotfiles directory
cd ~/.dotfiles
cat > .stowrc << 'EOF'
--target=$HOME
--dotfiles
--no-folding
--ignore=\.git
EOF

heimdal apply
```

## Next Steps

- **[Profile System](Profile-System)** - Manage multiple machine configurations
- **[Git Sync](Git-Sync)** - Sync dotfiles across machines
- **[Secret Management](Secret-Management)** - Store secrets securely
- **[Configuration](Configuration)** - Full configuration reference

## Related Commands

```bash
# View symlink status
heimdal status

# Show differences
heimdal diff

# Apply changes
heimdal apply

# Rollback
heimdal rollback

# Commit dotfile changes
heimdal commit -m "Update vim config"

# Sync to remote
heimdal sync
```

## Examples

### Example 1: Simple Setup with .stowrc

**Directory structure:**
```
~/.dotfiles/
├── heimdal.yaml
├── .stowrc
├── .bashrc
├── .zshrc
└── .config/
    └── nvim/
```

**heimdal.yaml:**
```yaml
heimdal:
  version: "1.0"
  stow_compat: true

profiles:
  default:
    dotfiles:
      use_stowrc: true
```

**.stowrc:**
```
--target=$HOME
--dotfiles
--no-folding
```

### Example 2: Explicit Mappings

**heimdal.yaml:**
```yaml
profiles:
  default:
    dotfiles:
      symlink_all: false
      files:
        - source: "shell/.bashrc"
          target: "~/.bashrc"
        - source: "shell/.zshrc"
          target: "~/.zshrc"
        - source: "vim/.vimrc"
          target: "~/.vimrc"
        - source: "config/nvim"
          target: "~/.config/nvim"
```

### Example 3: Multi-Profile with Different Dotfiles

**heimdal.yaml:**
```yaml
profiles:
  work:
    dotfiles:
      use_stowrc: true
      ignore:
        - "personal/*"    # Skip personal configs at work
  
  personal:
    dotfiles:
      use_stowrc: true
      ignore:
        - "work/*"        # Skip work configs at home
```
