# Welcome to Heimdal

**A universal dotfile and system configuration manager built in Rust**

Heimdal automatically manages your dotfiles, installs packages, and keeps your development environment in sync across multiple machines.

## Quick Links

- 🚀 [Quick Start](Quick-Start) - Get started in 2 minutes
- 📦 [Installation](Installation) - Install on your platform
- 📚 [Package Management](Package-Management) - Search and install packages
- ⚙️ [Configuration](Configuration) - Configure Heimdal
- 🐛 [Troubleshooting](Troubleshooting) - Common issues and solutions

## What is Heimdal?

Heimdal is a cross-platform tool that helps you:

- **Manage dotfiles** across multiple machines with intelligent symlinking
- **Install packages** from a unified interface (Homebrew, APT, DNF, Pacman, MAS)
- **Keep configurations in sync** using Git
- **Use multiple profiles** for different machines (work, personal, server)
- **Store secrets securely** using OS-native keychains
- **Import from existing tools** like GNU Stow, dotbot, chezmoi, yadm, homesick

## Key Features

### 📦 Universal Package Management
- Packages defined in `heimdal.yaml` under each profile's `packages:` section
- `packages add/remove/list` modify the config file directly
- `packages search` delegates to the native package manager
- `packages suggest` scans project files and recommends packages

[Learn more →](Package-Management)

### 🔗 Intelligent Symlinking
- GNU Stow-compatible
- Automatic conflict detection
- Multiple resolution strategies
- Rollback support

[Learn more →](Dotfile-Management)

### 🎭 Profile System
- Multiple profiles (work, personal, server)
- Profile inheritance
- Conditional configuration
- Easy switching

[Learn more →](Profile-System)

### 🎨 Template System
- Variable substitution
- Machine-specific configurations
- Environment variable support
- Conditional templates

[Learn more →](Template-System)

### 🔐 Secret Management
- OS-native keychain integration
- Never stored in Git
- Encrypted storage
- Easy CLI access

[Learn more →](Secret-Management)

### 🌿 Git-Based Sync
- Automatic sync across machines
- Conflict detection and resolution
- State management (Terraform-inspired)
- Branch support

[Learn more →](Git-Sync)

## Getting Started

### 1. Install Heimdal

Choose your platform:

**macOS (Homebrew)**
```bash
brew tap limistah/tap
brew install limistah/tap/heimdal
```

**Any Platform (Cargo)**
```bash
cargo install heimdal
```

**Direct install script**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/install.sh | bash
```

[See all installation methods →](Installation)

### 2. Run the Wizard

```bash
heimdal wizard
```

The wizard will:
- Scan your dotfiles
- Detect installed packages
- Generate configuration
- Set up Git sync (optional)

[Complete setup guide →](Quick-Start)

### 3. Apply Configuration

```bash
heimdal apply
```

That's it! Your dotfiles are now managed by Heimdal.

## Documentation

### For Users
- [Quick Start](Quick-Start) - Get up and running
- [Installation](Installation) - Platform-specific install guides
- [Package Management](Package-Management) - Search and install packages
- [Dotfile Management](Dotfile-Management) - Manage your dotfiles
- [Profile System](Profile-System) - Multiple machine profiles
- [Configuration](Configuration) - Configuration reference
- [Template System](Template-System) - Use variables in configs
- [Secret Management](Secret-Management) - Secure secret storage
- [Git Sync](Git-Sync) - Keep configs in sync
- [Troubleshooting](Troubleshooting) - Common issues

### For Contributors
- [CLI Development](https://github.com/limistah/heimdal/wiki/CLI-Development) - Contribute to the CLI
- [Testing Guide](https://github.com/limistah/heimdal/blob/main/docs/dev/TESTING.md) - Write tests
- [Contributing Guide](https://github.com/limistah/heimdal/blob/main/docs/dev/CONTRIBUTING.md) - Contribution guidelines

### Technical Documentation
- [Architecture Overview](https://github.com/limistah/heimdal/blob/main/docs/ARCHITECTURE.md) - System design
- [State Management](https://github.com/limistah/heimdal/blob/main/docs/STATE_MANAGEMENT.md) - State system
- [Module Guide](https://github.com/limistah/heimdal/blob/main/docs/MODULE_GUIDE.md) - Codebase structure

## Community & Support

- 🐛 [Report bugs](https://github.com/limistah/heimdal/issues)
- 💡 [Request features](https://github.com/limistah/heimdal/discussions)
- 💬 [Ask questions](https://github.com/limistah/heimdal/discussions)

## Quick Examples

### Add a Package
```bash
heimdal packages add neovim --manager homebrew
```

### Suggest Packages for a Project
```bash
heimdal packages suggest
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
heimdal secret set API_KEY "your-secret-value"
```

## What's New

### v3 - Simplified Package Management
- Packages live only in `heimdal.yaml` — no external package database
- `packages search` now shells out to the native package manager
- `packages suggest` scans project files (Cargo.toml, package.json, Gemfile, etc.)
- State file at `~/.heimdal/state.json`
- All 16 subcommands: init, apply, status, sync, diff, commit, profile, packages, template, secret, import, wizard, validate, rollback, state, auto-sync

[See full changelog →](https://github.com/limistah/heimdal/blob/main/CHANGELOG.md)

---

**Ready to get started?** → [Quick Start Guide](Quick-Start)

**Need help?** → [Troubleshooting](Troubleshooting)

**Want to contribute?** → [Contributing Guide](https://github.com/limistah/heimdal/blob/main/docs/dev/CONTRIBUTING.md)
