# macOS Defaults Sync

Export, import, diff, and interactively sync macOS preference domains as part of your dotfiles — version-controlled alongside your other configuration.

> **macOS only.** This feature is compiled in only on macOS and has no effect on other platforms.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
- [Commands](#commands)
- [Domain Filtering](#domain-filtering)
- [Integration with `heimdal apply`](#integration-with-heimdal-apply)
- [Workflow Examples](#workflow-examples)
- [Troubleshooting](#troubleshooting)

## Overview

macOS stores application preferences in plist files managed through the `defaults` system (CoreFoundation). Heimdal can export those plist files into your dotfiles repo, diff them against the live system, and import them back — letting you restore your macOS preferences on a new machine the same way you restore dotfiles.

```
Local system defaults          Dotfiles repo
───────────────────            ──────────────────────────
com.apple.dock           ───>  macos-defaults/
com.apple.finder               ├── com.apple.dock.plist
com.apple.NSGlobalDomain       ├── com.apple.finder.plist
...                            └── com.apple.NSGlobalDomain.plist
```

## How It Works

1. **Export:** `heimdal defaults export` reads each included preference domain from the live system using CoreFoundation and writes a binary plist file into `<dotfiles>/macos-defaults/` (path is configurable).

2. **Diff:** `heimdal defaults diff` reads each exported plist and compares it key-by-key against the live system, categorising differences as: only in local, only in dotfiles, or changed.

3. **Import:** `heimdal defaults import` writes plist files back to the live system. In interactive mode it shows the diff per domain and prompts you to choose which side wins.

4. **Sync:** `heimdal defaults sync` runs diff → interactive resolution → applies your choices (export the domains you want to keep from local, import the ones you want to restore from dotfiles).

5. **Auto-export:** `heimdal apply` automatically runs export after symlinks and templates when `defaults.enabled: true`, keeping the dotfiles repo up to date.

## Configuration

Add a `defaults:` section to `heimdal.yaml`:

```yaml
defaults:
  enabled: true
  include:
    - com.apple.dock
    - com.apple.finder
    - com.apple.NSGlobalDomain
  exclude: []
  path: macos-defaults
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable defaults sync. Set to `false` to disable without removing the section. |
| `include` | string[] | `[]` | Domains to include. If empty, all domains are included (minus exclusions). |
| `exclude` | string[] | `[]` | Domains to exclude explicitly. Takes precedence over `include`. |
| `path` | string | `macos-defaults` | Subdirectory within the dotfiles repo where plist files are stored. |

### Domain Filtering

When `include` is empty, all user domains are exported except a built-in exclusion list of ephemeral/cache domains (see [Domain Filtering](#domain-filtering)).

When `include` is non-empty, **only** the listed domains are processed.

`exclude` always takes precedence — a domain in both `include` and `exclude` is excluded.

## Commands

### `heimdal defaults export`

Export macOS preference domains to plist files in the dotfiles repo.

```bash
# Export all matching domains
heimdal defaults export

# Export specific domains only
heimdal defaults export com.apple.dock com.apple.finder

# Preview without writing any files
heimdal defaults export --dry-run
```

| Flag/Arg | Description |
|----------|-------------|
| `[domains...]` | Specific domains to export. Default: all domains matching the config filter. |
| `--dry-run` / `-n` | Show what would be exported without writing files. |

Creates `<dotfiles>/<path>/<domain>.plist` for each domain. The directory is created if it does not exist.

---

### `heimdal defaults diff`

Compare the live system preferences against the exported plist files.

```bash
# Show only domains with conflicts (changed values)
heimdal defaults diff

# Show all differences including keys only present on one side
heimdal defaults diff --all
```

| Flag | Description |
|------|-------------|
| `--all` / `-a` | Show all differences, not just conflicting keys. |

Output shows three categories per domain:

- **Only in local** — key exists on the system but not in dotfiles (green `+`)
- **Only in dotfiles** — key exists in dotfiles but not on the system (yellow `-`)
- **Changed** — key exists in both but values differ (red `~`)

Requires at least one exported plist file in `<dotfiles>/<path>/`. Run `export` first.

---

### `heimdal defaults import`

Import plist files from the dotfiles repo into the live system.

```bash
# Interactive: show diff, prompt per domain
heimdal defaults import

# Import specific domains only
heimdal defaults import com.apple.dock com.apple.finder

# Import all without prompting
heimdal defaults import --force

# Preview without modifying the system
heimdal defaults import --dry-run
```

| Flag/Arg | Description |
|----------|-------------|
| `[domains...]` | Specific domains to import. Default: all domains with exported plist files. |
| `--force` / `-f` | Skip interactive prompts, import all matching domains immediately. |
| `--dry-run` / `-n` | Show what would be imported without modifying the system. |

Without `--force`, Heimdal shows the diff for each domain and prompts:

```
Domain: com.apple.dock
------------------------------------------------------------
  Changed:
    ~ autohide
      Local:    false
      Dotfiles: true

? How do you want to resolve this domain?
> Use Local (export to dotfiles)
  Use Dotfiles (import to system)
  Skip (no changes)
```

---

### `heimdal defaults sync`

Interactively synchronise defaults — diffs all domains, prompts per domain, then applies your choices.

```bash
heimdal defaults sync

# Preview resolutions without applying
heimdal defaults sync --dry-run
```

| Flag | Description |
|------|-------------|
| `--dry-run` / `-n` | Show what would happen without modifying the system or dotfiles. |

Domains where you choose **Use Local** are exported (dotfiles updated). Domains where you choose **Use Dotfiles** are imported (system updated). Skipped domains are left unchanged.

## Domain Filtering

The following domains are excluded by default regardless of your `include` list. They contain ephemeral session data, caches, or system internals that are not meaningful to version-control:

| Domain |
|--------|
| `com.apple.Safari.SandboxBroker` |
| `com.apple.security.cloudkeychainproxy3` |
| `com.apple.security.cloudkeychainproxy3.keysToRegister` |
| `com.apple.xpc.activity2` |
| `com.apple.pluginkit.pkd` |
| `com.apple.iBooksX` |
| `com.apple.CoreSimulator.CoreSimulatorService` |
| `com.apple.Spotlight` |
| `com.apple.systempreferences.cache` |
| `com.apple.LaunchServices` |
| `com.apple.identityservices.idstatuscache` |
| `MobileMeAccounts` |

You can still force-include any of these by naming them explicitly in your `include` list — they are only skipped when the include list is empty.

## Integration with `heimdal apply`

When `defaults.enabled: true`, `heimdal apply` automatically runs defaults export after the symlinks and templates stage:

```
heimdal apply
  ├── install packages
  ├── create symlinks
  ├── render templates
  ├── export macOS defaults   ← automatic when enabled
  └── run post-apply hooks
```

Export failures are non-fatal — a warning is printed and apply continues. Use `--dry-run` on `heimdal apply` to preview without exporting.

## Workflow Examples

### Setting up on a new machine

```bash
# 1. Clone dotfiles and apply
heimdal init --repo git@github.com:you/dotfiles.git --profile default
heimdal apply

# 2. Import saved preferences
heimdal defaults import --force

# 3. Restart affected apps (Dock, Finder, etc.)
killall Dock Finder
```

### Keeping preferences in sync day-to-day

```bash
# After tweaking System Settings, export the changes
heimdal defaults export

# Commit to dotfiles
heimdal commit -m "Update dock and finder preferences" --push
```

### Resolving drift after pulling changes from another machine

```bash
heimdal sync               # pulls latest dotfiles
heimdal defaults sync      # interactive diff + resolution per domain
```

### Checking what changed

```bash
# Quick view — only keys that differ
heimdal defaults diff

# Full view — all keys including additions
heimdal defaults diff --all
```

## Troubleshooting

### "No 'defaults' section in heimdal.yaml"

Add a `defaults:` block to your `heimdal.yaml`. See [Configuration](#configuration).

### "Plist file not found" during import

The domain has not been exported yet. Run `heimdal defaults export` first.

### Export succeeds but changes are lost after reboot

Some system domains (e.g., `com.apple.dock`) require restarting the affected process to apply imported changes:

```bash
killall Dock
killall Finder
```

### A domain I want is not in the export

Check that it is not in the default exclusion list (see [Domain Filtering](#domain-filtering)). If it is, add it explicitly to `include`:

```yaml
defaults:
  enabled: true
  include:
    - com.apple.Spotlight   # forces inclusion despite default exclusion
```

### "Defaults export failed" in `heimdal apply`

The error is non-fatal and apply continues. Run `heimdal defaults export` manually for the full error message.

---

## Related

- [Configuration Reference](Configuration) — full `heimdal.yaml` reference including the `defaults:` section
- [Commands Overview](Commands-Overview) — all commands
- [Git Sync](Git-Sync) — push exported plists to your dotfiles repo
