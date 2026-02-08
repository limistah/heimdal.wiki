# Quick Start

Get started with Heimdal in 2 minutes! This guide will walk you through setting up Heimdal for the first time.

## Prerequisites

Make sure Heimdal is installed. If not, see the [Installation Guide](Installation).

```bash
# Verify installation
heimdal --version
```

## Three Setup Paths

Choose the path that matches your situation:

1. **[New to dotfiles?](#path-1-start-fresh)** - Start from scratch
2. **[Have existing dotfiles?](#path-2-import-existing-dotfiles)** - Import from Stow, dotbot, chezmoi, etc.
3. **[Have Heimdal already?](#path-3-clone-to-new-machine)** - Clone to a new machine

---

## Path 1: Start Fresh

Perfect if you're new to dotfile management or starting from scratch.

### Step 1: Run the Wizard

```bash
heimdal wizard
```

### Step 2: Follow the Interactive Prompts

The wizard will guide you through:

**1. Setup Type Selection**
```
? What would you like to do?
  > Start fresh
    Import existing dotfiles
    Clone existing Heimdal repository
```

**2. Profile Name**
```
? What should we name this profile? (work-mac)
```
- Auto-generated based on hostname and OS
- You can customize it

**3. Dotfile Scanning**
```
Scanning for dotfiles...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% (234 files)

Found 234 dotfiles. Select which to track:
[x] .bashrc
[x] .zshrc
[x] .vimrc
[ ] .DS_Store (ignored)
```
- Uses interactive multi-select
- Pre-ignores common files (.git, .DS_Store, etc.)

**4. Package Detection**
```
Detecting installed packages...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% (12 found)

Found packages: git, vim, tmux, fzf, ripgrep, neovim...
```
- Scans Homebrew, APT, DNF, Pacman, MAS
- Automatically detects what you have installed

**5. Package Profile Selection** (Optional)
```
? Would you like to add a package profile?
  > None - Just use detected packages
    Minimal - Essential tools only
    Developer - Full development environment
    Web Dev - Modern web development
    Rust Dev - Rust ecosystem
    DevOps - Infrastructure tools
```

**6. Git Setup** (Optional)
```
? Set up Git sync?
  > Yes
    No

? Git remote URL? (https://github.com/yourusername/dotfiles.git)
```

### Step 3: Review Generated Configuration

The wizard creates `~/.dotfiles/heimdal.yaml`:

```yaml
global:
  dotfiles_dir: ~/.dotfiles
  ignore_patterns:
    - ".git"
    - ".DS_Store"
    - "*.swp"

package_sources:
  packages:
    - git
    - vim
    - tmux
    - fzf
    - ripgrep
    - neovim

profiles:
  work-mac:
    dotfiles:
      targets:
        - path: ~/.dotfiles/common
          stow: true
    packages:
      - docker
      - kubectl
```

### Step 4: Apply Configuration

```bash
cd ~/.dotfiles
heimdal apply
```

**What this does:**
- Creates symlinks for your dotfiles
- Installs missing packages
- Sets up Git repository (if configured)

### Done! 🎉

Your dotfiles are now managed by Heimdal.

**Next steps:**
- [Manage packages →](Package-Management)
- [Add more profiles →](Profile-System)
- [Use templates →](Template-System)

---

## Path 2: Import Existing Dotfiles

Perfect if you already have dotfiles managed by another tool.

### Supported Tools

Heimdal can automatically import from:
- **GNU Stow** - Detects `.stowrc` and directory structure
- **dotbot** - Parses `install.conf.yaml`
- **chezmoi** - Parses chezmoi naming conventions
- **yadm** - Imports yadm tracked files
- **homesick** - Converts castle structures
- **Manual setups** - Smart scanning and detection

### Step 1: Preview Import

First, preview what will be imported without making changes:

```bash
heimdal import --path ~/.dotfiles --preview
```

**Example output:**
```
Analyzing ~/.dotfiles...
Detected: GNU Stow

Preview of changes:
  
Files to import:
  ✓ bash/.bashrc → ~/.bashrc
  ✓ vim/.vimrc → ~/.vimrc
  ✓ tmux/.tmux.conf → ~/.tmux.conf
  
Packages detected:
  - git
  - vim
  - tmux
  
Configuration:
  - Stow compatibility: enabled
  - Backup strategy: backup existing files
```

### Step 2: Import with Wizard

```bash
heimdal wizard
```

Select "Import existing dotfiles":

```
? What would you like to do?
    Start fresh
  > Import existing dotfiles
    Clone existing Heimdal repository

? Where are your dotfiles? (~/.dotfiles)
> ~/.dotfiles

Analyzing directory structure...
✓ Detected GNU Stow setup

? Conflict resolution strategy?
  > Backup - Create backups of existing files
    Overwrite - Replace existing files
    Skip - Keep existing files
    Ask - Prompt for each conflict
```

### Step 3: Review and Confirm

The wizard will show you what will change and ask for confirmation.

### Step 4: Apply

```bash
heimdal apply
```

### Maintaining Compatibility

Heimdal maintains compatibility with your original tool:

**For Stow users:**
- `.stowrc` is preserved
- Stow directory structure maintained
- You can still use `stow` commands

**For dotbot users:**
- Original `install.conf.yaml` preserved
- Heimdal config generated alongside it

---

## Path 3: Clone to New Machine

Perfect if you already have Heimdal set up and want to use it on a new machine.

### Step 1: Clone Your Dotfiles Repository

```bash
git clone https://github.com/yourusername/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
```

### Step 2: View Available Profiles

```bash
heimdal profile list
```

**Output:**
```
Available profiles:
  - work (active on work-mac)
  - personal
  - server
```

### Step 3: Select Profile

If you have multiple profiles, switch to the one for this machine:

```bash
heimdal profile switch personal
```

Or use the wizard to select:

```bash
heimdal wizard
# Select "Clone existing Heimdal repository"
```

### Step 4: Apply Configuration

```bash
heimdal apply
```

**What this does:**
- Installs all packages defined in the profile
- Creates symlinks for dotfiles
- Applies templates with machine-specific variables
- Syncs secrets from keychain (if configured)

### Step 5: Verify

```bash
heimdal status
```

**Output:**
```
Profile: personal
Status: ✓ Applied
Last sync: 2 minutes ago

Packages: 15 installed, 0 outdated
Dotfiles: 23 symlinked, 0 conflicts
```

### Done! 🎉

Your environment is now configured.

---

## Common First Commands

After setup, here are the most common things you'll do:

### Check Status

```bash
heimdal status
```

### Install a Package

```bash
heimdal packages search neovim
heimdal packages install neovim
```

### Add a Dotfile

```bash
# 1. Add file to your dotfiles directory
cp ~/.zshrc ~/.dotfiles/zsh/.zshrc

# 2. Remove original (Heimdal will symlink it)
rm ~/.zshrc

# 3. Apply to create symlink
heimdal apply
```

### Sync Changes

```bash
# Pull changes from remote
heimdal sync pull

# Push local changes
heimdal sync push

# Or just sync (pull + push)
heimdal sync
```

### Switch Profiles

```bash
heimdal profile switch work
heimdal apply
```

### Preview Changes (Dry Run)

```bash
heimdal apply --dry-run
```

---

## What's Next?

Now that Heimdal is set up, explore these features:

### Essential Guides
- [Package Management](Package-Management) - Search, install, and manage packages
- [Dotfile Management](Dotfile-Management) - Add and organize dotfiles
- [Profile System](Profile-System) - Create profiles for different machines
- [Git Sync](Git-Sync) - Keep configurations in sync

### Advanced Features
- [Template System](Template-System) - Use variables in configs
- [Secret Management](Secret-Management) - Store secrets securely
- [Hooks System](Hooks-System) - Run scripts on events
- [Configuration Reference](Configuration) - Complete config documentation

### Getting Help
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [CLI Reference](CLI-Reference) - All commands documented
- [GitHub Discussions](https://github.com/limistah/heimdal/discussions) - Ask questions

---

## Example Workflow

Here's a typical workflow after initial setup:

```bash
# 1. Make changes to your dotfiles
vim ~/.dotfiles/vim/.vimrc

# 2. Preview changes
heimdal apply --dry-run

# 3. Apply changes
heimdal apply

# 4. Test that everything works
source ~/.zshrc

# 5. Commit and push
cd ~/.dotfiles
git add .
git commit -m "Update vim config"
git push

# OR use Heimdal's sync
heimdal sync
```

---

## Troubleshooting Quick Start

### Wizard exits with error

**Check heimdal version:**
```bash
heimdal --version
```

**Check permissions:**
```bash
ls -la ~/.dotfiles
```

### Import doesn't detect my tool

**Manually specify:**
```bash
heimdal import --path ~/.dotfiles --format stow
```

**Supported formats:**
- `stow`
- `dotbot`
- `chezmoi`
- `yadm`
- `homesick`

### Conflicts during apply

**View conflicts:**
```bash
heimdal status --verbose
```

**Resolve manually:**
```bash
# Backup conflicting file
mv ~/.bashrc ~/.bashrc.backup

# Re-apply
heimdal apply
```

**Or use conflict resolution:**
```bash
heimdal apply --conflict backup
```

---

**Setup complete?** → [Learn about Package Management](Package-Management)

**Having issues?** → [Troubleshooting Guide](Troubleshooting)

**Want more control?** → [Configuration Reference](Configuration)
