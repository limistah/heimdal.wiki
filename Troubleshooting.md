# Troubleshooting

Common issues and solutions for Heimdal.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Errors](#configuration-errors)
- [Package Installation](#package-installation)
- [Symlink Problems](#symlink-problems)
- [Git Sync Issues](#git-sync-issues)
- [Secret Management](#secret-management)
- [Template Rendering](#template-rendering)
- [State Issues](#state-issues)
- [Getting More Help](#getting-more-help)

---

## Installation Issues

### Heimdal Command Not Found

**Problem:** `heimdal: command not found` after installation

**macOS (Homebrew):**
```bash
brew list | grep heimdal
brew reinstall limistah/tap/heimdal
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Cargo:**
```bash
ls ~/.cargo/bin/heimdal
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Verify:**
```bash
which heimdal
heimdal --version
```

### Permission Denied Running Heimdal

```bash
chmod +x ~/.cargo/bin/heimdal
```

---

## Configuration Errors

### Invalid YAML Syntax

**Problem:** `Error parsing heimdal.yaml: invalid YAML`

YAML uses spaces for indentation — never tabs:

```yaml
# Wrong: tab characters
heimdal:
	version: "1"

# Correct: 2 spaces
heimdal:
  version: "1"
```

Validate:
```bash
heimdal validate --config heimdal.yaml
```

### Profile Not Found

**Problem:** `Profile 'xyz' not found`

```bash
heimdal profile list
```

Check spelling in `heimdal.yaml` — the profile name must match exactly.

### Missing Required Fields

**Problem:** `Missing required field 'version'`

```yaml
# Correct minimal config
heimdal:
  version: "1"     # required

profiles:
  default:         # at least one profile required
    dotfiles:
      - .vimrc
```

### Parent Profile Not Found

**Problem:** `Parent profile 'base' not found`

```yaml
profiles:
  base:              # parent must be defined
    packages:
      common: [git]

  work:
    extends: base    # references existing parent
```

---

## Package Installation

### Package Not Found

```bash
# Search with native PM to find the correct name
heimdal packages search <query>
brew search <name>
apt-cache search <name>
```

### Package Manager Not Found

```bash
which brew       # or apt-get, dnf, pacman, apk
```

Install Homebrew on macOS if missing:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### Permission Denied Installing Package

**APT/DNF/Pacman/APK (Linux):** These need administrator rights. Run `heimdal apply` as your normal user — Heimdal asks for your password once, before installing, and runs these package managers through `sudo` itself. If the prompt was cancelled or the run wasn't interactive (e.g. auto-sync), those packages are reported as failed; run `sudo -v` and apply again.

### Password Prompt Missing or Apply Seems Hung

Older versions ran installs behind the progress bar, so a `sudo` prompt from a package (often a Homebrew cask with a `.pkg` installer) was drawn over and the run looked frozen. Upgrade Heimdal — it now asks for the password up front and installs can't wait on hidden prompts. As a workaround on old versions, run `sudo -v` immediately before `heimdal apply`.

### "Running Homebrew as root is extremely dangerous"

Every Homebrew package fails with this when `heimdal apply` is run with `sudo`. Run it without `sudo`. Current versions also detect `sudo` and run Homebrew as your user.

### Seeing Why Packages Failed

```bash
heimdal packages report --failed     # failures with their error messages
```

The full output of every failed install from the last run is in `~/.heimdal/logs/install-<timestamp>.log`.

**Homebrew (macOS):**
```bash
brew doctor
sudo chown -R $(whoami) /usr/local/Cellar
```

### Package Already Installed Warning

This is informational — Heimdal skips packages that are already installed. It is not an error.

---

## Symlink Problems

### File Already Exists at Target

**Problem:** Heimdal exits with a conflict error for `~/.vimrc`

```bash
# Option 1: back up conflicting files and proceed
heimdal apply --backup

# Option 2: force-overwrite
heimdal apply --force

# Option 3: manually resolve
mv ~/.vimrc ~/.vimrc.bak
heimdal apply
```

### Permission Denied Creating Symlink

```bash
ls -la ~/
chmod 755 ~/

# If the file is owned by root:
sudo chown $(whoami) ~/.vimrc
```

### Broken Symlinks

**Problem:** A symlink points to a file that no longer exists.

```bash
# Find broken symlinks in home
find ~ -maxdepth 2 -type l ! -exec test -e {} \; -print

# Remove them
find ~ -maxdepth 2 -type l ! -exec test -e {} \; -delete

# Reapply
heimdal apply
```

---

## Git Sync Issues

### Authentication Failed

```bash
# Test SSH connection
ssh -T git@github.com

# Generate a new key if needed
ssh-keygen -t ed25519 -C "you@example.com"
# Add the public key at https://github.com/settings/keys
```

### Merge Conflicts

**Problem:** `Merge conflict in .vimrc` after `heimdal sync` or `git pull`

```bash
# Edit the conflicted file and remove conflict markers
vim .vimrc
# <<<<<<< HEAD
# =======
# >>>>>>> origin/main

# Mark resolved
git add .vimrc
git commit

# Apply
heimdal apply
```

**Keep local version:**
```bash
git checkout --ours .vimrc
git add .vimrc
git commit
```

**Keep remote version:**
```bash
git checkout --theirs .vimrc
git add .vimrc
git commit
```

### Push Rejected

```bash
git pull
git push
# or:
git pull --rebase
git push
```

### Detached HEAD State

```bash
# Create a branch to save your current state
git checkout -b recovery-branch

# Or return to main
git checkout main
```

---

## Secret Management

### Cannot Store Secret on Linux

**Problem:** `Failed to store secret. Note: On Linux, you may need a running keyring.`

```bash
sudo apt-get install gnome-keyring
gnome-keyring-daemon --start
export $(gnome-keyring-daemon --start)
# Add the export to ~/.bashrc to run automatically on login
```

### Secret Not Found

```bash
heimdal secret list
heimdal secret add api_key --value "your_value"
```

### macOS Prompts for Password on Every Access

This is normal OS security. Click "Always Allow" in the prompt, or grant terminal access in **System Settings → Privacy & Security**.

### Template Renders `{{ secrets.NAME }}` as Literal Text

The secret hasn't been added on this machine:

```bash
heimdal secret add NAME --value "..."
heimdal apply
```

---

## Template Rendering

### Variable Appears as Literal Text in Output

Undefined variables are preserved as-is. The variable is not defined for the current profile.

```bash
# Check what variables are available
heimdal template variables

# Preview the rendered output
heimdal template preview <src>
```

Then add the variable to the `vars:` section of the template entry in `heimdal.yaml`.

### Template Not Rendered

- Verify the file ends in `.tmpl`
- Verify `src` and `dest` are listed under `templates:` in the active profile
- Run `heimdal template list` to confirm the template is registered
- Check that the correct profile is active: `heimdal profile current`

---

## State Issues

### State File Location

The state file is at `~/.heimdal/state.json` — it is **not** inside your dotfiles directory and should not be committed.

### Stuck State Lock

```bash
heimdal state lock-info           # inspect the lock
heimdal state unlock --force      # release a stuck lock (--force is required)
```

### Configuration Drift

If the system has diverged from what Heimdal recorded:

```bash
heimdal state check-drift
```

### Reset State and Reapply

If state is corrupted and you need to start fresh:

```bash
# Back up first
cp ~/.heimdal/state.json ~/.heimdal/state.json.bak

# Remove state
rm ~/.heimdal/state.json

# Reapply from config
heimdal apply --force
```

---

## Getting More Help

### Enable Verbose Logging

```bash
heimdal apply --verbose
heimdal sync --verbose
```

### Report Issues

1. Check [existing issues](https://github.com/limistah/heimdal/issues)
2. Open a new issue with:
   - `heimdal --version`
   - OS: `uname -a`
   - Sanitized `heimdal.yaml`
   - Full error message
   - Steps to reproduce
3. [Ask in Discussions](https://github.com/limistah/heimdal/discussions)

## Next Steps

- [FAQ](FAQ) — Frequently asked questions
- [Commands Overview](Commands-Overview) — All commands
- [Quick Start](Quick-Start) — Get started guide
