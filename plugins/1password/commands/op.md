---
description: Read a secret from 1Password, or run a command with secrets injected, via the op CLI
argument-hint: [item/field to read, or "run <command>"]
allowed-tools: Bash(op:*)
disable-model-invocation: true
---

Use the 1Password `op` CLI to handle this request: **$ARGUMENTS**

Follow the rules in the `onepassword` skill. In short:

- **No argument given** - run `op whoami` (sign in with `eval $(op signin)` if needed), then `op vault list` and `op item list` to show what's available.
- **An item / field to read** - find the matching item (`op item list`, `op item get`) and read the value with `op read "op://<vault>/<item>/<field>"`. Do NOT print the resolved secret into the chat; confirm what you read and where it's needed without echoing the value.
- **`run <command>`** - execute the command with secrets injected: `op run -- bash -c '<command>'` (add `--env-file=<file>` if the user has one of `op://` references). Keep the whole pipeline inside the single `op run`.

Never write a resolved secret to a file or pass it as a visible argument.
