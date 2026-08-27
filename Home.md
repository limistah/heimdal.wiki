# Welcome to Heimdal

**A universal dotfile and system configuration manager**

Heimdal automatically manages your dotfiles, installs packages, and keeps your development environment in sync across multiple machines.

## Quick Links

- [Quick Start](Quick-Start) - Get started in a few minutes
- [Installation](Installation) - Install on your platform
- [Package Management](Package-Management) - Search and install packages
- [Configuration](Configuration) - Configure Heimdal
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## What is Heimdal?

Heimdal is a cross-platform tool that helps you:

- **Manage dotfiles** across multiple machines with intelligent symlinking
- **Install packages** from a unified interface (Homebrew, APT, DNF, Pacman, APK, MAS)
- **Keep configurations in sync** using Git
- **Use multiple profiles** for different machines (work, personal, server)
- **Store secrets securely** using OS-native keychains
- **Import from existing tools** like GNU Stow, dotbot, chezmoi, yadm, homesick

## Key Features

### Universal Package Management

Packages are defined in `heimdal.yaml` under each profile's `packages:` section. Use `common:` for cross-platform packages, or specify packages per manager (`homebrew:`, `apt:`, `dnf:`, etc.).

[Learn more](Package-Management)

### Intelligent Symlinking

- GNU Stow-style fallback when `dotfiles:` list is empty
- Automatic conflict detection
- `--force` and `--backup` options
- Rollback support

[Learn more](Dotfile-Management)

### Profile System

- Multiple profiles (work, personal, server)
- Profile inheritance via `extends:`
- Packages/dotfiles/templates/ignore are unioned; hooks are replaced
- Easy switching with `heimdal profile switch`

[Learn more](Profile-System)

### Template System

- `{{ variable }}` substitution syntax
- Undefined variables are preserved (not errors)
- System variables: `os`, `hostname`, `user`, `home`, `env.VAR`, `secrets.NAME`
- Per-profile `vars:` in the templates list

[Learn more](Template-System)

### Secret Management

- OS-native keychain via `keyring` (macOS Keychain, Linux Secret Service)
- Secrets never stored in Git
- Names-only manifest at `<dotfiles_path>/.heimdal/secrets_manifest.json`
- Available in templates as `{{ secrets.NAME }}`

[Learn more](Secret-Management)

### Git-Based Sync

- `heimdal sync` pulls from remote and applies config
- `heimdal commit` stages and commits with optional push
- `heimdal auto-sync` for background automation
- All Git operations shell out to the `git` binary

[Learn more](Git-Sync)

## Getting Started

### 1. Install Heimdal

**macOS (Homebrew)**
```bash
brew install limistah/tap/heimdal
```

**Any Platform (Cargo)**
```bash
cargo install heimdal
```

[See all installation methods](Installation)

### 2. Run the Wizard

```bash
heimdal wizard
```

The wizard offers three flows:
- **Fresh setup** — scan your system and generate a config
- **Import existing** — migrate from Stow, dotbot, chezmoi, yadm, or homesick
- **Clone existing repo** — set up Heimdal on a new machine from your existing dotfiles repo

[Complete setup guide](Quick-Start)

### 3. Apply Configuration

```bash
heimdal apply
```

This installs packages, creates symlinks, and renders templates.

## Documentation

- [Quick Start](Quick-Start) - Get up and running
- [Installation](Installation) - Platform-specific install guides
- [Package Management](Package-Management) - Search and install packages
- [Dotfile Management](Dotfile-Management) - Manage your dotfiles
- [Profile System](Profile-System) - Multiple machine profiles
- [Configuration](Configuration) - Configuration reference
- [Template System](Template-System) - Use variables in configs
- [Secret Management](Secret-Management) - Secure secret storage
- [Git Sync](Git-Sync) - Keep configs in sync
- [Commands Overview](Commands-Overview) - All CLI commands
- [Troubleshooting](Troubleshooting) - Common issues
- [FAQ](FAQ) - Frequently asked questions

## Community & Support

- [Report bugs](https://github.com/limistah/heimdal/issues)
- [Request features](https://github.com/limistah/heimdal/discussions)
- [Ask questions](https://github.com/limistah/heimdal/discussions)

## Quick Examples

### Add a Package

```bash
heimdal packages add neovim --manager homebrew
```

### Switch Profiles

```bash
heimdal profile switch work
heimdal apply
```

### Sync Configuration

```bash
heimdal sync
```

### Store a Secret

```bash
heimdal secret add API_KEY --value "your-secret-value"
```

---

**Ready to get started?** [Quick Start Guide](Quick-Start)

**Need help?** [Troubleshooting](Troubleshooting)
