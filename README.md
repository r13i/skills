# skills

My collection of [Claude Code](https://claude.com/claude-code) agent skills. Drop any of these into `~/.claude/skills/` (user-wide) or `.claude/skills/` in a project, and Claude Code picks them up automatically.

## Skills

| Skill | What it does |
|---|---|
| [`tldr`](tldr/SKILL.md) | Shapes every response for an ADHD reader: lead with the next action, number the steps, verify repo/git state before instructing, concrete time estimates, no preamble/recap. Written to ASD-STE100 Simplified Technical English. |
| [`commit-session`](commit-session/SKILL.md) | End-of-session shipping: stages the session's changes and generates a conventional commit message. |
| [`neon-postgres`](neon-postgres/SKILL.md) | Guides and best practices for Neon Serverless Postgres: local dev, connection methods, auth, data API, CLI, platform SDKs. |

## Structure

Each skill is a directory with a `SKILL.md`: YAML frontmatter (`name`, `description` — the description doubles as the trigger hint for the model) followed by the instructions.

```
skills/
  tldr/SKILL.md
  commit-session/SKILL.md
  neon-postgres/SKILL.md
```

## License

MIT — use, copy, adapt freely.
