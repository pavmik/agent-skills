---
name: 1password
description: Read and manage secrets and passwords in 1Password inside Claude Code via the op CLI - read any vault item/field, get TOTP codes, discover vaults and items, inject secrets into a command with op run, or create/update items. Use when a command fails with a missing or empty credential env var, when the user asks to "load secrets" / "run with op" / "get a password from 1Password", or whenever a task needs a credential that lives in 1Password.
---

# 1Password - secrets on demand

Read (and, when asked, manage) credentials from 1Password at the moment a task needs them, using the `op` CLI (v2+). Nothing is loaded into the environment up front, so no secret sits in the shell longer than the command that uses it.

## Key constraint

Each Bash tool call is a fresh shell - exported env vars do NOT carry over to the next call, and MCP servers never see them. There is no "load once for the whole session". Either wrap each command that needs a secret in `op run`, or read the value at the moment you need it.

## Authentication

Check first - if this prints an account, you are signed in and can skip the rest:

```bash
op whoami
```

`op` supports three auth methods:

- **Desktop app integration** (best for local dev): unlock the 1Password app, enable Settings - Developer - Integrate with 1Password CLI. Biometric unlock then covers `op`, and the session is cached for a few minutes so the prompt fires at most once per window.
- **Manual sign-in**: `eval $(op signin)` (add `--account <account>` with more than one account).
- **Service account** (headless / CI): set `OP_SERVICE_ACCOUNT_TOKEN` - no interactive unlock.

## Common operations

### Read one secret value

```bash
op read "op://<vault>/<item>/<field>"
```

Example: `op read "op://Private/GitHub token/credential"`. Reference format is always `op://<vault>/<item>/<field>`.

### Get a one-time password (TOTP)

```bash
op item get "<item>" --vault <vault> --otp
```

### Discover what's available

When you know a credential exists but not its exact reference - list, find the item, then read the field:

```bash
op vault list
op item list --vault <vault>                              # add --tags <tag> to filter
op item get "<item>" --vault <vault>                      # full item
op item get "<item>" --vault <vault> --fields label=credential   # one field
```

### Inject secrets into a command (op run)

Runs a command with secrets injected into that one process only, and **masks them in output by default**. Keep the whole pipeline inside a single `op run -- bash -c '...'` so the var stays in scope:

```bash
# inline reference resolved from an env-file of op:// references
op run --env-file=./secrets.env -- bash -c 'curl -s -u "${API_KEY}:x" https://api.example.com/...'
```

An env-file holds `op://` references (never the secret values), one per line, e.g. `API_KEY=op://Private/Example API/credential`. Re-wrap each separate command - the env does not persist to the next Bash call. Pass `--no-masking` only when the consuming command needs the raw value and you are NOT echoing it. For templating a whole config file instead of running a command, use `op inject -i template.tpl -o config`.

## Creating / updating items

Only when the user explicitly asks to store or change a secret:

```bash
op item create --category "API Credential" --vault <vault> --title "<item>" credential=<value>
op item create --category login --vault <vault> --title "<item>" --generate-password=32   # generate a new password
op item edit "<item>" --vault <vault> credential=<new-value>
op item delete "<item>" --vault <vault>                   # destructive - confirm with the user first
```

Prefer passing values via stdin or a variable over a literal CLI argument, so the secret does not land in shell history.

## Security rules

- **Never** print a resolved secret into the chat, write it to a file, or pass it as a visible command argument. Keep values inside the `op run` subprocess env, or pipe them straight into the consuming command.
- Prefer reading a single field over dumping a whole item.
- `op run` masks by default - keep it on; use `--no-masking` only inside `op run` and never echo the result.
- Treat env-files of `op://` references as safe to commit; treat any file containing resolved values as a secret to be deleted, not stored. Add such files to `.gitignore`.
- `op item delete` and `op item edit` are irreversible - confirm the exact item and vault with the user before running them.
