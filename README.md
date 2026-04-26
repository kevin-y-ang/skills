# skills

Personal collection of agent skills for Claude Code, Cursor, and other coding agents that load skills from a directory tree.

Each subdirectory is a self-contained skill consisting of a `SKILL.md` (with YAML frontmatter for `name` + `description`) plus optional `references/` and `scripts/`.

## Skills

| Skill | What it does |
|---|---|
| [`continue-claude-code`](./continue-claude-code/) | Resume a Claude Code session by locating its JSONL transcript, reconstructing context (goal, decisions, completed work, stopping point), classifying tasks as DONE / PARTIAL / NOT DONE, and continuing execution from the exact stopping point without redoing finished work. |

## Install

Symlink the skills you want into your agent's skill directory.

**Claude Code (global)**

```bash
ln -s "$(pwd)/continue-claude-code" ~/.claude/skills/continue-claude-code
```

**Cursor (personal)**

```bash
ln -s "$(pwd)/continue-claude-code" ~/.cursor/skills/continue-claude-code
```

**Cursor (project-scoped)**

```bash
ln -s "$(pwd)/continue-claude-code" <repo>/.cursor/skills/continue-claude-code
```

Symlinking keeps the skill in sync with this repo. Copy instead (`cp -R`) if you want a frozen snapshot.

## Skill format

Each `SKILL.md` follows the [Anthropic Agent Skills spec](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview):

```markdown
---
name: my-skill
description: What the skill does and when to use it. Include trigger terms.
---

# My Skill

Body of the skill (workflow, examples, references).
```

See Anthropic's [skill authoring best practices](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/best-practices) for guidance.
