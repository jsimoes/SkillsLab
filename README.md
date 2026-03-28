# SkillsLab

A curated library of Claude Code custom skills, packaged as a plugin for easy reuse across projects.

## Installation

Install as a Claude Code plugin in any project:

```bash
claude plugin add jose/SkillsLab
```

Skills become available as slash commands prefixed with `skillslab:` (e.g., `/skillslab:skill-creator`).

## Available Skills

| Skill | Description | Command |
|-------|-------------|---------|
| skill-creator | Create new Claude Code custom skills with proper structure | `/skillslab:skill-creator <name> [description]` |

## Adding New Skills

Use the skill-creator to scaffold a new skill:

```
/skillslab:skill-creator my-new-skill Description of what it does
```

Or create manually:

1. Create a directory: `skills/<skill-name>/`
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`, `allowed-tools`)
3. Optionally add `references/`, `scripts/`, or `assets/` subdirectories

### Naming Conventions

- Lowercase, hyphenated names (e.g., `code-review`, `deploy-check`)
- For skill families, use an orchestrator + sub-skills pattern (e.g., `seo` dispatches to `seo-audit`, `seo-content`)

## Project Structure

```
SkillsLab/
├── .claude-plugin/plugin.json    # Plugin manifest
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md              # Skill definition
│       ├── references/           # Reference docs (optional)
│       ├── scripts/              # Helper scripts (optional)
│       └── assets/               # Templates, configs (optional)
├── .gitignore
├── LICENSE
└── README.md
```

## License

MIT
