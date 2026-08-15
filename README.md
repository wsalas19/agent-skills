# Agent Skills

A collection of custom skills for Claude Code, designed to streamline development workflows and extend Claude's capabilities with reusable, domain-specific instructions.

## About

This repository serves as a personal library of skills I've created for use with Claude Code. Skills are packaged instructions that can be invoked via slash commands (e.g., `/pr-draft-dev`) to perform specific tasks consistently.

Skills in this repo are designed to be:
- **Reusable** — invoked multiple times across different projects
- **Shareable** — easily distributed and used by others
- **Composable** — can be combined with other tools and workflows

## Available Skills

### `/pr-draft-dev`
Generates insightful pull request descriptions by analyzing git diff changes between the current branch and `develop`.

**Usage:**
```
/pr-draft-dev
```

**Output:** A markdown PR description following a structured template including:
- Summary with rationale & context
- Overview of file changes
- Technical details & risk assessment
- Manual testing steps & checklist

---

### `/pr-review-planner`
Reads reviewer comments from a GitHub PR and produces a structured plan to address every comment.

**Usage:**
```
/pr-review-planner <github-pr-url | owner/repo#123 | 123>
```

**Examples:**
- `/pr-review-planner https://github.com/owner/repo/pull/42`
- `/pr-review-planner owner/repo#42`
- `/pr-review-planner 42` (uses current repo)

**Output:** A categorized plan (`pr-<NUMBER>-review-plan.md`) with:
- Blocking issues
- Bugs
- Design feedback
- Nits (batched)
- Open questions
- Recommended order of operations

**Requirements:** GitHub CLI (`gh`) installed and authenticated.

---

## Project Structure

```
agent-skills/
├── README.md                 # This file
├── pr-draft-dev/
│   └── SKILL.md             # Skill definition
└── pr-review-planner/
    └── SKILL.md             # Skill definition
```

Each skill is contained in its own directory with a `SKILL.md` file that defines:
- The skill's metadata (name, description, arguments)
- Allowed tools and permissions
- The step-by-step instructions Claude follows

## How Skills Work

Skills are loaded from `~/.claude/skills/` (user-level) or `.claude/skills/` (project-level). This repo is intended to be:

1. **A working directory** — Where you create and test new skills
2. **A backup/library** — Track your skills in git for version control
3. **A shareable resource** — Distribute skills to the community

### Installing a Skill

To use a skill from this repository, create a symlink in your Claude skills directory:

```bash
# On Windows (PowerShell)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\pr-draft-dev" -Target "C:\Users\wasal\Documents\code\agent-skills\pr-draft-dev"

# On macOS/Linux
ln -s ~/Documents/code/agent-skills/pr-draft-dev ~/.claude/skills/pr-draft-dev
```

Or copy the directory directly:
```bash
cp -r pr-draft-dev ~/.claude/skills/
```

## Creating a New Skill

1. **Create a new directory** for your skill:
   ```bash
   mkdir my-new-skill
   ```

2. **Create a `SKILL.md` file** with frontmatter and instructions:
   ```markdown
   ---
   name: my-new-skill
   description: Brief one-line description of what this skill does
   argument-hint: "<optional-argument>"
   allowed-tools:
     - Bash
     - Read
   disable-model-invocation: false
   ---

   Your skill instructions go here. Claude will follow these steps
   when invoked via /my-new-skill.
   ```

3. **Test it** by invoking in Claude Code:
   ```
   /my-new-skill
   ```

4. **Track it in git** when it works:
   ```bash
   git add my-new-skill/
   git commit -m "Add my-new-skill"
   ```

## Skill Metadata Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Unique identifier used as the slash command |
| `description` | string | ✅ | One-line summary shown in `/help` and skills list |
| `argument-hint` | string | ❌ | Placeholder text shown when skill accepts arguments |
| `allowed-tools` | list | ❌ | Tools the skill may use (Bash, Read, Write, Edit, etc.) |
| `disable-model-invocation` | boolean | ❌ | If `true`, prevents spawning sub-agents |

## Contributing

This is primarily a personal library, but feel free to:
- Fork this repo for your own skills
- Submit issues for bugs or improvements
- Share your own skill ideas via issues or PRs

## Resources

- [Claude Code Documentation](https://claude.ai/code/docs)
- [Skills Reference](https://claude.ai/code/docs/skills)
- [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-agent-sdk)

## License

MIT

---

*Created and maintained by William Salas*
