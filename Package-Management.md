# Package Management

Heimdal provides a unified interface for managing packages across multiple package managers. The package metadata is maintained in the [heimdal-packages](https://github.com/limistah/heimdal-packages) repository with 60+ curated packages.

## Table of Contents

- [Overview](#overview)
- [Supported Package Managers](#supported-package-managers)
- [Basic Commands](#basic-commands)
- [Package Search](#package-search)
- [Package Groups](#package-groups)
- [Smart Features](#smart-features)
- [Contributing Packages](#contributing-packages)

## Overview

Heimdal's package system provides:

- **Universal interface** - One command for all package managers
- **Smart search** - Fuzzy matching with typo tolerance
- **Rich metadata** - Descriptions, categories, tags, dependencies
- **Cross-platform mapping** - Automatic package name resolution
- **Package groups** - Curated collections for common workflows
- **Installation status** - Check what's installed across all managers

### Package Database

The package database contains:
- **60+ packages** with metadata
- **15+ package groups** for common workflows
- **Cross-platform mappings** (Homebrew ↔ APT ↔ DNF ↔ Pacman)
- **Dependencies** (required and optional)
- **Tags** for filtering and discovery

Database is cached locally (`~/.heimdal/cache/packages.db`) and auto-updates every 7 days.

## Supported Package Managers

Heimdal automatically detects your platform and uses the appropriate package manager:

| Platform | Package Manager | Auto-detected | Notes |
|----------|----------------|---------------|-------|
| macOS | Homebrew | ✅ | Formulae + Casks |
| macOS | Mac App Store (mas) | ✅ | Requires `mas` installed |
| Debian/Ubuntu | APT | ✅ | apt-get |
| Fedora/RHEL/CentOS | DNF/YUM | ✅ | dnf or yum |
| Arch/Manjaro | Pacman | ✅ | pacman |

### Detection

Heimdal detects package managers in this order:

```bash
# On macOS:
1. Homebrew (brew)
2. Mac App Store (mas)

# On Linux:
1. APT (apt-get)
2. DNF (dnf)
3. YUM (yum) 
4. Pacman (pacman)
```

You can see what was detected:

```bash
heimdal status
```

## Basic Commands

### Search for Packages

```bash
# Search by name
heimdal packages search neovim

# Search by tag
heimdal packages search --tag editor

# Search by category
heimdal packages search --category terminal
```

### Install Packages

```bash
# Install a single package
heimdal packages install neovim

# Install multiple packages
heimdal packages install git vim tmux

# Install from a group
heimdal packages group install web-dev
```

### Get Package Information

```bash
# Detailed package info
heimdal packages info neovim
```

**Output:**
```
neovim (editor)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Description:
  Vim-fork focused on extensibility and usability

Platforms:
  brew:   neovim
  apt:    neovim
  dnf:    neovim
  pacman: neovim

Dependencies:
  Required:
    - git (For plugin management)
  Optional:
    - ripgrep (Faster file searching)
    - fzf (Fuzzy finding in Telescope)

Tags: editor, vim, terminal, lua
Popularity: 95/100

Alternatives: vim, emacs, helix
Related: tmux, fzf, ripgrep

Website: https://neovim.io
License: Apache-2.0
Source: https://github.com/neovim/neovim
```

### List Packages

```bash
# List installed packages
heimdal packages list --installed

# List all available packages
heimdal packages list
```

### Update Package Database

```bash
# Update to latest package database
heimdal packages update
```

### Check for Outdated Packages

```bash
# Check which packages have updates available
heimdal packages outdated
```

**Output:**
```
Checking for outdated packages...

Outdated packages:
  neovim       0.9.0 → 0.10.0
  docker       24.0.5 → 24.0.7
  kubectl      1.28.0 → 1.29.0

Run 'heimdal packages upgrade' to update all packages.
```

### Upgrade Packages

```bash
# Upgrade all outdated packages
heimdal packages upgrade

# Upgrade specific package
heimdal packages upgrade neovim
```

## Package Search

### Fuzzy Search

Heimdal uses intelligent fuzzy matching with typo tolerance:

```bash
# Exact match
$ heimdal packages search neovim
✓ neovim (editor) - Vim-fork focused on extensibility

# Typo tolerance
$ heimdal packages search neovom
Did you mean 'neovim'?
✓ neovim (editor) - Vim-fork focused on extensibility

# Partial match
$ heimdal packages search neo
✓ neovim (editor) - Vim-fork focused on extensibility
```

### Search by Tag

Filter packages by tags:

```bash
# Find all editors
heimdal packages search --tag editor

# Find terminal tools
heimdal packages search --tag terminal

# Find containerization tools
heimdal packages search --tag container
```

**Common tags:**
- `editor` - Text editors
- `terminal` - Terminal utilities
- `language` - Programming languages
- `container` - Docker, Kubernetes, etc.
- `database` - Database systems
- `devops` - Infrastructure tools
- `git` - Git-related tools

### Search by Category

```bash
# Search within a category
heimdal packages search --category editor
```

**Categories:**
- Essential
- Development
- Terminal
- Editor
- Language
- Container
- Infrastructure
- Database
- Network
- Application
- Data Science
- Documentation

### Installation Status

Search results show installation status:

```bash
$ heimdal packages search editor
✓ neovim (editor) - Installed
  vim (editor)
  emacs (editor)
✓ helix (editor) - Installed
```

## Package Groups

Pre-configured package collections for common workflows.

### Available Groups

| Group | Description | Packages |
|-------|-------------|----------|
| `essential` | Core CLI tools | git, curl, vim, tmux, wget |
| `web-dev` | Web development | node, yarn, docker, postgres, redis |
| `rust-dev` | Rust ecosystem | rust, cargo, rust-analyzer, ripgrep, fd, bat |
| `python-dev` | Python development | python, pip, pipenv, pyenv, black |
| `go-dev` | Go development | go, gopls, docker, kubectl |
| `devops` | Infrastructure | terraform, ansible, docker, kubectl, helm |
| `data-science` | Data analysis | python, jupyter, pandas, postgresql |
| `terminal` | Terminal tools | tmux, fzf, ripgrep, bat, delta |
| `kubernetes` | K8s tools | kubectl, helm, k9s, kubectx |
| `database` | Databases | postgresql, redis, mysql |
| `git-tools` | Git extras | git, gh, lazygit, delta |
| `monitoring` | Monitoring | htop, btop, glances |
| `network` | Network tools | curl, wget, httpie, nmap |
| `cloud` | Cloud CLIs | aws-cli, gcloud, azure-cli |
| `security` | Security tools | gpg, pass, age, sops |

[See all groups →](https://github.com/limistah/heimdal-packages)

### List Groups

```bash
# List all available groups
heimdal packages group list
```

### View Group Contents

```bash
# See what's in a group
heimdal packages group info web-dev
```

**Output:**
```
web-dev - Modern web development
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Required packages:
  - node       JavaScript runtime
  - yarn       Fast package manager
  - docker     Container platform
  - postgres   SQL database
  - redis      In-memory data store

Optional packages:
  - nginx      Web server
  - caddy      Modern web server
```

### Install a Group

```bash
# Install all packages in a group
heimdal packages group install web-dev
```

**What happens:**
1. Resolves all packages in the group
2. Checks which are already installed
3. Installs missing packages
4. Handles dependencies

### Groups in Configuration

Add groups to your `heimdal.yaml`:

```yaml
package_sources:
  groups:
    - essential
    - rust-dev
  packages:
    - neovim  # Additional individual packages
```

## Smart Features

### Dependency Detection

Heimdal detects missing dependencies and suggests installations:

```bash
$ heimdal packages install neovim

neovim requires git for plugin management.
? Install git? (Y/n)
```

### Package Suggestions

Based on project files, Heimdal suggests packages:

```bash
$ cd my-rust-project
$ heimdal packages suggest

Detected Rust project (Cargo.toml found)

Suggested packages:
  ✓ rust        (installed)
  ✓ cargo       (installed)
    rust-analyzer  - LSP for Rust
    ripgrep       - Fast text search
    fd            - Fast find alternative
    bat           - Cat with syntax highlighting

Install all? (Y/n)
```

### Cross-Platform Mapping

Package names are automatically mapped across platforms:

```yaml
# In your config, use canonical names:
packages:
  - nodejs  # Automatically mapped to 'node' on all platforms
  - golang  # Automatically mapped to 'go'
```

**Mappings:**
- `nodejs` → `node`
- `golang` → `go`
- `python3` → `python` (platform-specific)
- `vim` → `vim` or `neovim` (alias support)

### Popularity Scoring

Packages have popularity scores (0-100) that affect search ranking:

```bash
$ heimdal packages search editor

# Results sorted by relevance and popularity:
✓ neovim (95) - Vim-fork...
  vim (90) - Classic text editor
  helix (75) - Modern modal editor
  emacs (85) - Extensible editor
```

## Configuration

### In heimdal.yaml

```yaml
package_sources:
  # Individual packages
  packages:
    - git
    - neovim
    - tmux

  # Package groups
  groups:
    - rust-dev
    - terminal

profiles:
  work:
    # Profile-specific packages
    packages:
      - docker
      - kubectl
      - terraform

  personal:
    packages:
      - spotify
      - vlc
```

### Platform-Specific Packages

```yaml
package_sources:
  packages:
    - git
    - condition: os == "macos"
      packages:
        - iterm2
        - rectangle
    - condition: os == "linux"
      packages:
        - gnome-terminal
```

## Contributing Packages

Want to add a package to the database?

### Quick Steps

1. Go to [heimdal-packages repository](https://github.com/limistah/heimdal-packages)
2. Create a YAML file in `packages/<category>/<package>.yaml`
3. Follow the [contribution guide](https://github.com/limistah/heimdal-packages/blob/main/CONTRIBUTING.md)
4. Submit a pull request

### Example Package Definition

```yaml
name: neovim
description: Vim-fork focused on extensibility and usability
category: editor
popularity: 95

platforms:
  brew: neovim
  apt: neovim
  dnf: neovim
  pacman: neovim

dependencies:
  required:
    - package: git
      reason: Required for plugin management

tags:
  - editor
  - vim
  - terminal

alternatives:
  - vim
  - emacs

website: https://neovim.io
license: Apache-2.0
```

[Full contribution guide →](https://github.com/limistah/heimdal-packages/blob/main/CONTRIBUTING.md)

## Troubleshooting

### Package not found

**Check database version:**
```bash
heimdal packages update
```

**Search with fuzzy matching:**
```bash
heimdal packages search <partial-name>
```

### Installation fails

**Check package manager:**
```bash
which brew  # or apt-get, dnf, pacman
```

**Install package manager first:**
```bash
# macOS: Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Linux: Your system should have a package manager
```

### Package installed but not detected

**Refresh status:**
```bash
heimdal status --refresh
```

**Check PATH:**
```bash
echo $PATH
```

---

**Next:** [Learn about Dotfile Management →](Dotfile-Management)

**See also:** [Configuration Reference →](Configuration)

**Contribute packages:** [Package Contribution Guide →](https://github.com/limistah/heimdal-packages/blob/main/CONTRIBUTING.md)
