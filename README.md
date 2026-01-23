# Claude Code Agent

> A blueprint repository for Claude Code customizations: skills, subagents, rules, hooks, and memory files.

This repository provides ready-to-use templates and examples for customizing [Claude Code](https://code.claude.com) - Anthropic's AI-powered coding assistant for the terminal and IDE.

## What's Inside

### Skills (`.claude/skills/`)
Reusable capabilities that extend Claude Code's functionality. Skills follow the [Agent Skills open standard](https://agentskills.io/).

| Skill | Description |
|-------|-------------|
| `claude-skill-builder` | Create and maintain Agent Skills for Claude Code |
| `claude-subagent-builder` | Create custom subagents with specific capabilities |
| `claude-rule-builder` | Create modular rules for path-specific instructions |
| `claude-hook-builder` | Create lifecycle hooks for automation |
| `claude-plugin-builder` | Create distributable plugins for teams and marketplaces |
| `claude-mcp-config` | Configure MCP server integrations |
| `claude-memory-manager` | Organize and maintain CLAUDE.md memory files |

### Subagents (`.claude/agents/`)

Specialized AI assistants for specific tasks with custom prompts, tool access, and permissions.

| Agent | Description |
|-------|-------------|
| `claude-customization-builder` | Meta-agent for creating Claude Code customizations |

### Commands (`.claude/commands/`)

User-invokable slash commands for this repository.

| Command | Description |
|---------|-------------|
| `/new-skill` | Create a new skill in this repository |
| `/new-agent` | Create a new subagent in this repository |
| `/new-rule` | Create a new rule in this repository |
| `/list-customizations` | List all customizations in this repository |

### Rules (`.claude/rules/`)

Modular, path-specific instructions that apply to specific file types or directories.

### Memory (`CLAUDE.md`)

Project-level memory file with repository context and conventions.

## Quick Start

### Option 1: Clone and customize

```bash
git clone https://github.com/trsdn/claude-code-agent.git
cd claude-code-agent
```

### Option 2: Copy specific customizations

Copy the `.claude/` directory to your project:

```bash
cp -r path/to/claude-code-agent/.claude your-project/
```

### Option 3: Use as submodule

```bash
git submodule add https://github.com/trsdn/claude-code-agent.git .claude/blueprint
```

## Claude Code Customization Types

| Type | Location | Purpose |
|------|----------|---------|
| **Skills** | `.claude/skills/<name>/SKILL.md` | Reusable capabilities with instructions, scripts, and resources |
| **Subagents** | `.claude/agents/<name>.md` | Specialized assistants with custom prompts and tool access |
| **Rules** | `.claude/rules/*.md` | Path-specific instructions (supports glob patterns) |
| **Memory** | `CLAUDE.md` or `.claude/CLAUDE.md` | Project-wide context and conventions |
| **Local Memory** | `CLAUDE.local.md` | Personal preferences (gitignored) |
| **Hooks** | `settings.json` or frontmatter | Lifecycle automation scripts |

## Using the Customizations

### Skills
Skills are automatically discovered. Invoke them with `/skill-name` or let Claude use them automatically based on context.

```
/claude-skill-builder create a new skill for API testing
```

### Subagents
Use the `/agents` command to manage subagents, or let Claude delegate automatically.

```
Use the claude-customization-builder agent to create a code review skill
```

### Rules
Rules in `.claude/rules/` are automatically loaded. Use `paths:` frontmatter for file-specific rules.

## Official Resources

### Documentation
- [Claude Code Documentation](https://code.claude.com/docs)
- [Skills Guide](https://code.claude.com/docs/en/skills)
- [Subagents Guide](https://code.claude.com/docs/en/sub-agents)
- [Memory Management](https://code.claude.com/docs/en/memory)
- [Hooks Reference](https://code.claude.com/docs/en/hooks)
- [Settings Reference](https://code.claude.com/docs/en/settings)

### Standards
- [Agent Skills Specification](https://agentskills.io/specification)
- [Agent Skills Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

### Example Skills
- [Anthropic Skills Repository](https://github.com/anthropics/skills)
- [Agent Skills Reference Library](https://github.com/agentskills/agentskills)

## Cross-Platform Compatibility

This repository follows the [Agent Skills open standard](https://agentskills.io/), which is supported by:

- ✅ Claude Code
- ✅ GitHub Copilot (VS Code, CLI, coding agent)
- ✅ Cursor
- ✅ Gemini CLI
- ✅ OpenAI Codex
- And many more...

**Note:** While skills are cross-platform, subagents, rules, hooks, and plugins use Claude Code-specific formats.

## Repository Structure

```
claude-code-agent/
├── .claude/
│   ├── skills/                    # Agent Skills
│   │   ├── claude-skill-builder/
│   │   ├── claude-subagent-builder/
│   │   ├── claude-rule-builder/
│   │   ├── claude-hook-builder/
│   │   ├── claude-plugin-builder/
│   │   ├── claude-mcp-config/
│   │   └── claude-memory-manager/
│   ├── agents/                    # Custom Subagents
│   │   └── claude-customization-builder.md
│   ├── commands/                  # Slash Commands
│   │   ├── new-skill.md
│   │   ├── new-agent.md
│   │   ├── new-rule.md
│   │   └── list-customizations.md
│   ├── rules/                     # Modular Rules
│   │   ├── skill-conventions.md
│   │   └── agent-conventions.md
│   └── settings.example.json      # Example settings
├── CLAUDE.md                      # Project memory
├── README.md
└── ...
```

## Related Projects

- [github-copilot-agent](https://github.com/trsdn/github-copilot-agent) - Similar blueprint for GitHub Copilot customizations

## License

MIT License - See [LICENSE](LICENSE) for details.
