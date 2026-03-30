# FAQ

Frequently asked questions about Heimdal.

## Table of Contents

- [General](#general)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Package Management](#package-management)
- [Dotfiles & Symlinks](#dotfiles--symlinks)
- [Git & Sync](#git--sync)
- [Profiles](#profiles)
- [Secrets & Templates](#secrets--templates)
- [Comparison](#comparison)

## General

### What is Heimdal?

Heimdal is a universal dotfile and system configuration manager built in Rust. It helps you:
- Manage dotfiles across multiple machines
- Install packages from various package managers (Homebrew, APT, DNF, Pacman, MAS)
- Sync configurations using Git
- Use multiple profiles for different machines
- Store secrets securely in OS keychains

### Why use Heimdal instead of managing dotfiles manually?

**Without Heimdal:**
- ❌ Manual copying of config files between machines
- ❌ Different package installation commands per OS
- ❌ Secrets committed to Git accidentally
- ❌ No version control for configs
- ❌ Hard to maintain multiple machine setups

**With Heimdal:**
- ✅ Automatic symlinking and package installation
- ✅ Single config file for all package managers
- ✅ Secure secret storage in OS keychain
- ✅ Git-based version control and sync
- ✅ Profile system for multiple machines

### What platforms does Heimdal support?

- **macOS** - Full support (Homebrew, MAS)
- **Linux** - Full support (APT, DNF, Pacman)
  - Debian/Ubuntu
  - Fedora/RHEL/CentOS
  - Arch/Manjaro
- **Windows** - Partial support (experimental)

### Is Heimdal free and open source?

Yes! Heimdal is:
- ✅ Free to use
- ✅ Open source (MIT license)
- ✅ Community-driven
- ✅ No premium features

**Repository:** https://github.com/limistah/heimdal

### How is Heimdal different from GNU Stow?

| Feature | Heimdal | GNU Stow |
|---------|---------|----------|
| **Symlinks** | ✅ | ✅ |
| **Package management** | ✅ | ❌ |
| **Git sync** | ✅ | ❌ |
| **Multiple profiles** | ✅ | ❌ |
| **Secret management** | ✅ | ❌ |
| **Templates** | ✅ | ❌ |
| **Cross-platform** | ✅ | ⚠️ Limited |

**Note:** Heimdal is **Stow-compatible** - you can import existing Stow configurations.

## Getting Started

### How do I install Heimdal?

**macOS (Homebrew):**
```bash
brew install limistah/tap/heimdal
```

**Linux/macOS (Cargo):**
```bash
cargo install heimdal
```

**Any platform (from source):**
```bash
git clone https://github.com/limistah/heimdal
cd heimdal
cargo install --path .
```

See [Installation](Installation) for details.

### How do I get started?

**Option 1: Fresh start (recommended)**
```bash
heimdal wizard
```

**Option 2: Import from existing tool**
```bash
heimdal import --from stow --path ~/.dotfiles
```

**Option 3: Clone existing dotfiles**
```bash
git clone git@github.com:you/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
heimdal apply
```

See [Quick Start](Quick-Start) for details.

### Can I try Heimdal without modifying my existing setup?

Yes! Use `--dry-run`:

```bash
# Preview what would happen
heimdal apply --dry-run

# See changes without applying
heimdal wizard --dry-run
```

### Where does Heimdal store its configuration?

**Configuration file:**
- `~/.dotfiles/heimdal.yaml` (or wherever your dotfiles are)

**State:**
- `~/.heimdal/state.json` - Heimdal state file (decoupled from dotfiles location)
- OS Keychain - Secrets (macOS Keychain, Linux Secret Service, Windows Credential Manager)

### Do I need to know Rust to use Heimdal?

No! Heimdal is written in Rust, but you don't need to know Rust to use it. The configuration uses YAML, which is human-readable.

## Configuration

### What is `heimdal.yaml`?

`heimdal.yaml` is your main configuration file. It defines:
- Packages (per package manager, under each profile)
- Profiles (different machine setups)
- Dotfile mappings (what to symlink)
- Hooks (commands to run)
- Sync settings

Example:
```yaml
heimdal:
  version: "1"
  repo: "git@github.com:user/dotfiles.git"

profiles:
  default:
    packages:
      homebrew: [git, vim]
      apt: [git, vim]
    dotfiles:
      - .vimrc
      - .zshrc
```

### Where should I put `heimdal.yaml`?

In your dotfiles repository root:
```
~/.dotfiles/
├── heimdal.yaml  ← Here
├── .bashrc
├── .vimrc
└── .config/
```

### Can I have multiple `heimdal.yaml` files?

Yes, but only one is active at a time:

```bash
# Use specific config
heimdal apply --config ~/work-dotfiles/heimdal.yaml

# Or set default
export HEIMDAL_CONFIG=~/work-dotfiles/heimdal.yaml
```

### How do I validate my configuration?

```bash
heimdal validate
```

This checks for:
- YAML syntax errors
- Missing required fields
- Invalid profile references
- Hook syntax errors

## Package Management

### What package managers does Heimdal support?

- **Homebrew** (macOS)
- **Mac App Store** (macOS, via `mas`)
- **APT** (Debian, Ubuntu)
- **DNF** (Fedora, RHEL, CentOS)
- **Pacman** (Arch, Manjaro)

### How does Heimdal know which package manager to use?

Heimdal auto-detects your OS and installs only from the package manager(s) native to the current platform. Each manager has its own list in the config — there is no cross-platform name mapping:

```yaml
profiles:
  default:
    packages:
      homebrew: [neovim]   # macOS only
      apt: [neovim]        # Debian/Ubuntu only
      dnf: [neovim]        # Fedora only
```

When running on macOS, Heimdal uses `homebrew`. When running on Ubuntu, it uses `apt`. Keys for other platforms are ignored.

### Can I install packages from multiple managers?

Yes! Specify packages for each manager you need:

```yaml
profiles:
  default:
    packages:
      homebrew: [neovim, fzf]
      homebrew_casks: [iterm2]
      apt: [neovim, fzf, build-essential]
```

### How do I see what packages would be installed?

```bash
# Dry-run
heimdal apply --dry-run

# Or list packages
heimdal packages list
```

### Can Heimdal update packages?

Yes:

```bash
# Show outdated packages
heimdal packages outdated

# Upgrade all packages
heimdal packages upgrade --all

# Upgrade specific package
heimdal packages upgrade neovim
```

## Dotfiles & Symlinks

### How does Heimdal manage dotfiles?

Heimdal creates symbolic links (symlinks) from your dotfiles repository to their expected locations:

```
~/.dotfiles/.vimrc  →  ~/.vimrc (symlink)
```

Changes to `~/.dotfiles/.vimrc` are immediately reflected in `~/.vimrc`.

### What is `.stowrc`?

`.stowrc` is GNU Stow's configuration file. Heimdal is Stow-compatible and can read `.stowrc`:

```bash
# .stowrc
--target=$HOME
--dotfiles
--no-folding
--ignore=\.git
```

See [Dotfile Management](Dotfile-Management) for details.

### What happens to my existing dotfiles?

When you run `heimdal apply`, Heimdal will:

1. **Detect conflict** if file already exists
2. **Prompt you** to choose:
   - Backup existing file and create symlink
   - Overwrite existing file
   - Skip this file
3. **Create symlink** based on your choice

You can auto-backup:
```bash
heimdal apply --force backup
```

### Where are backups stored?

`~/.heimdal/backups/`

```
~/.heimdal/backups/
├── .vimrc.backup.20260207-120000
├── .zshrc.backup.20260207-120100
└── .bashrc.backup.20260207-120200
```

### Can I ignore certain files?

Yes, use ignore patterns:

```yaml
ignore:
  - .git
  - "*.md"
  - .DS_Store
  - "*.swp"
```

## Git & Sync

### Do I need a Git repository?

**For local use:** No
- You can use Heimdal without Git

**For sync across machines:** Yes
- Git is required to sync dotfiles between machines

### How do I set up Git sync?

```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:user/dotfiles.git"  # ← Your repo

sync:
  enabled: true
  interval: "1h"
```

Then:
```bash
heimdal sync
```

See [Git Sync](Git-Sync) for details.

### What is `heimdal sync`?

`heimdal sync` does:
1. Pulls from remote repository
2. Resolves conflicts (if any)
3. Applies configuration to system

To push local changes to the remote, use `heimdal commit` followed by `git push`.

### How often should I sync?

**Manually:**
```bash
# When you make changes
heimdal commit -m "Update vimrc"
git push
```

**Automatically:**
```bash
# Enable auto-sync
heimdal auto-sync enable 1h
```

### What if I have conflicts?

Heimdal will prompt you:

```
⚠  Conflict detected in .vimrc

Choose resolution:
  1. Keep local changes
  2. Keep remote changes
  3. Manual merge
```

See [Git Sync - Conflict Resolution](Git-Sync#conflict-resolution) for details.

## Profiles

### What are profiles?

Profiles let you have different configurations for different machines:

```yaml
profiles:
  work-laptop:
    packages:
      homebrew: [kubectl, aws-cli, docker]

  personal-desktop:
    packages:
      homebrew_casks: [spotify, discord, steam]
```

One dotfiles repository, multiple configurations.

### How do I switch profiles?

```bash
# Switch to profile
heimdal profile switch work-laptop

# This auto-applies the profile
```

### Can profiles inherit from each other?

Yes! Use `extends`. When a child extends a parent, `packages`, `dotfiles`, `templates`, and `ignore` are merged (unioned). `hooks` are replaced by the child:

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim]
      apt: [git, vim]

  work:
    extends: default  # Inherits from default and adds work packages
    packages:
      homebrew: [kubectl]
```

See [Profile System](Profile-System) for details.

### How many profiles can I have?

Unlimited! Create as many as you need:

```yaml
profiles:
  work-mac:
    extends: base
  work-linux:
    extends: base
  personal-mac:
    extends: base
  server:
    extends: minimal
```

## Secrets & Templates

### How do I store secrets securely?

Use Heimdal's secret management:

```bash
# Store secret in OS keychain
heimdal secret set github_token "ghp_..."

# Use in template
# .gitconfig.tmpl: token = {{ secrets.github_token }}
```

Secrets are stored in:
- **macOS:** Keychain
- **Linux:** Secret Service (GNOME Keyring, KWallet)
- **Windows:** Credential Manager

See [Secret Management](Secret-Management) for details.

### What are templates?

Templates let you create dynamic configs with variables:

```gitconfig
# .gitconfig.tmpl
[user]
    name = {{ user_name }}
    email = {{ user_email }}
```

Variables are substituted when you run `heimdal apply`.

See [Template System](Template-System) for details.

### Can templates use environment variables?

Yes! System variables are available:

- `{{ os }}` - Operating system
- `{{ user }}` - Current username
- `{{ home }}` - Home directory
- `{{ hostname }}` - Machine hostname

### Are secrets synced across machines?

**No.** Secrets are per-machine for security:

- ✅ Templates synced via Git
- ❌ Secret values NOT synced
- ⚠️  You must set secrets on each machine

This is by design - secrets should never leave your machine.

## Comparison

### Heimdal vs. GNU Stow

**Use Heimdal if:**
- You want package management
- You need multiple profiles
- You want secret management
- You need Git sync

**Use GNU Stow if:**
- You only need symlinks
- You prefer minimal tools

**Good news:** Heimdal is Stow-compatible! You can import from Stow.

### Heimdal vs. chezmoi

**Heimdal:**
- ✅ Package management built-in
- ✅ Simple YAML config
- ✅ Stow-compatible
- ⚠️  Fewer features (intentionally simple)

**chezmoi:**
- ✅ More features (encryption, scripts, etc.)
- ✅ Mature and battle-tested
- ❌ No package management
- ❌ More complex

**Good news:** You can import from chezmoi!

### Heimdal vs. dotbot

**Heimdal:**
- ✅ Package management
- ✅ Multiple profiles
- ✅ Rust (fast, single binary)

**dotbot:**
- ✅ Python (easy to modify)
- ✅ Plugin system
- ❌ No package management

**Good news:** You can import from dotbot!

### Heimdal vs. yadm

**Heimdal:**
- ✅ Package management
- ✅ Multiple profiles
- ✅ Secret in keychain

**yadm:**
- ✅ Git-based workflow
- ✅ Encryption (GPG)
- ❌ No package management

**Good news:** You can import from yadm!

## Contributing

### How can I contribute?

**Ways to contribute:**

1. **Report bugs:** https://github.com/limistah/heimdal/issues
2. **Suggest features:** https://github.com/limistah/heimdal/discussions
3. **Improve docs:** Edit wiki pages
4. **Submit code:** Open pull requests

See [Contributing Guide](https://github.com/limistah/heimdal/blob/main/docs/dev/CONTRIBUTING.md)

### How do I add packages?

Packages are defined directly in your `heimdal.yaml` under each profile's `packages:` section. There is no separate package database. Simply add the package name to the appropriate manager's list:

```yaml
profiles:
  default:
    packages:
      homebrew: [git, vim, your-new-package]
      apt: [git, vim, your-new-package]
```

### Can I request a feature?

Yes! Open a discussion:
**https://github.com/limistah/heimdal/discussions**

Include:
- What problem it solves
- Your use case
- Example configuration (if applicable)

## Getting Help

### Where can I get help?

1. **Documentation:**
   - [Quick Start](Quick-Start)
   - [Troubleshooting](Troubleshooting)
   - [Commands Overview](Commands-Overview)

2. **Community:**
   - [GitHub Issues](https://github.com/limistah/heimdal/issues)
   - [Discussions](https://github.com/limistah/heimdal/discussions)

3. **Debugging:**
   ```bash
   heimdal apply --verbose
   ```

### How do I report a bug?

1. Check [existing issues](https://github.com/limistah/heimdal/issues)
2. Create new issue with:
   - Heimdal version: `heimdal --version`
   - OS and version: `uname -a`
   - Config file (sanitized)
   - Full error message
   - Steps to reproduce

### Is there a community chat?

Currently, use:
- **GitHub Discussions** for questions
- **GitHub Issues** for bugs

A Discord/Slack may be added based on community interest.

## Next Steps

- **[Quick Start](Quick-Start)** - Get started with Heimdal
- **[Installation](Installation)** - Install on your platform
- **[Configuration](Configuration)** - Configuration reference
- **[Package Management](Package-Management)** - Managing packages
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
