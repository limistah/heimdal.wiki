# Template System

Use variables and dynamic substitution to create machine-specific configurations with Heimdal's template system.

## Table of Contents

- [Overview](#overview)
- [Why Use Templates?](#why-use-templates)
- [Template Syntax](#template-syntax)
- [Built-in Variables](#built-in-variables)
- [Custom Variables](#custom-variables)
- [Creating Templates](#creating-templates)
- [Rendering Templates](#rendering-templates)
- [Secret Integration](#secret-integration)
- [Best Practices](#best-practices)

## Overview

Templates let you create dynamic configuration files that adapt to different machines and environments.

**Without Templates:**
```bash
# .gitconfig (hardcoded)
[user]
    name = John Doe
    email = john@personal.com

# Different file for work machine
# .gitconfig.work (hardcoded)
[user]
    name = John Doe
    email = john@company.com
```

**With Templates:**
```bash
# .gitconfig.tmpl (one template, many outputs)
[user]
    name = {{ user_name }}
    email = {{ user_email }}
```

Heimdal renders the template with machine-specific variables:
- Personal machine → `john@personal.com`
- Work machine → `john@company.com`

## Why Use Templates?

### Problem: Hardcoded Values

Your configs need different values on different machines:

- **Email addresses** - Personal vs work
- **Paths** - Different home directories, storage locations
- **API endpoints** - Development vs production
- **Credentials** - Different API keys per environment

Managing this requires:
- ❌ Multiple copies of the same config
- ❌ Manual editing on each machine
- ❌ Risk of committing secrets to Git

### Solution: Templates + Variables

Templates provide:
- ✅ **One template** generates many configs
- ✅ **Machine-specific values** injected at render time
- ✅ **No secrets in Git** - Use Heimdal's secret management
- ✅ **Automatic updates** when variables change

## Template Syntax

Heimdal uses simple `{{ variable }}` syntax for substitution.

### Basic Substitution

```
Hello, {{ name }}!
```

Variables:
```yaml
name: John
```

Output:
```
Hello, John!
```

### Multiple Variables

```
Name: {{ name }}
Email: {{ email }}
Location: {{ city }}, {{ country }}
```

Variables:
```yaml
name: John Doe
email: john@example.com
city: San Francisco
country: USA
```

Output:
```
Name: John Doe
Email: john@example.com
Location: San Francisco, USA
```

### Whitespace Handling

Whitespace around variables is ignored:

```
{{name}}          → John
{{ name }}        → John
{{  name  }}      → John
```

### Important Limitations

Heimdal's template system is **intentionally simple**:

- ✅ Variable substitution only: `{{ variable }}`
- ❌ No conditionals: `{% if %}`
- ❌ No loops: `{% for %}`
- ❌ No filters: `{{ name | upper }}`
- ❌ No nested objects: `{{ user.email }}`

**Rationale:** Keep templates simple and predictable. For complex logic, use profile inheritance or conditional hooks instead.

## Built-in Variables

Heimdal provides system variables automatically:

### System Information

| Variable | Description | Example |
|----------|-------------|---------|
| `{{ os }}` | Operating system | `linux`, `macos`, `windows` |
| `{{ arch }}` | CPU architecture | `x86_64`, `aarch64`, `arm` |
| `{{ family }}` | OS family | `unix`, `windows` |
| `{{ hostname }}` | Machine hostname | `work-laptop-2023` |

### User Information

| Variable | Description | Example |
|----------|-------------|---------|
| `{{ user }}` | Current username | `john` |
| `{{ home }}` | Home directory | `/home/john`, `/Users/john` |

### Example Usage

```gitconfig
# .gitconfig.tmpl
[user]
    name = {{ user }}

[core]
    # Different editor per OS
    editor = {{ editor }}

[commit]
    # Include hostname in commits
    template = ~/.gitmessage-{{ hostname }}
```

Variables (set per machine):
```yaml
# Personal Mac
editor: nvim

# Work Linux
editor: vim
```

## Custom Variables

Define your own variables in `heimdal.yaml`.

### Global Variables

Available to all profiles:

```yaml
heimdal:
  version: "1.0"

# Global template variables
templates:
  variables:
    company: "Acme Corp"
    timezone: "America/Los_Angeles"
    editor: "nvim"
```

### Profile-Specific Variables

Override per profile:

```yaml
profiles:
  work:
    templates:
      variables:
        user_name: "John Doe"
        user_email: "john.doe@company.com"
        git_signing_key: "ABC123"
  
  personal:
    templates:
      variables:
        user_name: "John"
        user_email: "john@personal.com"
        git_signing_key: "XYZ789"
```

### Variable Priority

Variables are merged with priority:

1. **Profile variables** (highest priority)
2. **Config variables**
3. **System variables** (lowest priority)

```yaml
# If these all define "email":
# System: user@localhost
# Config: user@config.com
# Profile: user@work.com

# Result: user@work.com (profile wins)
```

## Creating Templates

Templates are regular files with `.tmpl` extension.

### Template File Naming

```
filename.extension.tmpl → filename.extension
```

Examples:
```
.gitconfig.tmpl      → .gitconfig
.zshrc.tmpl          → .zshrc
config.yaml.tmpl     → config.yaml
.ssh/config.tmpl     → .ssh/config
```

### Template Example: Git Config

**File: `.gitconfig.tmpl`**

```gitconfig
[user]
    name = {{ user_name }}
    email = {{ user_email }}
    signingkey = {{ git_signing_key }}

[core]
    editor = {{ editor }}

[commit]
    gpgsign = true

[url "git@github.com:"]
    insteadOf = https://github.com/
```

**Variables:**

```yaml
profiles:
  work:
    templates:
      variables:
        user_name: "John Doe"
        user_email: "john@company.com"
        git_signing_key: "ABC123"
        editor: "vim"
```

**Output: `.gitconfig`**

```gitconfig
[user]
    name = John Doe
    email = john@company.com
    signingkey = ABC123

[core]
    editor = vim

[commit]
    gpgsign = true

[url "git@github.com:"]
    insteadOf = https://github.com/
```

### Template Example: SSH Config

**File: `.ssh/config.tmpl`**

```sshconfig
# Generated by Heimdal for {{ hostname }}

Host github.com
    User git
    HostName github.com
    IdentityFile ~/.ssh/{{ github_key }}

Host work-server
    HostName {{ work_server_host }}
    User {{ work_server_user }}
    Port {{ work_server_port }}
    IdentityFile ~/.ssh/{{ work_key }}
```

**Variables:**

```yaml
profiles:
  work:
    templates:
      variables:
        github_key: "id_ed25519_github"
        work_server_host: "server.company.com"
        work_server_user: "jdoe"
        work_server_port: "2222"
        work_key: "id_ed25519_work"
```

### Template Example: Environment Variables

**File: `.env.tmpl`**

```bash
# Environment for {{ hostname }}

# API Configuration
API_URL={{ api_url }}
API_KEY={{ secrets.api_key }}

# Database
DB_HOST={{ db_host }}
DB_NAME={{ db_name }}
DB_USER={{ user }}

# Paths
PROJECT_DIR={{ home }}/projects
LOG_DIR={{ home }}/logs
```

**Variables:**

```yaml
profiles:
  development:
    templates:
      variables:
        api_url: "http://localhost:3000"
        db_host: "localhost"
        db_name: "dev_db"
  
  production:
    templates:
      variables:
        api_url: "https://api.company.com"
        db_host: "prod-db.company.com"
        db_name: "prod_db"
```

## Rendering Templates

### Automatic Rendering

Templates are rendered automatically during `heimdal apply`:

```bash
heimdal apply
```

Heimdal will:
1. Find all `.tmpl` files in dotfiles directory
2. Substitute variables
3. Write output files (without `.tmpl` extension)
4. Symlink output files to target locations

### Manual Rendering

Render templates without applying:

```bash
# Render all templates
heimdal template render

# Render specific template
heimdal template render .gitconfig.tmpl

# Preview without writing
heimdal template render --dry-run
```

### Validate Templates

Check for undefined variables:

```bash
# Validate all templates
heimdal template validate

# Validate specific template
heimdal template validate .gitconfig.tmpl
```

Output:
```
✓ .gitconfig.tmpl - All variables defined
⚠ .ssh/config.tmpl - Missing variables: work_server_host, work_key
```

### List Template Variables

See all available variables:

```bash
heimdal template vars
```

Output:
```
System Variables:
  os: macos
  arch: aarch64
  user: john
  home: /Users/john
  hostname: work-laptop-2023

Config Variables:
  company: Acme Corp
  timezone: America/Los_Angeles

Profile Variables (work):
  user_name: John Doe
  user_email: john@company.com
  git_signing_key: ABC123
```

## Secret Integration

Heimdal integrates templates with its secret management system.

### Store Secrets

```bash
# Store secret in OS keychain
heimdal secret set github_token "ghp_..."
heimdal secret set api_key "sk-..."
```

### Use Secrets in Templates

Secrets are available with `secrets.` prefix:

**Template: `.env.tmpl`**

```bash
# API Keys
GITHUB_TOKEN={{ secrets.github_token }}
API_KEY={{ secrets.api_key }}

# Public values
API_URL={{ api_url }}
DB_HOST={{ db_host }}
```

**Benefits:**
- ✅ Secrets stored in OS keychain (macOS Keychain, Linux Secret Service)
- ✅ Never committed to Git
- ✅ Encrypted at rest
- ✅ Available across profiles

See [Secret Management](Secret-Management) for details.

## Best Practices

### 1. Keep Templates in Git, Not Output Files

**Dotfiles structure:**
```
~/.dotfiles/
├── .gitconfig.tmpl     ✅ Commit this
├── .gitconfig          ❌ Don't commit (generated)
├── .ssh/config.tmpl    ✅ Commit this
└── .ssh/config         ❌ Don't commit (generated)
```

**.gitignore:**
```gitignore
# Ignore generated files
.gitconfig
.ssh/config
.env
```

### 2. Use Descriptive Variable Names

```yaml
# ❌ Bad: Unclear
templates:
  variables:
    e: "john@example.com"
    k: "ABC123"

# ✅ Good: Clear
templates:
  variables:
    user_email: "john@example.com"
    git_signing_key: "ABC123"
```

### 3. Group Related Variables

```yaml
profiles:
  work:
    templates:
      variables:
        # Git configuration
        user_name: "John Doe"
        user_email: "john@company.com"
        git_signing_key: "ABC123"
        
        # SSH configuration
        work_server_host: "server.company.com"
        work_server_user: "jdoe"
        
        # Database configuration
        db_host: "prod-db.company.com"
        db_name: "prod_db"
```

### 4. Validate Before Committing

```bash
# Check templates before committing
heimdal template validate

# Render dry-run to preview
heimdal template render --dry-run
```

### 5. Document Required Variables

Add comments to templates:

```gitconfig
# .gitconfig.tmpl
# Required variables:
# - user_name: Full name for commits
# - user_email: Email for commits
# - git_signing_key: GPG key ID
# - editor: Preferred text editor

[user]
    name = {{ user_name }}
    email = {{ user_email }}
    signingkey = {{ git_signing_key }}

[core]
    editor = {{ editor }}
```

### 6. Use Secrets for Sensitive Data

```yaml
# ❌ Bad: Secret in config
templates:
  variables:
    api_key: "sk-1234567890"

# ✅ Good: Secret in keychain
# Store with: heimdal secret set api_key "sk-1234567890"
# Reference in template: {{ secrets.api_key }}
```

## Common Patterns

### Pattern 1: Environment-Specific Config

```yaml
profiles:
  development:
    templates:
      variables:
        env: "development"
        api_url: "http://localhost:3000"
        debug: "true"
  
  production:
    templates:
      variables:
        env: "production"
        api_url: "https://api.company.com"
        debug: "false"
```

### Pattern 2: Machine-Specific Paths

```yaml
profiles:
  work-mac:
    templates:
      variables:
        projects_dir: "/Users/john/Work"
        backup_dir: "/Volumes/Backup"
  
  personal-linux:
    templates:
      variables:
        projects_dir: "/home/john/projects"
        backup_dir: "/mnt/backup"
```

### Pattern 3: Multi-Account Git

```yaml
profiles:
  work:
    templates:
      variables:
        user_name: "John Doe"
        user_email: "john.doe@company.com"
        github_user: "jdoe-company"
  
  personal:
    templates:
      variables:
        user_name: "John"
        user_email: "john@personal.com"
        github_user: "johndoe"
```

**Template: `.gitconfig.tmpl`**

```gitconfig
[user]
    name = {{ user_name }}
    email = {{ user_email }}

[github]
    user = {{ github_user }}
```

## Troubleshooting

### Undefined Variables

**Problem:** Template has variables that aren't defined

**Solution:**
```bash
# Find missing variables
heimdal template validate .gitconfig.tmpl

# Output shows:
# ⚠ Missing variables: user_email, git_signing_key

# Add to config
```

```yaml
profiles:
  work:
    templates:
      variables:
        user_email: "john@company.com"
        git_signing_key: "ABC123"
```

### Template Not Rendering

**Problem:** Template file exists but isn't rendered

**Solution:**
```bash
# Check file extension
ls -la dotfiles/

# Must end with .tmpl
mv .gitconfig .gitconfig.tmpl

# Render manually
heimdal template render .gitconfig.tmpl
```

### Wrong Variable Values

**Problem:** Template uses wrong values

**Solution:**
```bash
# Check variable priority
heimdal template vars

# Profile variables override config variables
# Ensure the right profile is active
heimdal profile current
```

## Next Steps

- **[Secret Management](Secret-Management)** - Store secrets securely
- **[Profile System](Profile-System)** - Manage multiple configurations
- **[Configuration](Configuration)** - Full configuration reference
- **[Dotfile Management](Dotfile-Management)** - Manage dotfiles

## Related Commands

```bash
# Template operations
heimdal template render              # Render all templates
heimdal template render <file>       # Render specific template
heimdal template validate            # Check for missing variables
heimdal template vars                # List available variables

# Secret management
heimdal secret set <key> <value>     # Store secret
heimdal secret get <key>             # Retrieve secret
heimdal secret list                  # List secrets

# Apply with templates
heimdal apply                        # Render templates and apply
heimdal apply --dry-run              # Preview changes
```

## Examples

### Complete Example: Multi-Environment Setup

**Directory structure:**
```
~/.dotfiles/
├── heimdal.yaml
├── .gitconfig.tmpl
├── .ssh/config.tmpl
└── .env.tmpl
```

**heimdal.yaml:**
```yaml
heimdal:
  version: "1.0"
  repo: "git@github.com:user/dotfiles.git"

profiles:
  work:
    templates:
      variables:
        user_name: "John Doe"
        user_email: "john@company.com"
        git_signing_key: "ABC123"
        ssh_key: "id_ed25519_work"
        api_url: "https://api.company.com"
  
  personal:
    templates:
      variables:
        user_name: "John"
        user_email: "john@personal.com"
        git_signing_key: "XYZ789"
        ssh_key: "id_ed25519_personal"
        api_url: "http://localhost:3000"
```

**Apply:**
```bash
# Work machine
heimdal profile switch work
heimdal apply

# Personal machine
heimdal profile switch personal
heimdal apply
```

Result: Same templates, different outputs per machine.
