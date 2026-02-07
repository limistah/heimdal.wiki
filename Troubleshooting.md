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
- [Performance Issues](#performance-issues)

## Installation Issues

### Heimdal Command Not Found

**Problem:** `heimdal: command not found` after installation

**Solutions:**

**On macOS (Homebrew):**
```bash
# Check if installed
brew list | grep heimdal

# Reinstall if needed
brew reinstall heimdal

# Add to PATH
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**On Linux (Cargo):**
```bash
# Check cargo bin path
ls ~/.cargo/bin/heimdal

# Add to PATH
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Verify:**
```bash
which heimdal
heimdal --version
```

### Permission Denied

**Problem:** `Permission denied` when running heimdal

**Solution:**
```bash
# Make executable
chmod +x ~/.cargo/bin/heimdal

# Or reinstall
cargo install --force heimdal
```

### Rust/Cargo Not Found

**Problem:** `cargo: command not found` during installation

**Solution:**
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Restart shell
source $HOME/.cargo/env

# Try again
cargo install heimdal
```

## Configuration Errors

### Invalid YAML Syntax

**Problem:** `Error parsing heimdal.yaml: invalid YAML`

**Solutions:**

**Check indentation (spaces, not tabs):**
```yaml
# ❌ Wrong: tabs
heimdal:
	version: "1.0"

# ✅ Correct: 2 spaces
heimdal:
  version: "1.0"
```

**Validate with online tool:**
```bash
# Copy your config to https://www.yamllint.com/
cat heimdal.yaml
```

**Use heimdal validate:**
```bash
heimdal validate --config heimdal.yaml
```

### Profile Not Found

**Problem:** `Profile 'xyz' not found`

**Solutions:**

**List available profiles:**
```bash
heimdal profiles
```

**Check spelling in heimdal.yaml:**
```yaml
profiles:
  work-laptop:    # ← Must match exactly
    sources: [...]
```

**Apply with correct profile:**
```bash
heimdal apply --profile work-laptop
```

### Missing Required Fields

**Problem:** `Missing required field 'version'`

**Solution:**
```yaml
# Add required fields
heimdal:
  version: "1.0"        # ← Required
  repo: "git@github..." # ← Required for sync

profiles:
  default:              # ← At least one profile required
    sources: [...]
```

### Parent Profile Not Found

**Problem:** `Parent profile 'base' not found`

**Solution:**
```yaml
# Ensure parent exists before child
profiles:
  base:               # ← Parent must exist
    sources: [...]
  
  work:
    extends: base     # ← Can reference parent
    sources: [...]
```

## Package Installation

### Package Not Found

**Problem:** `Package 'xyz' not found in database`

**Solutions:**

**Search for correct name:**
```bash
heimdal packages search xyz
```

**Update package database:**
```bash
heimdal packages update
heimdal packages search xyz
```

**Check available packages:**
```bash
heimdal packages list-groups
```

### Permission Denied Installing Package

**Problem:** `Permission denied` when installing package

**Solutions:**

**Use sudo for system packages:**
```bash
# APT (Debian/Ubuntu)
sudo apt-get install package-name

# Or let Heimdal handle it
heimdal apply  # Will prompt for sudo when needed
```

**Check Homebrew permissions (macOS):**
```bash
# Fix Homebrew permissions
sudo chown -R $(whoami) /usr/local/Cellar
brew doctor
```

### Package Already Installed

**Problem:** `Package 'vim' is already installed`

**Solution:**
```bash
# This is just a warning, not an error
# Heimdal will skip installation

# Or remove and reinstall
heimdal packages remove vim
heimdal packages add vim
```

### Homebrew Not Installed

**Problem:** `Homebrew not found` on macOS

**Solution:**
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add to PATH
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Try again
heimdal apply
```

## Symlink Problems

### Symlink Already Exists

**Problem:** `Target already exists and is not a symlink`

**Solutions:**

**Backup and retry:**
```bash
# Manual backup
cp ~/.vimrc ~/.vimrc.backup
heimdal apply

# Or use force
heimdal apply --force backup
```

**Check what exists:**
```bash
ls -la ~/.vimrc
# If it's a regular file, back it up
# If it's already a symlink, check target
readlink ~/.vimrc
```

### Permission Denied Creating Symlink

**Problem:** `Permission denied when creating symlink for .vimrc`

**Solutions:**

**Check target directory permissions:**
```bash
ls -la ~/
chmod 755 ~/
```

**Check if target is owned by different user:**
```bash
ls -la ~/.vimrc
# If owned by root:
sudo chown $(whoami) ~/.vimrc
```

### Broken Symlinks

**Problem:** Symlink points to non-existent file

**Solutions:**

**Find broken symlinks:**
```bash
find ~ -maxdepth 1 -type l ! -exec test -e {} \; -print
```

**Remove broken symlinks:**
```bash
find ~ -maxdepth 1 -type l ! -exec test -e {} \; -delete
```

**Reapply configuration:**
```bash
heimdal apply
```

### .stowrc Not Found

**Problem:** `use_stowrc=true but .stowrc not found`

**Solutions:**

**Create .stowrc:**
```bash
cd ~/dotfiles
cat > .stowrc << 'EOF'
--target=$HOME
--dotfiles
--no-folding
--ignore=\.git
--ignore=README\.md
EOF
```

**Or disable stowrc:**
```yaml
profiles:
  default:
    dotfiles:
      use_stowrc: false
      symlink_all: true
```

## Git Sync Issues

### Authentication Failed

**Problem:** `Authentication failed` when pushing/pulling

**Solutions:**

**Check SSH key:**
```bash
# Test connection
ssh -T git@github.com

# If fails, generate key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add to GitHub
cat ~/.ssh/id_ed25519.pub
# Copy and add at https://github.com/settings/keys
```

**Use HTTPS with token:**
```bash
# Change to HTTPS
git remote set-url origin https://github.com/user/dotfiles.git

# Create personal access token at:
# https://github.com/settings/tokens
```

### Merge Conflicts

**Problem:** `Merge conflict in .vimrc`

**Solutions:**

**View conflict:**
```bash
cat .vimrc
# Look for:
# <<<<<<< HEAD
# =======
# >>>>>>> remote
```

**Resolve manually:**
```bash
vim .vimrc
# Remove conflict markers
# Keep desired changes
git add .vimrc
git rebase --continue
```

**Or choose strategy:**
```bash
# Keep local
git checkout --ours .vimrc
git add .vimrc

# Keep remote
git checkout --theirs .vimrc
git add .vimrc
```

### Push Rejected

**Problem:** `Updates were rejected because the tip of your current branch is behind`

**Solutions:**

**Pull first:**
```bash
heimdal pull
heimdal push
```

**Rebase:**
```bash
heimdal pull --rebase
heimdal push
```

**Force push (dangerous!):**
```bash
# Only if you're sure
heimdal push --force
```

### Detached HEAD State

**Problem:** `You are in 'detached HEAD' state`

**Solutions:**

**Create branch from current state:**
```bash
git checkout -b recovery-branch
```

**Or return to main:**
```bash
git checkout main
```

## Secret Management

### Cannot Store Secret (Linux)

**Problem:** `Failed to store secret. Note: On Linux, you may need to install and run gnome-keyring`

**Solutions:**

**Install keyring:**
```bash
# Ubuntu/Debian
sudo apt-get install gnome-keyring

# Fedora
sudo dnf install gnome-keyring

# Arch
sudo pacman -S gnome-keyring
```

**Start daemon:**
```bash
gnome-keyring-daemon --start
```

**Set environment variables:**
```bash
export $(gnome-keyring-daemon --start)
echo "export $(gnome-keyring-daemon --start)" >> ~/.bashrc
```

### Secret Not Found

**Problem:** `Failed to retrieve secret 'api_key'`

**Solutions:**

**List secrets:**
```bash
heimdal secret list
```

**Set if missing:**
```bash
heimdal secret set api_key "your_value"
```

**Check keychain access (macOS):**
```bash
# Open Keychain Access app
open "/Applications/Utilities/Keychain Access.app"
# Search for "heimdal"
```

### Permission Denied (macOS)

**Problem:** macOS prompts for password when accessing secret

**Solution:**

This is normal security behavior. Options:

1. **Enter password** when prompted
2. **Click "Always Allow"** to avoid future prompts
3. **Grant terminal access** in System Preferences → Security & Privacy

## Template Rendering

### Undefined Variable

**Problem:** `Template contains undefined variables: user_email`

**Solutions:**

**Add variable to config:**
```yaml
profiles:
  work:
    templates:
      variables:
        user_email: "john@company.com"  # ← Add missing variable
```

**Or use secret:**
```bash
heimdal secret set user_email "john@company.com"
# Reference as: {{ secrets.user_email }}
```

**Check available variables:**
```bash
heimdal template vars
```

### Template Not Rendering

**Problem:** Template file exists but isn't rendered

**Solutions:**

**Check file extension:**
```bash
# Must end with .tmpl
ls -la dotfiles/
mv .gitconfig .gitconfig.tmpl
```

**Render manually:**
```bash
heimdal template render .gitconfig.tmpl
```

**Check template syntax:**
```bash
# Verify {{ }} syntax
cat .gitconfig.tmpl
```

## Performance Issues

### Slow Apply

**Problem:** `heimdal apply` takes too long

**Solutions:**

**Check package database cache:**
```bash
heimdal packages cache-info
# If old, update
heimdal packages update
```

**Reduce packages:**
```yaml
# Split large profiles
profiles:
  base:
    sources:
      - packages  # Core only
  
  full:
    extends: base
    sources:
      - name: homebrew
        packages: [...]  # Additional
```

**Use dry-run to diagnose:**
```bash
time heimdal apply --dry-run --verbose
```

### High Memory Usage

**Problem:** Heimdal using too much memory

**Solutions:**

**Update to latest version:**
```bash
cargo install --force heimdal
```

**Clear package cache:**
```bash
heimdal packages cache-clear
heimdal packages update
```

## Getting More Help

### Enable Verbose Logging

```bash
heimdal apply --verbose
heimdal sync --verbose
```

### Check Logs

```bash
# macOS
tail -f ~/Library/Logs/heimdal.log

# Linux
tail -f ~/.local/share/heimdal/heimdal.log
```

### Report Issues

If you can't resolve the issue:

1. **Check existing issues:** https://github.com/limistah/heimdal/issues
2. **Create new issue** with:
   - Heimdal version: `heimdal --version`
   - OS and version: `uname -a`
   - Config file (sanitized)
   - Full error message
   - Steps to reproduce

3. **Ask in discussions:** https://github.com/limistah/heimdal/discussions

## Quick Fixes

### Nuclear Option - Reset Everything

**⚠️  WARNING: This will delete all Heimdal state**

```bash
# Backup first!
cp -r ~/.config/heimdal ~/.config/heimdal.backup
cp -r ~/dotfiles ~/dotfiles.backup

# Remove state
rm -rf ~/.config/heimdal
rm -rf ~/.local/share/heimdal

# Re-initialize
cd ~/dotfiles
heimdal wizard
```

### Force Reapply

```bash
# Remove state and reapply
rm -rf ~/.local/share/heimdal/state
heimdal apply --force
```

### Clear All Caches

```bash
# Package cache
heimdal packages cache-clear

# State cache
rm -rf ~/.local/share/heimdal/cache

# Reapply
heimdal apply
```

## Next Steps

- **[FAQ](FAQ)** - Frequently asked questions
- **[Commands Overview](Commands-Overview)** - All commands
- **[Quick Start](Quick-Start)** - Get started guide
- **[GitHub Issues](https://github.com/limistah/heimdal/issues)** - Report bugs
