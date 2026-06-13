# agent-skills

A collection of [Claude Code](https://claude.com/claude-code) skills I use and share. Each top-level folder is one skill - a `SKILL.md` plus any supporting files.

## Skills

| Skill | What it does |
|---|---|
| [`1password`](1password/) | Read and manage secrets/passwords from 1Password on demand via the `op` CLI, instead of keeping them in your shell environment. |

## Install a skill

Copy the skill folder into your Claude Code skills directory (global, or `.claude/skills/` inside a project):

```bash
git clone https://github.com/pavmik/agent-skills.git
cp -r agent-skills/1password ~/.claude/skills/1password
```

Claude Code loads a skill automatically when a task matches its description, or you can invoke it explicitly.

## License

[MIT](LICENSE)
