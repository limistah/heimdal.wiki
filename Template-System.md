# Template System

Use variable substitution to create machine-specific configurations with Heimdal's template system.

## Table of Contents

- [Overview](#overview)
- [Template Syntax](#template-syntax)
- [System Variables](#system-variables)
- [Custom Variables](#custom-variables)
- [Creating Templates](#creating-templates)
- [Commands](#commands)
- [Secret Integration](#secret-integration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

Templates let you write a single config file and render it differently on each machine.

**Without Templates:**
```bash
# .gitconfig on personal machine
[user]
    email = john@personal.com

# .gitconfig on work machine (a separate file to maintain)
[user]
    email = john@company.com
```

**With Templates:**
```bash
# .gitconfig.tmpl (one file, multiple outputs)
[user]
    email = {{ email }}
```

Define `email` in `vars:` per profile, and Heimdal renders the correct output on each machine.

## Template Syntax

Heimdal uses `{{ variable }}` for substitution:

```
Hello, {{ name }}!
```

Whitespace around the variable name is ignored:
```
{{name}} == {{ name }} == {{  name  }}
```

### Undefined Variables

Undefined variables are **preserved as-is** in the output rather than producing an error:

```
API_URL={{ api_url }}
# If api_url is not defined, the output is literally: API_URL={{ api_url }}
```

This means you can preview templates before all variables are configured without breaking the render.

### Limitations

Heimdal's template system is intentionally simple — variable substitution only:

- No conditionals (`{% if %}`)
- No loops (`{% for %}`)
- No filters (`{{ name | upper }}`)

For complex logic, use profile inheritance, conditional dotfiles, or hooks instead.

## System Variables

Heimdal provides these variables automatically in every template:

| Variable | Description | Example |
|----------|-------------|---------|
| `{{ os }}` | Operating system | `macos`, `linux` |
| `{{ hostname }}` | Machine hostname | `work-laptop-2024` |
| `{{ user }}` | Current username | `john` |
| `{{ home }}` | Home directory path | `/Users/john` |
| `{{ env.VAR }}` | Environment variable `VAR` | `{{ env.EDITOR }}` |
| `{{ secrets.NAME }}` | Secret from OS keychain | `{{ secrets.github_token }}` |

## Custom Variables

Define custom variables in the `vars:` map of each template entry in `heimdal.yaml`:

```yaml
profiles:
  default:
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "My Name"
          email: "me@example.com"
          editor: "vim"
```

Variables are scoped to the template entry — different templates can have different `vars`.

### Per-Profile Variables

Use profile inheritance to vary variables per machine:

```yaml
profiles:
  default:
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "My Name"
          email: "me@personal.com"
          editor: "vim"

  work:
    extends: default
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "My Name"
          email: "me@company.com"
          editor: "nvim"
```

When `work` extends `default`, the template entries are **unioned**. If the same `src`/`dest` pair appears in both, the child's version wins for that entry.

## Creating Templates

### File Naming Convention

Template files use a `.tmpl` extension. When rendered, the output file drops the `.tmpl` suffix:

```
.gitconfig.tmpl    →   .gitconfig
.zshrc.tmpl        →   .zshrc
.ssh/config.tmpl   →   .ssh/config
```

### Example: Git Config

**`.gitconfig.tmpl`:**
```gitconfig
[user]
    name = {{ name }}
    email = {{ email }}
    signingkey = {{ git_signing_key }}

[core]
    editor = {{ editor }}

[commit]
    gpgsign = true
```

**`heimdal.yaml`:**
```yaml
profiles:
  work:
    templates:
      - src: .gitconfig.tmpl
        dest: ~/.gitconfig
        vars:
          name: "John Doe"
          email: "john@company.com"
          git_signing_key: "ABC123"
          editor: "nvim"
```

**Rendered `.gitconfig`:**
```gitconfig
[user]
    name = John Doe
    email = john@company.com
    signingkey = ABC123

[core]
    editor = nvim

[commit]
    gpgsign = true
```

### Example: SSH Config

**`.ssh/config.tmpl`:**
```
# Generated for {{ hostname }}

Host github.com
    User git
    IdentityFile ~/.ssh/{{ github_key }}

Host work-server
    HostName {{ work_server_host }}
    User {{ work_server_user }}
    Port {{ work_server_port }}
```

**`heimdal.yaml`:**
```yaml
profiles:
  work:
    templates:
      - src: .ssh/config.tmpl
        dest: ~/.ssh/config
        vars:
          github_key: id_ed25519_github
          work_server_host: server.company.com
          work_server_user: jdoe
          work_server_port: "2222"
```

### Example: Environment File with Secrets

**`.env.tmpl`:**
```bash
# Machine: {{ hostname }}
API_URL={{ api_url }}
GITHUB_TOKEN={{ secrets.github_token }}
DB_HOST={{ db_host }}
DB_USER={{ user }}
DB_PASSWORD={{ secrets.db_password }}
```

**`heimdal.yaml`:**
```yaml
profiles:
  work:
    templates:
      - src: .env.tmpl
        dest: ~/.env
        vars:
          api_url: https://api.company.com
          db_host: prod-db.company.com
```

Secrets (`github_token`, `db_password`) are retrieved from the OS keychain at render time. They are never in the config file.

## Commands

### `heimdal template preview`

Preview a rendered template without writing it to disk:

```bash
heimdal template preview .gitconfig.tmpl

# Use a specific profile for variable resolution
heimdal template preview .gitconfig.tmpl --profile work
```

### `heimdal template list`

List all templates defined in the current profile:

```bash
heimdal template list
```

### `heimdal template variables`

Show all variables available for template rendering (system variables + profile vars):

```bash
heimdal template variables

# For a specific profile
heimdal template variables --profile work
```

### Templates During Apply

Templates are automatically rendered as part of `heimdal apply`:

```bash
heimdal apply           # renders all templates, creates symlinks, installs packages
heimdal apply --dry-run # shows what would be rendered without writing anything
```

## Secret Integration

Secrets stored via `heimdal secret add` are available in templates as `{{ secrets.NAME }}`:

```bash
# Store the secret
heimdal secret add github_token --value "ghp_..."
```

```
# In .env.tmpl
GITHUB_TOKEN={{ secrets.github_token }}
```

The secret value is fetched from the OS keychain at render time and is never stored in `heimdal.yaml` or in Git.

See [Secret Management](Secret-Management) for details on storing and managing secrets.

## Best Practices

### Keep Templates in Git, Not Rendered Output

Rendered files should not be committed, especially if they contain secret values:

```gitignore
# .gitignore in your dotfiles repo
.gitconfig
.ssh/config
.env
.aws/credentials
```

### Use System Variables for Machine-Specific Logic

```bash
# In a template
# Generated on {{ hostname }} ({{ os }}) for {{ user }}
```

This makes it easy to know which machine generated a file.

### Use `{{ env.VAR }}` for External Configuration

```bash
# Reference environment variables (e.g., set in ~/.profile)
EDITOR={{ env.EDITOR }}
```

### Validate Before Committing

```bash
heimdal template preview .gitconfig.tmpl
heimdal apply --dry-run
```

### Never Put Secret Values in `vars:`

```yaml
# BAD — secret in plaintext YAML
vars:
  api_key: "sk-1234567890"

# GOOD — store in keychain, reference in template
# heimdal secret add api_key --value "sk-1234567890"
# In template: {{ secrets.api_key }}
```

## Troubleshooting

### Variable Appears as Literal Text in Output

If the output contains `{{ api_url }}` instead of the value, the variable is not defined. Check:

```bash
# See all available variables for the active profile
heimdal template variables

# Preview the rendered output
heimdal template preview <src>
```

Then add the variable to the `vars:` section of the template entry in `heimdal.yaml`.

### Template Not Rendered

- Verify the file ends in `.tmpl`
- Verify the `src` and `dest` paths are listed under `templates:` in the active profile
- Run `heimdal template list` to confirm the template is registered

### Wrong Variable Value

Check which profile is active and which variables it defines:

```bash
heimdal profile current
heimdal template variables --profile <name>
```

## Next Steps

- [Secret Management](Secret-Management) - Store secrets securely
- [Profile System](Profile-System) - Manage multiple configurations
- [Dotfile Management](Dotfile-Management) - Manage dotfiles
- [Configuration](Configuration) - Full configuration reference
