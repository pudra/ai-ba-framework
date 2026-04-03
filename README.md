# AI BA Framework

AI-powered Business Analyst workflow for Claude Code. Shared commands, templates, and context files that give every team member consistent, high-quality requirements output.

## Quick Start

1. Clone this repo into your project (or add as a submodule)
2. Open Claude Code in the project directory
3. Run `/brief` with a stakeholder request to generate a structured brief
4. Run `/story` to convert the brief into a user story with acceptance criteria

## Commands

| Command | What It Does |
|---------|-------------|
| `/brief` | Turns a vague stakeholder request into a structured brief with scope, assumptions, and open questions |
| `/story` | Converts a brief into a complete user story with Given/When/Then acceptance criteria |
| `/review` | Reviews a story for completeness — flags missing error handling, security gaps, edge cases |
| `/testplan` | Generates test scenarios from a story (happy path, edge cases, error scenarios) |
| `/impact` | Analyses the codebase to identify which modules, APIs, and tables a change affects |
| `/handoff` | Creates a developer implementation brief with technical approach and AC mapping |

## Structure

```
CLAUDE.md                    — Organization-level AI instructions
.claude/commands/            — Slash commands (the workflow engine)
context/
  domain-glossary.md         — Business terms the AI must use correctly
  tech-stack.md              — Current technology landscape
  team-conventions.md        — Team standards and processes
templates/                   — Blank document templates
```

## Customisation

- Edit `context/domain-glossary.md` to add your business terminology
- Edit `context/tech-stack.md` to match your stack
- Edit `context/team-conventions.md` to reflect your team's process
- Modify any command in `.claude/commands/` to adjust output format

Changes take effect immediately — every command reads context files before producing output.

## Deliverables

- [Command Cheat Sheet](BA-Command-Cheat-Sheet.md) — one-page reference
- [Custom GPT Migration Guide](Custom-GPT-Migration-Guide.md) — how to port ChatGPT custom GPTs to this framework
