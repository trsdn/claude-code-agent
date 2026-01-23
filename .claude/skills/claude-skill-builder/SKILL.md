---
name: claude-skill-builder
description: Create and maintain Agent Skills for Claude Code. Use this skill when setting up new skills, skill directories, or SKILL.md files. Helps scaffold project skills in .claude/skills/ or personal skills in ~/.claude/skills/.
---

# Claude Code Skill Builder

This skill helps you create, organize, and maintain Agent Skills for Claude Code following the [Agent Skills specification](https://agentskills.io/specification).

## When to Use This Skill

- Creating a new skill for Claude Code
- Setting up a skill directory structure
- Writing SKILL.md files with proper frontmatter
- Adding supporting files (scripts, references, assets)

## Skill Locations

| Scope | Location | Availability |
|-------|----------|--------------|
| Project | `.claude/skills/<skill-name>/SKILL.md` | This project only |
| Personal | `~/.claude/skills/<skill-name>/SKILL.md` | All your projects |
| Plugin | `<plugin>/skills/<skill-name>/SKILL.md` | Where plugin enabled |

## SKILL.md Format

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it (max 1024 chars)
---
```

### Optional Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it
license: Apache-2.0
disable-model-invocation: true  # Only manual /skill-name invocation
user-invocable: false           # Only Claude can invoke
allowed-tools: Read, Grep, Glob, Bash
model: sonnet                   # sonnet, opus, haiku, or inherit
context: fork                   # Run in subagent
agent: Explore                  # Which subagent to use
---
```

### Name Requirements

- 1-64 characters
- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens
- Must match parent directory name

## Directory Structure

```
skill-name/
├── SKILL.md           # Required: main instructions
├── scripts/           # Optional: executable code
│   └── helper.py
├── references/        # Optional: documentation
│   └── REFERENCE.md
└── assets/            # Optional: templates, resources
    └── template.md
```

## Skill Content Types

### Reference Content (Guidelines)
For background knowledge Claude applies to work:

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

### Task Content (Workflows)
For step-by-step actions, often with `disable-model-invocation: true`:

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

## Advanced Features

### Dynamic Context Injection

Use `!`command`` syntax to inject shell output:

```markdown
## Current State
- Git status: !`git status --short`
- Branch: !`git branch --show-current`
```

### Subagent Execution

Add `context: fork` to run in isolated subagent:

```yaml
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---
```

### Preloaded Skills in Subagents

Reference skills in subagent `skills:` field:

```yaml
# In .claude/agents/api-developer.md
---
name: api-developer
description: Implement API endpoints
skills:
  - api-conventions
  - error-handling-patterns
---
```

## Best Practices

1. **Keep SKILL.md under 500 lines** - Move detailed reference to separate files
2. **Write clear descriptions** - Include trigger phrases and use cases
3. **Use progressive disclosure** - Only load content when needed
4. **Reference files from SKILL.md** - So Claude knows what's available
5. **Test both invocation modes** - Manual `/skill-name` and automatic

## Example: Create a New Skill

```bash
# Create skill directory
mkdir -p .claude/skills/my-skill

# Create SKILL.md
cat > .claude/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Description of what this skill does and when to use it
---

# My Skill

## Instructions
Step-by-step guidance for Claude to follow...

## Examples
Concrete examples of using this skill...
EOF
```

## Resources

- [Skills Guide](https://code.claude.com/docs/en/skills)
- [Agent Skills Specification](https://agentskills.io/specification)
- [Agent Skills Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Anthropic Skills Repository](https://github.com/anthropics/skills)
