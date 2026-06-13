# agent-skills

A [Claude Code](https://claude.com/claude-code) plugin marketplace - skills and commands I use and share.

## Plugins

| Plugin | What it does |
|---|---|
| [`onepassword`](plugins/onepassword/) | Read and manage 1Password secrets on demand via the `op` CLI (read items/fields, TOTP, `op run` injection, create/update items), plus an `/op` command. Keeps credentials out of your shell environment. |

## Install

Add this repo as a marketplace, then install a plugin:

```
/plugin marketplace add pavmik/agent-skills
/plugin install onepassword@pavmik-agent-skills
```

After install you get:
- the **onepassword skill** - loads automatically when a task needs a 1Password credential
- the **`/onepassword:op`** command - read a secret or run a command with secrets injected, on demand

### Requirements

- [1Password CLI](https://developer.1password.com/docs/cli/get-started/) v2+ (`op`)
- Signed in via the desktop app integration, `op signin`, or a service account token

## License

[MIT](LICENSE)
