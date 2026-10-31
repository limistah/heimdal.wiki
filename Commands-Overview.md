# Commands Overview

Complete reference of all Heimdal CLI commands.

## Table of Contents

- [Command Categories](#command-categories)
- [Setup Commands](#setup-commands)
- [Configuration Management](#configuration-management)
- [Package Management](#package-management)
- [Git Operations](#git-operations)
- [Profile Management](#profile-management)
- [Template Management](#template-management)
- [Secret Management](#secret-management)
- [Encryption Key Management](#encryption-key-management)
- [History Sync](#history-sync)
- [macOS Defaults Sync](#macos-defaults-sync)
- [State Management](#state-management)
- [Automation](#automation)
- [Global Flags](#global-flags)

## Command Categories

| Category | Commands | Purpose |
|----------|----------|---------|
| **Setup** | `wizard`, `init`, `import` | Initial setup and migration |
| **Configuration** | `apply`, `validate`, `rollback` | Manage configuration |
| **Packages** | `packages` | Manage packages via heimdal.yaml |
| **Git Sync** | `sync`, `commit`, `status`, `diff` | Version control |
| **Profiles** | `profile` | Switch and manage profiles |
| **Templates** | `template` | Preview and inspect templates |
| **Secrets** | `secret` | Manage sensitive data |
| **Encryption** | `key` | Bifrost key management |
| **History** | `history` | Cross-machine shell history sync |
| **Defaults** | `defaults` | macOS preferences export/import/sync (macOS only) |
| **State** | `state` | Inspect and manage state |
| **Automation** | `auto-sync` | Background sync |

> Heimdal does not provide `push`, `pull`, `branch`, or `remote` commands. Use native Git commands for those operations. Heimdal provides `commit` (auto-message, optional push), `sync` (pull + apply), and `status` (dotfiles-aware).

---

## Setup Commands

### `heimdal wizard`

Interactive setup wizard. Offers three flows:

1. **Fresh setup** — scan your system and generate `heimdal.yaml`
2. **Import existing** — migrate from Stow, dotbot, chezmoi, yadm, or homesick
3. **Clone existing repo** — set up Heimdal on a new machine from your dotfiles repo

```bash
heimdal wizard
```

### `heimdal init`

Initialize Heimdal on a new machine with an existing configuration repository.

```bash
heimdal init --repo git@github.com:user/dotfiles.git --profile default
```

**Options:**

| Flag | Description |
|------|-------------|
| `--repo <url>` | Git repository URL to clone |
| `--profile <name>` | Profile to activate after init |

### `heimdal import`

Import configuration from an existing dotfile manager.

```bash
heimdal import [--path <dir>] [--from stow|dotbot|chezmoi|yadm|homesick] [--preview]
```

**Options:**

| Flag | Description |
|------|-------------|
| `--path <dir>` | Path to existing dotfiles directory |
| `--from <tool>` | Force a specific source format (auto-detected if omitted) |
| `--preview` | Show what would be imported without making changes |

**Auto-detection:** Heimdal detects the source tool from marker files:
- `.stowrc` → stow
- `install.conf.yaml` → dotbot
- `.chezmoiroot` → chezmoi
- `.yadm/` directory → yadm
- `home/` castle structure → homesick

---

## Configuration Management

### `heimdal apply`

Apply configuration: install packages, create symlinks, render templates, run hooks.

```bash
heimdal apply [--dry-run] [--force] [--backup] [--dotfiles-only] [--packages-only]
```

**Options:**

| Flag | Description |
|------|-------------|
| `--dry-run` | Show what would be done without modifying anything |
| `--force` | Overwrite conflicting files/symlinks |
| `--backup` | Back up conflicting files before symlinking |
| `--dotfiles-only` | Skip package installation, only manage symlinks and templates |
| `--packages-only` | Skip symlinks and templates, only install packages |

**Conflict behavior:** If a file already exists at a symlink target, Heimdal exits with an error unless `--force` or `--backup` is specified.

**Git submodules:** Before anything else, apply checks out any uninitialized git submodules in the dotfiles repo (`git submodule update --init --recursive`), so dotfiles kept in submodules (e.g. oh-my-zsh, tmuxifier) exist before they're linked or sourced.

**Passwords:** Run apply as your normal user, not with `sudo`. If any package needs administrator rights, Heimdal asks for your password once, before installing. See [Administrator Passwords](Package-Management#administrator-passwords-sudo).

**Install report:** After installing, apply prints a summary (installed / already installed / failed) and records it for `heimdal packages report`; full error output goes to `~/.heimdal/logs/`.

**macOS defaults:** When `defaults.enabled: true` in `heimdal.yaml`, apply automatically exports macOS preference domains after the templates stage. See [macOS Defaults Sync](macOS-Defaults-Sync).

### `heimdal validate`

Validate `heimdal.yaml` configuration file.

```bash
heimdal validate [--config <path>]
```

**Options:**

| Flag | Description |
|------|-------------|
| `--config <path>` | Path to config file (default: `heimdal.yaml` in current directory) |

Checks: YAML syntax, required fields, valid profile `extends` references, hook syntax.

### `heimdal rollback`

Roll back to a previous configuration state.

```bash
heimdal rollback [target] [--dry-run]
```

**Options:**

| Argument/Flag | Description |
|---------------|-------------|
| `[target]` | Commit hash or tag to roll back to (default: previous commit) |
| `--dry-run` | Preview rollback without applying |

---

## Package Management

### `heimdal packages`

Manage packages. All changes update `heimdal.yaml` directly.

```bash
heimdal packages <action> [options]
```

#### `packages add`

Add a package to the config and install it.

```bash
heimdal packages add <name> [--manager <pm>] [--no-install]
```

| Flag | Description |
|------|-------------|
| `--manager <pm>` | Package manager key (e.g., `homebrew`, `apt`, `common`) |
| `--no-install` | Add to config without installing immediately |

#### `packages remove`

Remove a package from the config.

```bash
heimdal packages remove <name> [--no-uninstall]
```

| Flag | Description |
|------|-------------|
| `--no-uninstall` | Remove from config only; do not uninstall from the system |

#### `packages list`

List packages defined in the current profile's config.

```bash
heimdal packages list [--installed]
```

| Flag | Description |
|------|-------------|
| `--installed` | Show only packages that are currently installed on the system |

#### `packages search`

Search for packages using the native package manager.

```bash
heimdal packages search <query>
```

Shells out to: `brew search`, `apt-cache search`, `dnf search`, `pacman -Ss`, or `apk search`. If the native PM is not available on the current OS, Heimdal shows the command to run manually.

There is no local package database — results come directly from the native tool.

#### `packages info`

Show package information using the native package manager.

```bash
heimdal packages info <name>
```

Shells out to the native PM's info command (e.g., `brew info`, `apt show`).

#### `packages report`

Show what the last `heimdal apply` installed, skipped (already installed) and failed, with each failure's error message.

```bash
heimdal packages report [--failed] [--json]
```

| Flag | Description |
|------|-------------|
| `--failed` | Show only failed packages |
| `--json` | Print the report as JSON |

The complete output of each failed install is in the log file named at the bottom of the report (`~/.heimdal/logs/install-<timestamp>.log`). See [Install Report](Package-Management#install-report).

---

## Git Operations

### `heimdal status`

Show the current status of dotfiles and the Git repository.

```bash
heimdal status
```

Shows: repository path, current branch, modified files, untracked files, symlink status.

### `heimdal diff`

Show changes in the dotfiles repository compared to the last commit.

```bash
heimdal diff
```

### `heimdal commit`

Stage all changes and commit to the dotfiles repository.

```bash
heimdal commit [-m "msg"] [--push]
```

| Flag | Description |
|------|-------------|
| `-m "msg"` | Commit message (auto-generated if omitted) |
| `--push` | Push to remote after committing |

### `heimdal sync`

Pull changes from the remote repository and apply configuration.

```bash
heimdal sync [--dry-run]
```

| Flag | Description |
|------|-------------|
| `--dry-run` | Show what would be synced without making changes |

Steps: pull from remote → resolve conflicts → `heimdal apply` (which first checks out any new git submodules).

> To push local changes, use `heimdal commit --push` or `git push`.

---

## Profile Management

### `heimdal profile switch`

Switch the active profile.

```bash
heimdal profile switch <name>
```

After switching, run `heimdal apply` to apply the new profile.

### `heimdal profile list`

List all profiles defined in `heimdal.yaml`.

```bash
heimdal profile list
```

### `heimdal profile show`

Show a profile's configuration.

```bash
heimdal profile show [name] [--resolved]
```

| Flag | Description |
|------|-------------|
| `[name]` | Profile name (defaults to active profile) |
| `--resolved` | Show the profile after inheritance is applied |

### `heimdal profile current`

Show the currently active profile.

```bash
heimdal profile current
```

### `heimdal profile create`

Create a new profile.

```bash
heimdal profile create <name> [--extends <base>]
```

### `heimdal profile clone`

Clone an existing profile to a new name.

```bash
heimdal profile clone <source> <dest>
```

### `heimdal profile diff`

Compare two profiles.

```bash
heimdal profile diff [profile1] <profile2>
```

If `profile1` is omitted, compares the active profile against `profile2`.

---

## Template Management

### `heimdal template preview`

Preview a rendered template without writing it to disk.

```bash
heimdal template preview <src> [--profile <name>]
```

| Flag | Description |
|------|-------------|
| `<src>` | Template file path |
| `--profile <name>` | Profile to use for variable resolution (default: active profile) |

### `heimdal template list`

List all templates defined in the current profile.

```bash
heimdal template list
```

### `heimdal template variables`

List all variables available for template rendering, including system variables and profile-defined vars.

```bash
heimdal template variables [--profile <name>]
```

---

## Secret Management

Secrets are stored in the OS-native keychain via `keyring`. Secret names are tracked in `<dotfiles_path>/.heimdal/secrets_manifest.json`; values are never stored in Git.

### `heimdal secret add`

Add or update a secret.

```bash
heimdal secret add <name> [--value <val>]
```

If `--value` is omitted, Heimdal prompts for the value interactively (hidden input).

### `heimdal secret get`

Retrieve a secret value.

```bash
heimdal secret get <name>
```

### `heimdal secret remove`

Delete a secret.

```bash
heimdal secret remove <name>
```

### `heimdal secret list`

List secret names (values are never shown).

```bash
heimdal secret list
```

---

## Encryption Key Management

Manage the bifrost master key used to encrypt shell history and the secrets manifest. See [Encryption Key Management](Encryption-Key-Management) for full details.

### `heimdal key gen`

Generate a new random bifrost key and store it in the OS keychain.

```bash
heimdal key gen
```

### `heimdal key set`

Set an existing bifrost key. Always prompted interactively to avoid shell history exposure.

```bash
heimdal key set
```

### `heimdal key show`

Print the current bifrost key as hex (for backup or copying to another machine).

```bash
heimdal key show
```

### `heimdal key export`

Export the key as a passphrase-protected base64url blob, safe to store in a password manager.

```bash
heimdal key export
```

### `heimdal key import`

Import a passphrase-protected blob from `heimdal key export`.

```bash
heimdal key import [blob]
```

| Argument | Description |
|----------|-------------|
| `[blob]` | The base64url blob. If omitted, prompted interactively. |

---

## History Sync

Record, encrypt, and search shell history across machines. See [History Sync](History-Sync) for full details.

Requires a bifrost key (`heimdal key gen`).

### `heimdal history shell-init`

Print shell integration code to add to your shell RC file.

```bash
heimdal history shell-init --shell zsh
heimdal history shell-init --shell bash
heimdal history shell-init --shell fish
```

### `heimdal history sync`

Encrypt staging entries and push history to the dotfiles repo. Called automatically by `heimdal sync`.

```bash
heimdal history sync
```

### `heimdal history search`

Search history across all machines.

```bash
# Substring filter
heimdal history search "docker run"

# Interactive fuzzy picker
heimdal history search --interactive
```

| Flag | Description |
|------|-------------|
| `[query]` | Case-insensitive substring filter. If omitted with `--interactive`, opens picker. |
| `--interactive` | Open an interactive fuzzy picker. |

### `heimdal history rekey`

Re-encrypt all history files with a new bifrost key.

```bash
heimdal history rekey
```

### `heimdal history session-id`

Print a stable UUID for the current shell instance. Used by the shell hook.

```bash
heimdal history session-id
```

### `heimdal history record`

Record a command entry. Called by the shell hook — not intended for manual use.

```bash
heimdal history record --cmd "..." --exit 0 --dir "..." --session "..."
```

---

## State Management

The state file is stored at `~/.heimdal/state.json` — separate from the dotfiles directory.

### `heimdal state lock-info`

Show information about the current state lock (if any).

```bash
heimdal state lock-info
```

### `heimdal state unlock`

Release a stuck state lock. Requires `--force` — without it, the command
only prints a reminder and makes no change.

```bash
heimdal state unlock --force
```

| Flag | Description |
|------|-------------|
| `--force` / `-f` | Actually remove the lock file. Required — a plain `heimdal state unlock` is a no-op. |

### `heimdal state check-drift`

Check for drift between the recorded state and the actual system.

```bash
heimdal state check-drift
```

### `heimdal state check-conflicts`

Check for conflicts in the current state.

```bash
heimdal state check-conflicts
```

### `heimdal state history`

Show the state change history.

```bash
heimdal state history [--limit N]
```

| Flag | Description |
|------|-------------|
| `--limit N` | Number of history entries to show |

---

## Automation

### `heimdal auto-sync enable`

Enable automatic background synchronization.

```bash
heimdal auto-sync enable [--interval 1h]
```

| Flag | Description |
|------|-------------|
| `--interval <dur>` | Sync interval, e.g. `30m`, `1h`, `24h` (default: `1h`) |

### `heimdal auto-sync disable`

Disable automatic background synchronization.

```bash
heimdal auto-sync disable
```

### `heimdal auto-sync status`

Show whether auto-sync is enabled and when the next sync is scheduled.

```bash
heimdal auto-sync status
```

---

## macOS Defaults Sync

> macOS only. Requires a `defaults:` section in `heimdal.yaml`. See [macOS Defaults Sync](macOS-Defaults-Sync) for full details.

### `heimdal defaults diff`

Compare live system preferences against exported plist files.

```bash
heimdal defaults diff [--all]
```

| Flag | Description |
|------|-------------|
| `--all` / `-a` | Show all differences, not just conflicting keys |

### `heimdal defaults export`

Export preference domains to plist files in the dotfiles repo.

```bash
heimdal defaults export [--dry-run] [domains...]
```

| Flag/Arg | Description |
|----------|-------------|
| `[domains...]` | Specific domains to export. Default: all domains matching config filters. |
| `--dry-run` / `-n` | Preview without writing files |

### `heimdal defaults import`

Import plist files from the dotfiles repo into the live system.

```bash
heimdal defaults import [--dry-run] [--force] [domains...]
```

| Flag/Arg | Description |
|----------|-------------|
| `[domains...]` | Specific domains to import. Default: all with exported plist files. |
| `--force` / `-f` | Skip interactive prompts, import all immediately |
| `--dry-run` / `-n` | Preview without modifying the system |

### `heimdal defaults sync`

Interactively diff all domains and apply your per-domain resolutions.

```bash
heimdal defaults sync [--dry-run]
```

| Flag | Description |
|------|-------------|
| `--dry-run` / `-n` | Preview without applying changes |

---

## Global Flags

Available for all commands:

| Flag | Short | Description |
|------|-------|-------------|
| `--verbose` | `-v` | Enable verbose output — prints per-file symlink operations, hook details, and stage announcements |
| `--quiet` | `-q` | Suppress all output. Mutually exclusive with `--verbose`. |
| `--no-color` | | Disable colored output |
| `--help` | `-h` | Show command help |
| `--version` | `-V` | Show version |

`--verbose` and `--quiet` are mutually exclusive. Using both produces an error.

---

## Quick Reference

### First-Time Setup

```bash
heimdal wizard
```

### Initialize on a New Machine

```bash
heimdal init --repo git@github.com:user/dotfiles.git --profile default
```

### Daily Workflow

```bash
# Morning: pull and apply latest changes
heimdal sync

# Make changes to dotfiles
vim ~/.dotfiles/.vimrc

# Evening: commit and push
heimdal commit -m "Update vim config" --push
```

### Package Operations

```bash
heimdal packages add neovim --manager homebrew
heimdal packages search ripgrep
heimdal packages list
heimdal packages remove vim --no-uninstall
```

### Profile Operations

```bash
heimdal profile list
heimdal profile switch work
heimdal apply
```

### Emergency

```bash
heimdal rollback          # roll back to previous commit
heimdal apply --dry-run   # preview without changes
heimdal state check-drift # detect configuration drift
```

---

## Getting Help

```bash
heimdal --help
heimdal apply --help
heimdal packages --help
heimdal --version
```

- [GitHub Issues](https://github.com/limistah/heimdal/issues)
- [Discussions](https://github.com/limistah/heimdal/discussions)
- [Troubleshooting Guide](Troubleshooting)
