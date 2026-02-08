# Secret Management

Store sensitive credentials securely with Heimdal's secret management system.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Storing Secrets](#storing-secrets)
- [Retrieving Secrets](#retrieving-secrets)
- [Listing Secrets](#listing-secrets)
- [Removing Secrets](#removing-secrets)
- [Using Secrets in Templates](#using-secrets-in-templates)
- [Security Model](#security-model)
- [Best Practices](#best-practices)

## Overview

Heimdal stores secrets in your operating system's native keychain, keeping them encrypted and out of your Git repository.

**Problem:**
```yaml
# ❌ DON'T DO THIS: Secrets in plaintext config
api_key: "sk-1234567890abcdef"
github_token: "ghp_xxxxxxxxxxxx"
db_password: "supersecret123"
```

**Solution:**
```bash
# ✅ DO THIS: Store in secure keychain
heimdal secret set api_key "sk-1234567890abcdef"
heimdal secret set github_token "ghp_xxxxxxxxxxxx"
heimdal secret set db_password "supersecret123"
```

## How It Works

Heimdal uses your operating system's native secure storage:

```
┌──────────────────────────────────────────────────────┐
│                Heimdal Secret Manager                │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Command: heimdal secret set github_token "ghp_..." │
│                       │                              │
│                       ▼                              │
│             ┌─────────────────────┐                 │
│             │  Secret Store API   │                 │
│             └─────────────────────┘                 │
│                       │                              │
│         ┌─────────────┼─────────────┐               │
│         ▼             ▼             ▼               │
│   ┌─────────┐  ┌──────────┐  ┌──────────┐          │
│   │  macOS  │  │  Linux   │  │ Windows  │          │
│   │Keychain │  │  Secret  │  │   Cred   │          │
│   │         │  │  Service │  │ Manager  │          │
│   └─────────┘  └──────────┘  └──────────┘          │
│                                                      │
│   Encrypted     Encrypted     Encrypted             │
│   System-wide   Per-user      Per-user              │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Platform-Specific Storage

| Platform | Backend | Location |
|----------|---------|----------|
| **macOS** | Keychain | System Keychain app |
| **Linux** | Secret Service | GNOME Keyring, KWallet, etc. |
| **Windows** | Credential Manager | Windows Credential Manager |

**Security features:**
- ✅ Encrypted at rest
- ✅ OS-level access control
- ✅ Never stored in plaintext
- ✅ Never committed to Git
- ✅ Survives machine reboots

## Storing Secrets

### Store a Secret

```bash
heimdal secret set <name> <value>
```

Examples:
```bash
# API keys
heimdal secret set github_token "ghp_xxxxxxxxxxxx"
heimdal secret set openai_api_key "sk-xxxxxxxxxxxx"

# Passwords
heimdal secret set db_password "supersecret"
heimdal secret set vpn_password "p@ssw0rd"

# Tokens
heimdal secret set aws_access_key "AKIAIOSFODNN7EXAMPLE"
heimdal secret set slack_token "xoxb-xxxxxxxxxxxx"
```

### Interactive Input

For added security, enter secrets without displaying them on screen:

```bash
# Prompt for secret (hidden input)
heimdal secret set github_token
Enter value: [hidden]
✓ Secret 'github_token' stored successfully
```

### Update a Secret

Updating is the same as setting - just set again:

```bash
# Old value
heimdal secret set api_key "old_value"

# Update with new value
heimdal secret set api_key "new_value"
✓ Secret 'api_key' updated successfully
```

## Retrieving Secrets

### Get a Secret

```bash
heimdal secret get <name>
```

Examples:
```bash
# Retrieve secret
heimdal secret get github_token
ghp_xxxxxxxxxxxx

# Use in scripts
export GITHUB_TOKEN=$(heimdal secret get github_token)

# Use in commands
curl -H "Authorization: Bearer $(heimdal secret get api_key)" ...
```

### Security Warning

**Be careful when retrieving secrets!** They will be displayed in plaintext:

```bash
# ⚠️  Secret visible in terminal
heimdal secret get github_token

# ⚠️  Secret visible in shell history
export TOKEN=$(heimdal secret get github_token)

# ✅ Better: Use in templates (secrets never displayed)
# Template: {{ secrets.github_token }}
```

## Listing Secrets

### List All Secrets

```bash
heimdal secret list
```

Output:
```
Stored secrets:
  github_token      (created: 2026-02-07 10:30:00 UTC)
  api_key           (created: 2026-02-07 10:31:15 UTC)
  db_password       (created: 2026-02-07 10:32:30 UTC)

Total: 3 secrets
```

**Note:** `list` shows secret names and metadata, but **not values**.

### Check if Secret Exists

```bash
heimdal secret exists <name>
```

Examples:
```bash
# Check existence
heimdal secret exists github_token
✓ Secret 'github_token' exists

# Use in scripts
if heimdal secret exists github_token; then
  echo "Token found"
else
  echo "Token not found"
fi
```

## Removing Secrets

### Remove a Secret

```bash
heimdal secret remove <name>
```

Examples:
```bash
# Remove a secret
heimdal secret remove github_token
✓ Secret 'github_token' removed successfully

# Confirm it's gone
heimdal secret list
# github_token not in list
```

### Remove All Secrets

```bash
# Remove all secrets (requires confirmation)
heimdal secret clear

# Force removal (skip confirmation)
heimdal secret clear --force
```

**Warning:** This removes **all** Heimdal secrets from your keychain. Use with caution!

## Using Secrets in Templates

Secrets integrate seamlessly with Heimdal's template system.

### Store Secrets

```bash
heimdal secret set github_token "ghp_xxxxxxxxxxxx"
heimdal secret set api_key "sk-xxxxxxxxxxxx"
heimdal secret set db_password "supersecret"
```

### Reference in Templates

Secrets are available with `secrets.` prefix:

**Template: `.env.tmpl`**

```bash
# API Configuration
GITHUB_TOKEN={{ secrets.github_token }}
API_KEY={{ secrets.api_key }}

# Database
DB_HOST={{ db_host }}
DB_USER={{ user }}
DB_PASSWORD={{ secrets.db_password }}

# Public values (not secrets)
APP_NAME=MyApp
APP_ENV=production
```

**Variables (non-secrets):**

```yaml
profiles:
  production:
    templates:
      variables:
        db_host: "prod-db.company.com"
```

### Rendered Output

```bash
heimdal apply
```

**Output: `.env`**

```bash
# API Configuration
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
API_KEY=sk-xxxxxxxxxxxx

# Database
DB_HOST=prod-db.company.com
DB_USER=john
DB_PASSWORD=supersecret

# Public values (not secrets)
APP_NAME=MyApp
APP_ENV=production
```

**Important:** 
- ✅ `.env.tmpl` can be committed to Git (no secrets)
- ❌ `.env` should **NOT** be committed (contains secrets)

**.gitignore:**
```gitignore
# Ignore rendered files with secrets
.env
.aws/credentials
.ssh/config
```

### Example: Git Config with Signing

**Store GPG key:**
```bash
heimdal secret set gpg_passphrase "my_secure_passphrase"
```

**Template: `.gitconfig.tmpl`**

```gitconfig
[user]
    name = {{ user_name }}
    email = {{ user_email }}
    signingkey = {{ git_signing_key }}

[commit]
    gpgsign = true

[gpg]
    program = gpg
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
```

GPG passphrase is retrieved from keychain when needed, never stored in Git.

### Example: SSH Config

**Store SSH passphrase:**
```bash
heimdal secret set ssh_passphrase "my_ssh_passphrase"
```

**Template: `.ssh/config.tmpl`**

```sshconfig
Host github.com
    User git
    HostName github.com
    IdentityFile ~/.ssh/{{ github_key }}
    AddKeysToAgent yes

Host work-server
    HostName {{ work_server_host }}
    User {{ work_server_user }}
    Port {{ work_server_port }}
    IdentityFile ~/.ssh/{{ work_key }}
```

SSH passphrase is managed by ssh-agent and OS keychain, not stored in config files.

## Security Model

### What Heimdal Does

✅ **Stores secrets in OS keychain**
- macOS: Keychain
- Linux: Secret Service (GNOME Keyring, KWallet)
- Windows: Credential Manager

✅ **Encrypts secrets at rest**
- OS handles encryption
- Protected by system security

✅ **Restricts access to current user**
- Other users cannot read your secrets

✅ **Never commits secrets to Git**
- Secrets stay in keychain
- Only references in templates

✅ **Integrates with system authentication**
- May prompt for OS password on first access

### What Heimdal Does NOT Do

❌ **Does not sync secrets**
- Secrets are per-machine
- You must set secrets on each machine

❌ **Does not encrypt dotfiles**
- Only secrets are encrypted
- Dotfiles are plain text

❌ **Does not protect rendered output**
- Once rendered, `.env` files contain plaintext secrets
- You must protect these files

❌ **Does not provide secret rotation**
- You must manually update secrets
- Use `heimdal secret set` to update

### Security Best Practices

1. **Never commit secrets to Git**
```gitignore
# .gitignore
.env
.aws/credentials
.ssh/config
*.secret
```

2. **Use secrets in templates, not configs**
```yaml
# ❌ Bad: Secret in config
api_key: "sk-12345"

# ✅ Good: Secret in keychain
# Store: heimdal secret set api_key "sk-12345"
# Reference: {{ secrets.api_key }}
```

3. **Protect rendered output files**
```bash
# Restrict permissions
chmod 600 ~/.env
chmod 600 ~/.ssh/config
chmod 600 ~/.aws/credentials
```

4. **Rotate secrets regularly**
```bash
# Update secret
heimdal secret set api_key "new_value"

# Re-render templates
heimdal apply
```

5. **Use different secrets per environment**
```bash
# Development
heimdal secret set api_key_dev "sk-dev-12345"

# Production
heimdal secret set api_key_prod "sk-prod-67890"
```

## Best Practices

### 1. Use Descriptive Secret Names

```bash
# ❌ Bad: Unclear
heimdal secret set key1 "value"
heimdal secret set token "value"

# ✅ Good: Clear
heimdal secret set github_personal_token "value"
heimdal secret set openai_api_key "value"
heimdal secret set work_vpn_password "value"
```

### 2. Document Required Secrets

Add README to your dotfiles:

```markdown
# Dotfiles Setup

## Required Secrets

After cloning, set these secrets:

\`\`\`bash
heimdal secret set github_token "your_token"
heimdal secret set openai_api_key "your_key"
heimdal secret set db_password "your_password"
\`\`\`

Then apply:

\`\`\`bash
heimdal apply
\`\`\`
```

### 3. Use Environment-Specific Secret Names

```bash
# Development
heimdal secret set api_key_dev "..."
heimdal secret set db_password_dev "..."

# Production
heimdal secret set api_key_prod "..."
heimdal secret set db_password_prod "..."
```

**Template: `.env.tmpl`**

```bash
API_KEY={{ secrets.api_key_{{ env }} }}
DB_PASSWORD={{ secrets.db_password_{{ env }} }}
```

### 4. Keep Secrets Out of Shell History

```bash
# ⚠️  Secret visible in history
heimdal secret set token "ghp_xxxxxxxxxxxx"

# ✅ Better: Interactive input
heimdal secret set token
Enter value: [hidden]
```

Or disable history temporarily:

```bash
# Disable history
set +o history

# Set secret
heimdal secret set token "ghp_xxxxxxxxxxxx"

# Re-enable history
set -o history
```

### 5. Validate Templates Before Committing

```bash
# Check for undefined variables
heimdal template validate

# Ensure no plaintext secrets in templates
grep -r "ghp_\|sk-\|xoxb-" ~/.dotfiles/*.tmpl
# Should return nothing
```

## Platform-Specific Notes

### macOS

**Backend:** Keychain

**Access:**
```bash
# View in Keychain Access app
open "/Applications/Utilities/Keychain Access.app"

# Search for "heimdal"
```

**Requirements:** None (built-in)

### Linux

**Backend:** Secret Service (libsecret)

**Supported keychains:**
- GNOME Keyring (GNOME)
- KWallet (KDE)
- pass (command-line)

**Requirements:**
```bash
# Ubuntu/Debian
sudo apt-get install gnome-keyring

# Fedora
sudo dnf install gnome-keyring

# Arch
sudo pacman -S gnome-keyring
```

**Verify:**
```bash
# Check if running
ps aux | grep gnome-keyring

# Start if needed
gnome-keyring-daemon --start
```

### Windows

**Backend:** Credential Manager

**Access:**
```powershell
# Open Credential Manager
control /name Microsoft.CredentialManager

# Or via command line
cmdkey /list | findstr heimdal
```

**Requirements:** None (built-in)

## Troubleshooting

### Cannot Store Secret (Linux)

**Problem:** "Failed to store secret. Note: On Linux, you may need to install and run gnome-keyring"

**Solution:**
```bash
# Install keyring
sudo apt-get install gnome-keyring

# Start daemon
gnome-keyring-daemon --start

# Try again
heimdal secret set test_key "test_value"
```

### Secret Not Found

**Problem:** "Failed to retrieve secret 'api_key'"

**Solution:**
```bash
# Check if secret exists
heimdal secret list

# If missing, set it
heimdal secret set api_key "your_value"
```

### Permission Denied (macOS)

**Problem:** macOS prompts for password when accessing secret

**Solution:** This is normal security behavior. Enter your macOS user password to grant access.

To avoid repeated prompts:
- Check "Always Allow" in the Keychain Access prompt

### Undefined Variable in Template

**Problem:** Template renders with `{{ secrets.api_key }}` as literal text

**Solution:**
```bash
# Check if secret exists
heimdal secret exists api_key

# If not, set it
heimdal secret set api_key "your_value"

# Re-render
heimdal apply
```

## Next Steps

- **[Template System](Template-System)** - Use secrets in templates
- **[Configuration](Configuration)** - Configure secret handling
- **[Git Sync](Git-Sync)** - Sync dotfiles (not secrets)
- **[Quick Start](Quick-Start)** - Get started with Heimdal

## Related Commands

```bash
# Secret management
heimdal secret set <name> <value>    # Store secret
heimdal secret get <name>            # Retrieve secret
heimdal secret list                  # List secrets (names only)
heimdal secret remove <name>         # Remove secret
heimdal secret exists <name>         # Check if exists
heimdal secret clear                 # Remove all secrets

# Template rendering (uses secrets)
heimdal template render              # Render templates with secrets
heimdal template validate            # Check for missing secrets
heimdal apply                        # Apply config (renders templates)
```

## Examples

### Example 1: Development Environment

**Store secrets:**
```bash
heimdal secret set github_token "ghp_xxxxxxxxxxxx"
heimdal secret set database_url "postgresql://user:pass@localhost/db"
heimdal secret set api_key "sk-xxxxxxxxxxxx"
```

**Template: `.env.tmpl`**
```bash
GITHUB_TOKEN={{ secrets.github_token }}
DATABASE_URL={{ secrets.database_url }}
API_KEY={{ secrets.api_key }}
NODE_ENV=development
```

**Apply:**
```bash
heimdal apply
```

### Example 2: AWS Credentials

**Store AWS credentials:**
```bash
heimdal secret set aws_access_key_id "AKIAIOSFODNN7EXAMPLE"
heimdal secret set aws_secret_access_key "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
```

**Template: `.aws/credentials.tmpl`**
```ini
[default]
aws_access_key_id = {{ secrets.aws_access_key_id }}
aws_secret_access_key = {{ secrets.aws_secret_access_key }}
region = {{ aws_region }}
```

**Variables:**
```yaml
profiles:
  work:
    templates:
      variables:
        aws_region: "us-west-2"
```

### Example 3: Multi-Environment

**Store environment-specific secrets:**
```bash
# Development
heimdal secret set api_key_dev "sk-dev-12345"

# Staging
heimdal secret set api_key_staging "sk-staging-67890"

# Production
heimdal secret set api_key_prod "sk-prod-abcdef"
```

**Template: `.env.tmpl`**
```bash
# Environment: {{ environment }}
API_KEY={{ secrets.api_key_{{ environment }} }}
```

**Variables per profile:**
```yaml
profiles:
  development:
    templates:
      variables:
        environment: "dev"
  
  production:
    templates:
      variables:
        environment: "prod"
```
