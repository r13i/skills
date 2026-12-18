# skills

My collection of [Claude Code](https://claude.com/claude-code) agent skills. Drop any of these into `~/.claude/skills/` (user-wide) or `.claude/skills/` in a project, and Claude Code picks them up automatically.

## Skills

| Skill | What it does |
|---|---|
| [`tldr`](tldr/SKILL.md) | Shapes every reply for a busy engineer who only glances: caveman style, signal only, every open action visible, a `Close:` line at the end. |
| [`commit-session`](commit-session/SKILL.md) | End-of-session shipping: stages the session's changes and generates a conventional commit message. |

## Structure

Each skill is a directory with a `SKILL.md`: YAML frontmatter (`name`, `description` — the description doubles as the trigger hint for the model) followed by the instructions.

```
skills/
  tldr/SKILL.md
  commit-session/SKILL.md
```

## License

MIT — use, copy, adapt freely.
