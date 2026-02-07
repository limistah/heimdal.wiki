# Configuration Reference

Complete reference for `heimdal.yaml` configuration file.

## Table of Contents

- [File Location](#file-location)
- [Basic Structure](#basic-structure)
- [Root Configuration](#root-configuration)
- [Package Sources](#package-sources)
- [Profiles](#profiles)
- [Dotfiles Configuration](#dotfiles-configuration)
- [Hooks](#hooks)
- [Sync Configuration](#sync-configuration)
- [Package Mappings](#package-mappings)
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
  version: "1.0"
  repo: "git@github.com:yourusername/dotfiles.git"

sources:
  packages:
    - git
    - vim

profiles:
  default:
    sources:
      - packages
```

## Root Configuration

### `heimdal` Section

Global settings for Heimdal behavior:

```yaml
heimdal:
  version: "1.0"              # Config schema version (required)
  repo: "git@github..."       # Git repository URL (required for sync)
  stow_compat: true           # Use GNU Stow-compatible symlinking (default: true)
```

**Fields:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `version` | string | Yes | - | Configuration schema version (currently "1.0") |
| `repo` | string | No* | - | Git repository URL (*required for sync features) |
| `stow_compat` | boolean | No | `true` | Enable GNU Stow compatibility mode |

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

## Package Sources

Define where packages come from. Heimdal supports multiple package managers.

### Simple Packages (Auto-Mapped)

Cross-platform packages that Heimdal automatically maps to the correct package manager:

```yaml
sources:
  packages:
    - git
    - vim
    - tmux
    - curl
    - neovim
    - ripgrep
    - bat
```

**Supported Packages:** 60+ built-in mappings including git, vim, neovim, tmux, curl, wget, ripgrep, bat, fd, fzf, htop, docker, kubectl, terraform, and more.

See [Package Management](Package-Management) for the full list.

### Homebrew (macOS)

```yaml
sources:
  homebrew:
    packages:       # CLI tools (formulae)
      - neovim
      - fzf
      - node
    casks:          # GUI applications
      - iterm2
      - visual-studio-code
      - docker
      - slack
    hooks:
      pre_install:
        - command: "brew update"
          description: "Update Homebrew"
      post_install:
        - command: "brew cleanup"
          description: "Clean up cache"
```

### Mac App Store

```yaml
sources:
  mas:
    packages:
      - id: 497799835
        name: "Xcode"
      - id: 1352778147
        name: "Bitwarden"
    hooks:
      pre_install:
        - command: "mas account"
          description: "Check App Store login"
          fail_on_error: false
```

**Requirements:**
- `mas` CLI must be installed: `brew install mas`
- Must be signed into App Store

### APT (Debian/Ubuntu)

```yaml
sources:
  apt:
    packages:
      - build-essential
      - python3-pip
      - python3-venv
      - curl
    hooks:
      pre_install:
        - command: "sudo apt-get update"
          description: "Update package lists"
```

### DNF (Fedora/RHEL/CentOS)

```yaml
sources:
  dnf:
    packages:
      - gcc
      - make
      - python3-devel
    hooks:
      pre_install:
        - command: "sudo dnf check-update"
          description: "Update DNF"
          fail_on_error: false
```

### Pacman (Arch/Manjaro)

```yaml
sources:
  pacman:
    packages:
      - base-devel
      - python-pip
    hooks:
      pre_install:
        - command: "sudo pacman -Sy"
          description: "Update Pacman"
```

## Profiles

Profiles let you define different configurations for different machines or environments.

### Basic Profile

```yaml
profiles:
  default:
    sources:
      - packages
      - homebrew
    dotfiles:
      use_stowrc: true
```

### Profile Inheritance

Profiles can extend other profiles using `extends`:

```yaml
profiles:
  # Base profile
  base:
    sources:
      - packages
    dotfiles:
      use_stowrc: true

  # Work laptop inherits from base
  work-laptop:
    extends: base
    sources:
      - name: homebrew
        packages:
          - kubectl
          - aws-cli
          - terraform
        casks:
          - postman
          - zoom

  # Personal desktop inherits from base
  personal-desktop:
    extends: base
    sources:
      - name: apt
        packages:
          - steam
          - gimp
```

### Profile-Specific Ignore

Override global ignore patterns per profile:

```yaml
profiles:
  myprofile:
    dotfiles:
      use_stowrc: true
      ignore:
        - "*.swp"
        - "*.swo"
        - "*.tmp"
```

### Activating Profiles

```bash
# Apply specific profile
heimdal apply --profile work-laptop

# Set default profile
heimdal config set profile work-laptop
```

## Dotfiles Configuration

Heimdal manages dotfiles using GNU Stow-compatible symlinking.

### Using `.stowrc`

Recommended approach - use `.stowrc` file for configuration:

```yaml
profiles:
  myprofile:
    dotfiles:
      use_stowrc: true
      ignore:
        - "*.swp"
```

**Example `.stowrc`:**

```
--target=$HOME
--dotfiles
--no-folding
--ignore=\.DS_Store
--ignore=README\.md
```

See [Dotfile Management](Dotfile-Management) for detailed `.stowrc` configuration.

### Explicit File Mappings

Alternatively, specify explicit symlink mappings:

```yaml
profiles:
  myprofile:
    dotfiles:
      symlink_all: false
      files:
        - source: ".bashrc"
          target: "~/.bashrc"
        - source: ".config/nvim"
          target: "~/.config/nvim"
        - source: ".zshrc"
          target: "~/.zshrc"
```

**Fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `use_stowrc` | boolean | `true` | Use `.stowrc` for configuration |
| `symlink_all` | boolean | `true` | Symlink all files in dotfiles directory |
| `ignore` | string[] | `[]` | Profile-specific ignore patterns |
| `files` | object[] | `[]` | Explicit file mappings (when `symlink_all: false`) |

## Hooks

Run commands before or after package installations.

### Hook Types

- `pre_install` - Before installing packages
- `post_install` - After installing packages
- `post_apply` - After applying entire profile

### Simple Hooks

```yaml
hooks:
  pre_install:
    - "brew update"
    - "sudo apt-get update"
```

### Detailed Hooks

```yaml
hooks:
  pre_install:
    - command: "sudo apt-get update"
      description: "Update package lists"
      os: ["linux"]
      when: "[ -f /usr/bin/apt-get ]"
      fail_on_error: true

  post_install:
    - command: "brew cleanup"
      description: "Clean Homebrew cache"
      os: ["macos"]
      fail_on_error: false

  post_apply:
    - command: "defaults write com.apple.dock autohide -bool true && killall Dock"
      description: "Auto-hide macOS dock"
      os: ["macos"]
      fail_on_error: false
```

**Hook Fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `command` | string | - | Shell command to execute |
| `description` | string | `""` | Human-readable description |
| `os` | string[] | `[]` | OS filter: `["macos", "linux", "windows"]` |
| `when` | string | `""` | Shell condition for conditional execution |
| `fail_on_error` | boolean | `true` | Stop execution if command fails |

### OS-Specific Hooks

Filter hooks by operating system:

```yaml
hooks:
  post_apply:
    # macOS only
    - command: "defaults write ..."
      os: ["macos"]
    
    # Linux only
    - command: "sudo systemctl enable ssh"
      os: ["linux"]
```

### Conditional Hooks

Use `when` for conditional execution:

```yaml
hooks:
  pre_install:
    - command: "xcode-select --install"
      description: "Install Xcode CLI tools"
      when: "! xcode-select -p &>/dev/null"
      fail_on_error: false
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

## Package Mappings

Override default package name mappings for specific package managers.

### Custom Mappings

```yaml
mappings:
  docker:
    apt: "docker.io"          # Debian/Ubuntu uses docker.io
    brew: "docker"
    dnf: "docker"
    pacman: "docker"
  
  nodejs:
    apt: "nodejs"
    brew: "node"              # Homebrew uses 'node'
    dnf: "nodejs"
    pacman: "nodejs"
```

### Built-in Mappings

Heimdal includes 60+ built-in package mappings with smart normalization:

**Common Aliases:**
```
nodejs  → node
golang  → go
postgres → postgresql
k8s     → kubectl
rg      → ripgrep
nvim    → neovim
```

**Fuzzy Matching:**
```
ripgrap  → suggests 'ripgrep'
dokcer   → suggests 'docker'
kubctl   → suggests 'kubectl'
```

See [Package Management - Package Mappings](Package-Management#package-mappings) for details.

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
  version: "1.0"
  repo: "..."
```

**Invalid Profile Reference:**
```yaml
profiles:
  work:
    extends: nonexistent  # ❌ Profile doesn't exist
```

**Duplicate Source Names:**
```yaml
sources:
  packages:
    - git
  packages:  # ❌ Duplicate key
    - vim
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
  version: "1.0"
  repo: "git@github.com:yourusername/dotfiles.git"

sources:
  packages:
    - git
    - vim

profiles:
  default:
    sources:
      - packages
```

### Multi-Platform Configuration

```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:yourusername/dotfiles.git"

sources:
  packages:
    - git
    - vim
    - tmux
  
  homebrew:
    packages:
      - neovim
  
  apt:
    packages:
      - build-essential

profiles:
  universal:
    sources:
      - packages
      - homebrew
      - apt
    hooks:
      post_apply:
        - command: "defaults write ..."
          os: ["macos"]
        - command: "sudo systemctl ..."
          os: ["linux"]
```

### Full-Featured Configuration

See the complete example: [`examples/full.yaml`](https://github.com/limistah/heimdal/blob/main/examples/full.yaml)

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
heimdal apply --profile work-laptop

# Dry-run (preview changes)
heimdal apply --dry-run

# Edit configuration
$EDITOR ~/.config/heimdal/heimdal.yaml
```
