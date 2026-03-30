# Configuration Reference

Complete reference for `heimdal.yaml` configuration file.

## Table of Contents

- [File Location](#file-location)
- [Basic Structure](#basic-structure)
- [Root Configuration](#root-configuration)
- [Profiles](#profiles)
- [Packages Configuration](#packages-configuration)
- [Dotfiles Configuration](#dotfiles-configuration)
- [Hooks](#hooks)
- [Sync Configuration](#sync-configuration)
- [Validation](#validation)

## File Location

Heimdal looks for `heimdal.yaml` in these locations (in order):

1. Current directory: `./heimdal.yaml`
2. Home directory: `~/.config/heimdal/heimdal.yaml`
3. XDG config directory: `$XDG_CONFIG_HOME/heimdal/heimdal.yaml`

You can override this with the `--config` flag:

```bash
heimdal apply --config /path/to/config.yaml
```

## Basic Structure

Minimal configuration example:

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:yourusername/dotfiles.git"  # optional

profiles:
  default:
    packages:
      homebrew: [git, vim]
    dotfiles:
      - .vimrc
      - .zshrc
```

## Root Configuration

### `heimdal` Section

Global settings for Heimdal behavior:

```yaml
heimdal:
  version: "1"              # Config schema version (required)
  repo: "git@github..."     # Git repository URL (optional, required for sync)
```

**Fields:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `version` | string | Yes | - | Configuration schema version (currently "1") |
| `repo` | string | No | - | Git repository URL (required for sync features) |

### Global Ignore Patterns

Patterns to ignore across all profiles:

```yaml
ignore:
  - .git
  - .gitignore
  - heimdal.yaml
  - .stowrc
  - "*.md"
  - LICENSE
  - .DS_Store
  - "*.swp"
```

**Usage:**
- Supports glob patterns
- Applied before profile-specific ignore patterns
- Useful for version control and temporary files

## Profiles

Profiles let you define different configurations for different machines or environments.

### Basic Profile

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim, tmux]
      apt: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
    hooks:
      pre_apply: []
      post_apply: ["echo done"]
```

### Profile Inheritance

Profiles can extend other profiles using `extends`. When a child extends a parent:
- `dotfiles`, `packages`, `templates`, and `ignore` are **unioned** (merged)
- `hooks` are **replaced** by the child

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

  # Work profile extends default
  work:
    extends: default
    packages:
      homebrew: [slack, zoom]
```

### Profile-Specific Ignore

```yaml
profiles:
  myprofile:
    ignore:
      - "*.swp"
      - "*.swo"
      - "*.tmp"
```

### Activating Profiles

```bash
# Apply specific profile
heimdal apply --profile work

# Switch default profile
heimdal profile switch work
```

## Packages Configuration

Packages are listed under each profile's `packages:` section, organized by package manager. There is no external package database — the YAML lists are the source of truth.

### Per-Manager Package Lists

Each package manager has its own list. There is no cross-platform name mapping; you specify packages for each manager independently:

```yaml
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

**Supported package manager keys:**

| Key | Package Manager | Platform |
|-----|----------------|----------|
| `homebrew` | Homebrew formulae | macOS |
| `homebrew_casks` | Homebrew casks | macOS |
| `apt` | APT | Debian/Ubuntu |
| `dnf` | DNF/YUM | Fedora/RHEL/CentOS |
| `pacman` | Pacman | Arch/Manjaro |
| `apk` | APK | Alpine Linux |

Heimdal only installs from the package manager(s) native to the current OS. Keys for other platforms are ignored.

### Profile-Specific Packages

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

## Dotfiles Configuration

### Shorthand Syntax

A plain string is treated as a path relative to the dotfiles directory, symlinked to the same path under `~`:

```yaml
profiles:
  default:
    dotfiles:
      - .vimrc            # ~/.vimrc
      - .zshrc            # ~/.zshrc
      - .config/nvim      # ~/.config/nvim
```

### Explicit Mapping

Use a `source`/`target` object for custom destinations or conditional application:

```yaml
profiles:
  default:
    dotfiles:
      - source: .config/nvim
        target: ~/.config/nvim
        when:
          os: [macos, linux]
          hostname: "dev-*"
          profile: [default]
```

**`when` condition fields:**

| Field | Type | Description |
|-------|------|-------------|
| `os` | string[] | Apply only on these OS values: `macos`, `linux` |
| `hostname` | string | Glob pattern to match hostname |
| `profile` | string[] | Apply only when one of these profiles is active |

## Hooks

Run commands before or after operations. Hook lists are **replaced** (not merged) when a child profile extends a parent.

### Hook Types

```yaml
profiles:
  default:
    hooks:
      pre_apply: []
      post_apply: ["echo done"]
      pre_sync: []
      post_sync: []
```

**Hook Types:**

| Key | When it runs |
|-----|-------------|
| `pre_apply` | Before applying the profile |
| `post_apply` | After applying the profile |
| `pre_sync` | Before syncing |
| `post_sync` | After syncing |

### Simple Hooks

```yaml
hooks:
  post_apply:
    - "brew cleanup"
    - "echo 'Configuration applied!'"
```

## Templates Configuration

Templates render files with variable substitution:

```yaml
profiles:
  default:
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "My Name"
          email: "me@example.com"
```

## Sync Configuration

Configure Git synchronization behavior.

```yaml
sync:
  enabled: true               # Enable sync feature
  interval: "1h"              # Auto-sync interval
  auto_apply: true            # Auto-apply after sync
  notify:
    desktop: true             # Desktop notifications
    log: true                 # Log notifications
  rollback_on_error: true     # Rollback if sync fails
```

**Fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Git sync |
| `interval` | string | `"1h"` | Auto-sync interval (e.g., "30m", "2h") |
| `auto_apply` | boolean | `false` | Apply changes after sync |
| `notify.desktop` | boolean | `false` | Desktop notifications |
| `notify.log` | boolean | `true` | Log notifications |
| `rollback_on_error` | boolean | `true` | Rollback on failure |

**Interval Format:**
- `"30s"` - 30 seconds
- `"5m"` - 5 minutes
- `"1h"` - 1 hour
- `"24h"` - 24 hours

See [Git Sync](Git-Sync) for sync workflows.

## Validation

### Validate Configuration

```bash
# Validate config file
heimdal validate

# Validate specific file
heimdal validate --config custom.yaml

# Dry-run to see what would be applied
heimdal apply --dry-run
```

### Common Validation Errors

**Missing Required Fields:**
```yaml
# ❌ Missing version
heimdal:
  repo: "..."

# ✅ Correct
heimdal:
  version: "1"
  repo: "..."
```

**Invalid Profile Reference:**
```yaml
profiles:
  work:
    extends: nonexistent  # ❌ Profile doesn't exist
```

### Schema Validation

Heimdal validates configuration against the schema:

- ✅ Required fields present
- ✅ Correct data types
- ✅ Valid profile references
- ✅ Valid hook syntax
- ✅ Valid ignore patterns

## Examples

### Minimal Configuration

```yaml
heimdal:
  version: "1"

profiles:
  default:
    packages:
      homebrew: [git, vim]
    dotfiles:
      - .vimrc
      - .zshrc
```

### Multi-Platform Configuration

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:yourusername/dotfiles.git"

profiles:
  default:
    packages:
      homebrew: [git, vim, tmux, neovim]
      apt: [git, vim, tmux, neovim, build-essential]
      dnf: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
      - .tmux.conf
    hooks:
      post_apply:
        - "echo 'Applied on $(hostname)'"
```

### Full-Featured Configuration

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:yourusername/dotfiles.git"

profiles:
  default:
    packages:
      homebrew: [git, vim, ripgrep, fzf]
      homebrew_casks: [iterm2]
      apt: [git, vim, ripgrep, fzf]
    dotfiles:
      - .vimrc
      - .zshrc
      - source: .config/nvim
        target: ~/.config/nvim
        when:
          os: [macos, linux]
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "My Name"
          email: "me@example.com"
    hooks:
      post_apply: ["echo done"]
    ignore: [".DS_Store", "*.md"]

  work:
    extends: default
    packages:
      homebrew: [slack, zoom, kubectl]
      homebrew_casks: [postman]
```

## Next Steps

- **[Package Management](Package-Management)** - Learn about package installation
- **[Dotfile Management](Dotfile-Management)** - Configure dotfile symlinking
- **[Profile System](Profile-System)** - Create and manage profiles
- **[Git Sync](Git-Sync)** - Synchronize across machines
- **[Quick Start](Quick-Start)** - Get started with Heimdal

## Related Commands

```bash
# Validate configuration
heimdal validate

# Apply configuration
heimdal apply

# Apply specific profile
heimdal apply --profile work

# Dry-run (preview changes)
heimdal apply --dry-run

# Edit configuration
$EDITOR ~/.dotfiles/heimdal.yaml
```
