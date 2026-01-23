# Claude Code Agent

This is the project memory file for Claude Code. It provides context about the repository and coding conventions.

## Project Overview

This repository is a **blueprint for Claude Code customizations**. It provides ready-to-use templates and examples for:

- **Skills** - Reusable capabilities that extend Claude Code
- **Subagents** - Specialized AI assistants for specific tasks
- **Rules** - Path-specific instructions for different file types
- **Hooks** - Lifecycle automation scripts
- **Plugins** - Distributable packages for teams
- **MCP Servers** - External tool integrations
- **Commands** - User-invokable slash commands
- **Memory files** - Project-wide context and conventions

## Repository Structure

```
.claude/
├── skills/          # Agent Skills (SKILL.md format)
├── agents/          # Custom subagents
├── commands/        # Slash commands for this repo
├── rules/           # Modular path-specific rules
└── settings.example.json  # Example settings template
```

## Key Conventions

- Skills follow the [Agent Skills specification](https://agentskills.io/specification)
- Skill names use lowercase with hyphens (e.g., `claude-skill-builder`)
- Subagent files use `.md` extension (not `.agent.md`)
- Rules support `paths:` frontmatter for file-specific application
- Commands are user-invoked with `/command-name`

## Repository Commands

- `/new-skill <name>` - Create a new skill
- `/new-agent <name>` - Create a new subagent
- `/new-rule <name>` - Create a new rule
- `/list-customizations` - List all customizations

## Links

- [Claude Code Docs](https://code.claude.com/docs)
- [Agent Skills Standard](https://agentskills.io/)
