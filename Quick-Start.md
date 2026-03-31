# Quick Start

Get started with Heimdal. This guide walks you through initial setup for the three most common scenarios.

## Prerequisites

Make sure Heimdal is installed. If not, see the [Installation Guide](Installation).

```bash
heimdal --version
```

## Three Setup Paths

Choose the path that matches your situation:

1. **[New to dotfiles?](#path-1-start-fresh)** — Start from scratch
2. **[Have existing dotfiles?](#path-2-import-existing-dotfiles)** — Import from Stow, dotbot, chezmoi, yadm, or homesick
3. **[Have Heimdal already?](#path-3-clone-to-a-new-machine)** — Set up on a new machine from your existing repo

---

## Path 1: Start Fresh

### Step 1: Run the Wizard

```bash
heimdal wizard
```

### Step 2: Follow the Interactive Prompts

**1. Setup type:**
```
? What would you like to do?
  > Start fresh
    Import existing dotfiles
    Clone existing Heimdal repository
```

**2. Profile name** — auto-suggested from hostname/OS, can be customized.

**3. Dotfile selection** — the wizard scans for dotfiles and lets you pick which to track.

**4. Git setup (optional):**
```
? Set up Git sync? > Yes / No
? Git remote URL? (git@github.com:yourusername/dotfiles.git)
```

### Step 3: Review Generated Configuration

The wizard creates `heimdal.yaml` in your dotfiles directory:

```yaml
heimdal:
  version: "1"
  repo: "git@github.com:yourusername/dotfiles.git"

profiles:
  work-mac:
    packages:
      homebrew: [git, vim, tmux]
    dotfiles:
      - .vimrc
      - .zshrc
```

### Step 4: Apply Configuration

```bash
cd ~/.dotfiles
heimdal apply
```

This installs packages, creates symlinks, and renders any templates.

### Step 5: Validate

```bash
heimdal validate
```

**Done.** Your dotfiles are now managed by Heimdal.

**Next steps:**
- [Manage packages](Package-Management)
- [Add profiles](Profile-System)
- [Use templates](Template-System)

---

## Path 2: Import Existing Dotfiles

### Supported Tools

Heimdal auto-detects the source tool from marker files:

| Marker file | Detected tool |
|-------------|--------------|
| `.stowrc` | GNU Stow |
| `install.conf.yaml` | dotbot |
| `.chezmoiroot` | chezmoi |
| `.yadm/` directory | yadm |
| `home/` castle structure | homesick |

### Step 1: Preview the Import

See what would be imported without making changes:

```bash
heimdal import --path ~/.dotfiles --preview
```

### Step 2: Import

```bash
# Auto-detect source tool
heimdal import --path ~/.dotfiles

# Force a specific tool
heimdal import --path ~/.dotfiles --from stow
heimdal import --path ~/.dotfiles --from dotbot
heimdal import --path ~/.dotfiles --from chezmoi
heimdal import --path ~/.dotfiles --from yadm
heimdal import --path ~/.dotfiles --from homesick
```

Heimdal generates a `heimdal.yaml` alongside your existing configuration.

### Step 3: Apply

```bash
heimdal apply
```

### Import Doesn't Detect My Tool

Manually specify with `--from`:

```bash
heimdal import --path ~/.dotfiles --from stow
```

---

## Path 3: Clone to a New Machine

### Step 1: Initialize with Your Repository

```bash
heimdal init --repo git@github.com:yourusername/dotfiles.git --profile personal
```

This clones the repository and activates the specified profile. Or clone manually:

```bash
git clone git@github.com:yourusername/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
heimdal profile switch personal
```

### Step 2: Apply Configuration

```bash
heimdal apply
```

This installs packages, creates symlinks, and renders templates.

### Step 3: Set Machine-Specific Secrets

Secrets are per-machine and must be set on each new machine:

```bash
heimdal secret add github_token --value "ghp_..."
heimdal secret add api_key
# Enter value: [hidden prompt]
```

Re-apply to render templates that use the secrets:

```bash
heimdal apply
```

### Step 4: Verify

```bash
heimdal status
```

---

## Common Commands After Setup

### Check Status

```bash
heimdal status
```

### Add a Package

```bash
heimdal packages search neovim
heimdal packages add neovim --manager homebrew
```

### Add a Dotfile

```bash
# Move the file into your dotfiles directory
cp ~/.zshrc ~/.dotfiles/.zshrc
rm ~/.zshrc

# Apply to create the symlink
heimdal apply
```

### Sync Across Machines

```bash
# Pull remote changes and apply
heimdal sync

# Commit local changes and push
heimdal commit -m "Update vim config" --push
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

## Typical Workflow

```bash
# 1. Make changes to dotfiles
vim ~/.dotfiles/.vimrc

# 2. Preview changes
heimdal apply --dry-run

# 3. Apply changes
heimdal apply

# 4. Test
source ~/.zshrc

# 5. Commit and push
heimdal commit -m "Update vim config" --push
```

---

## Troubleshooting Quick Start

### Wizard exits with error

```bash
# Check version
heimdal --version

# Check permissions on dotfiles directory
ls -la ~/.dotfiles
```

### Conflicts During Apply

```bash
# Backup conflicting files and proceed
heimdal apply --backup

# Or force-overwrite
heimdal apply --force
```

### Import Doesn't Detect My Tool

```bash
heimdal import --path ~/.dotfiles --from stow   # or dotbot, chezmoi, yadm, homesick
```

---

**Setup complete?** [Learn about Package Management](Package-Management)

**Having issues?** [Troubleshooting Guide](Troubleshooting)

**Want more control?** [Configuration Reference](Configuration)
