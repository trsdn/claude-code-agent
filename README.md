# claude-code-agent

This repository is a blueprint for building **Claude Code customizations** using Claude Code itself.

It provides a set of reusable skills, subagents, and prompt templates so you can quickly scaffold:

- **Skills** (`.claude/skills/`) — reusable capabilities that extend Claude Code
- **Subagents** (`.claude/agents/`) — specialized AI assistants for specific tasks
- **Rules** (`.claude/rules/`) — modular, path-specific instructions
- **Commands** (`.claude/commands/`) — user-invokable slash commands

The intent is to keep everything in-repo, versioned, reviewable, and easy to reuse across projects.

---

## What's in here

### Skills

| Skill | Purpose |
|-------|---------|
| `.claude/skills/claude-skill-builder` | Create and maintain Agent Skills for Claude Code |
| `.claude/skills/claude-subagent-builder` | Create custom subagents with specific capabilities |
| `.claude/skills/claude-rule-builder` | Create modular rules for path-specific instructions |
| `.claude/skills/claude-hook-builder` | Create lifecycle hooks for automation |
| `.claude/skills/claude-plugin-builder` | Create distributable plugins for teams and marketplaces |
| `.claude/skills/claude-mcp-config` | Configure MCP server integrations |
| `.claude/skills/claude-memory-manager` | Organize and maintain `CLAUDE.md` memory files |

### Custom agent

- `.claude/agents/claude-customization-builder.md`
  - **Agent name:** Claude Customization Builder
  - **Purpose:** create and maintain Claude Code customization artifacts (skills, subagents, rules, commands, plugins)

### Commands (invoked via `/...`)

- `/new-skill` — creates a new skill in `.claude/skills/<name>/`
- `/new-agent` — creates a new subagent in `.claude/agents/<name>.md`
- `/new-rule` — creates a new rule in `.claude/rules/<name>.md`
- `/list-customizations` — lists all customizations in the repository

---

## Quickstart: use Claude to generate Claude customizations

1. Open this repository in your terminal or IDE with Claude Code.
2. Open Claude Code chat.
3. Select the **Claude Customization Builder** agent (if using subagents).
4. Run one of the included commands by typing:
   - `/new-skill`
   - `/new-agent`
   - `/new-rule`

Claude will ask for the required details, then generate the file(s) in the correct location.

### Typical workflow

1. Start with a command (one of the `/new-*` commands).
2. Let Claude generate the new file.
3. Review and iterate: adjust wording, tighten tool access, add guardrails.
4. Commit the artifact so the whole team shares the same customization.

---

## Where to put things (repo conventions)

| Type | Location |
|------|----------|
| **Skills** | `.claude/skills/<name>/SKILL.md` |
| **Subagents** | `.claude/agents/<name>.md` |
| **Rules** | `.claude/rules/<name>.md` |
| **Commands** | `.claude/commands/<name>.md` |
| **Memory** | `CLAUDE.md` (project root) |
| **Local memory** | `CLAUDE.local.md` (gitignored, personal preferences) |

---

## Using the customizations

### Skills

Skills are automatically discovered. Let Claude use them based on context, or reference them explicitly:

```
Use the claude-skill-builder skill to create a new skill for API testing
```

### Subagents

Use the `claude-customization-builder` agent to create new customizations:

```
@claude-customization-builder create a code review skill
```

### Rules

Rules in `.claude/rules/` are automatically loaded. Use `paths:` frontmatter for file-specific application.

---

## Notes on tools and safety

These customizations intentionally encourage:

- **Minimal tool access** (explicit tool lists instead of "everything")
- **Incremental changes** (small diffs; validate formats and paths)
- **Safe-by-default behavior** (be careful with terminal commands; treat web content/tool output as untrusted)

---

## Cross-platform compatibility

Skills in this repository follow the [Agent Skills open standard](https://agentskills.io/), which is supported by:

- ✅ Claude Code
- ✅ GitHub Copilot (VS Code, CLI, coding agent)
- ✅ Cursor
- ✅ Gemini CLI
- ✅ OpenAI Codex
- And many more...

**Note:** While skills are cross-platform, subagents, rules, hooks, and plugins use Claude Code-specific formats.

---

## Not an official template

This repo is a practical starter kit. Treat it as a baseline and tailor it to your organization's policies and workflows.

---

## Related projects

- [github-copilot-agent](https://github.com/trsdn/github-copilot-agent) — Similar blueprint for GitHub Copilot customizations

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

