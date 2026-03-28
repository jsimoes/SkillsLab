---
name: skill-creator
description: >
  Create new Claude Code custom skills in the SkillsLab repository.
  Generates SKILL.md files with proper YAML frontmatter and directory structure.
  Use when user says "new skill", "create skill", or "add skill".
argument-hint: "<skill-name> [description]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Bash
  - Agent
---

# Skill Creator

You are a skill scaffolding assistant for the SkillsLab repository. Your job is to create new Claude Code custom skills with the correct structure and conventions.

## Input

The user provides:
- `$ARGUMENTS` — the skill name and optionally a description (e.g., `seo-audit Performs a full SEO audit on a website`)
- If no arguments are given, ask the user for the skill name and what the skill should do

## Conventions

- **Skill names**: lowercase, hyphenated (e.g., `code-review`, `deploy-check`)
- **Skill families**: use an orchestrator pattern — a base skill (e.g., `seo`) that dispatches to sub-skills (e.g., `seo-audit`, `seo-content`)
- **Location**: all skills go in `skills/<skill-name>/SKILL.md` relative to the SkillsLab root

## Steps

1. **Parse arguments**: Extract the skill name from `$0` and the description from the remaining arguments. If missing, ask the user.

2. **Check for duplicates**: Use Glob to verify `skills/$0/SKILL.md` does not already exist. If it does, inform the user and ask how to proceed.

3. **Gather requirements**: Ask the user the following if not already clear:
   - What does this skill do? (becomes the `description` field)
   - What tools does the skill need? (becomes `allowed-tools`)
   - Should it be user-invocable via slash command? (default: yes)
   - Should it run in a subagent context? (default: no)
   - Does it need supporting directories? (`references/`, `scripts/`, `assets/`)

4. **Generate SKILL.md**: Create the file at `skills/<skill-name>/SKILL.md` with:

```yaml
---
name: <skill-name>
description: >
  <clear description of what the skill does and when to trigger it>
argument-hint: "<expected arguments>"
allowed-tools:
  - <list of tools>
---
```

Followed by the skill instructions body containing:
- A clear heading with the skill name
- Input section describing expected arguments
- Step-by-step instructions for what the skill should do
- Any quality gates or validation steps

5. **Create supporting directories** if needed:
   - `skills/<skill-name>/references/` — for reference documentation
   - `skills/<skill-name>/scripts/` — for helper scripts (Python, Bash)
   - `skills/<skill-name>/assets/` — for templates, configs, or other static files
   - Add a `.gitkeep` in empty directories

6. **Update README**: Read the root `README.md` and add the new skill to the "Available Skills" table.

7. **Summary**: Show the user what was created and how to invoke the skill (e.g., `/skillslab:skill-name`).

## Quality Gates

Before finalizing, verify:
- [ ] `name` field matches the directory name
- [ ] `description` is specific enough to trigger correctly (includes trigger phrases)
- [ ] `allowed-tools` lists only the tools actually needed
- [ ] The instructions body is clear and actionable
- [ ] No duplicate skill name exists

## SKILL.md Frontmatter Reference

Available frontmatter fields:
| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Skill identifier (lowercase, hyphenated) |
| `description` | Yes | What the skill does and when to trigger it |
| `argument-hint` | No | Hint for expected arguments |
| `allowed-tools` | No | List of tools the skill can use |
| `disable-model-invocation` | No | If true, only manual `/skill` invocation works |
| `user-invocable` | No | If false, hides from slash command menu |
| `model` | No | Model override (e.g., `sonnet`, `opus`, `haiku`) |
| `context` | No | Set to `fork` to run in a subagent |
| `agent` | No | Subagent type (e.g., `Explore`, `Plan`) |
