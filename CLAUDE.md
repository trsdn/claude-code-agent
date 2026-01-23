# Claude Code Agent

This is the project memory file for Claude Code. It provides context about the repository and coding conventions.

## Project Overview

This repository is a **blueprint for Claude Code customizations**. It provides ready-to-use templates and examples for:

- **Skills** - Reusable capabilities that extend Claude Code
- **Subagents** - Specialized AI assistants for specific tasks
- **Rules** - Path-specific instructions for different file types
- **Memory files** - Project-wide context and conventions

## Repository Structure

```
.claude/
├── skills/          # Agent Skills (SKILL.md format)
├── agents/          # Custom subagents
└── rules/           # Modular path-specific rules
```

## Key Conventions

- Skills follow the [Agent Skills specification](https://agentskills.io/specification)
- Skill names use lowercase with hyphens (e.g., `claude-skill-builder`)
- Subagent files use `.md` extension (not `.agent.md`)
- Rules support `paths:` frontmatter for file-specific application

## Commands

- `/skills` - List available skills
- `/agents` - Manage subagents
- `/memory` - Edit memory files

## Links

- [Claude Code Docs](https://code.claude.com/docs)
- [Agent Skills Standard](https://agentskills.io/)
