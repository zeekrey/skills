# skills

The agent skills I use every day, inspired by [tstack](https://github.com/t3dotgg/tstack). They work in Claude Code, Codex, Pi, and other harnesses that support the `SKILL.md` format.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `commit-and-pr` | "commit" / "file a PR" | Writes short past-tense commit messages (max 5 words, no conventional commits) and files PRs with a plain-language summary, before/after user-facing screenshots, and highlighted code diffs. |

## Install

```bash
git clone https://github.com/zeekrey/skills
cp -R skills/skills/* ~/.claude/skills/   # Claude Code
cp -R skills/skills/* ~/.codex/skills/    # Codex
cp -R skills/skills/* ~/.pi/agent/skills/ # Pi
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`) for filing pull requests.

## Make them yours

These are starting points. Edit them or override personal preferences in your `CLAUDE.md` or `AGENTS.md` so you can update the skills without losing your own conventions.

## License

[MIT](LICENSE)
