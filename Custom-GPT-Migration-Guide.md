
# Migrating Custom GPTs to Claude Code Commands
## A Practical Guide for Business Analysts

---

## Why Migrate?

Custom GPTs run in a browser and depend on copy-pasting context every time. Claude Code commands live inside your project repository, share context automatically through CLAUDE.md, and produce results that are consistent across your entire team.

---

## What Maps to What

| Custom GPT Feature       | Claude Code Equivalent              | Notes                                          |
|--------------------------|--------------------------------------|-------------------------------------------------|
| GPT Instructions         | `.claude/commands/your-command.md`   | One markdown file per command                  |
| GPT Name                 | Filename (e.g. `brief.md`)          | Filename becomes the `/brief` command          |
| Knowledge files          | `context/` directory                 | Referenced in CLAUDE.md, loaded automatically  |
| Conversation Starters    | Example usage in command file        | Optional: include sample input in the .md file |
| GPT Actions (API calls)  | MCP Servers                          | Connect external tools via Model Context Protocol |
| "GPT Builder" UI         | Edit the .md file directly           | Plain text, version-controlled with git        |

---

## Migration Steps

### Step 1: Export Your Custom GPT Instructions

1. Open your Custom GPT in ChatGPT
2. Click "Configure" (or the pencil icon)
3. Copy the full text from the "Instructions" field into a temporary file
4. If you uploaded Knowledge files, download each one and save them locally

There is no automated export. Copy-paste is the only method.


### Step 2: Identify the Core Instruction

Read through your GPT instructions and answer these questions:

- **What does this GPT do?** (one sentence)
- **What input does it expect?** (e.g. "a raw stakeholder request")
- **What output does it produce?** (e.g. "a structured brief with sections")
- **What rules does it follow?** (e.g. "use active voice, no jargon")

Separate the general rules (team standards, tech stack, formatting) from the task-specific instructions. General rules go into CLAUDE.md. Task-specific instructions become the command file.


### Step 3: Convert to a Claude Code Command File

Create a markdown file in `.claude/commands/`. The filename becomes the command name.

**Before (Custom GPT Instructions):**

```
You are a Business Analysis assistant. When given a rough stakeholder request,
you produce a structured brief. Always include: problem statement, business goal,
scope, constraints, assumptions, and open questions. Use active voice. Do not
include technical implementation details. Format output in Markdown with ## headings.
Our tech stack is React, Spring Boot, PostgreSQL. Always reference the project
glossary for approved terminology.
```

**After (`.claude/commands/brief.md`):**

```markdown
# Brief Command

Turn a rough stakeholder request into a structured requirements brief.

## Input
The user will provide a raw stakeholder request, meeting notes, or feature idea.

## Output Structure
Produce a Markdown document with these sections:
- **Problem Statement** — What problem does this solve?
- **Business Goal** — What measurable outcome is expected?
- **Scope** — What is included and explicitly excluded
- **Constraints** — Budget, timeline, regulatory, or technical limits
- **Assumptions** — What are we assuming to be true?
- **Open Questions** — What must be clarified before writing stories?

## Rules
- Use active voice throughout
- Do not include implementation details or code references
- Flag any term not found in context/domain-glossary.md
- Keep the brief to one page (under 500 words)

## Example Input
"The client wants users to be able to export their order history as CSV.
They mentioned it should include the last 12 months. No specific deadline."
```

Notice what changed:
- Tech stack and formatting rules moved to CLAUDE.md (shared across all commands)
- The command file focuses only on the specific task
- Input and output are clearly defined
- An example helps Claude understand the expected quality


### Step 4: Move Knowledge Files to the context/ Directory

If your Custom GPT had uploaded Knowledge files (PDFs, docs, spreadsheets), convert them:

1. Place them in your project's `context/` directory
2. Reference them in CLAUDE.md so they are loaded before every command
3. Prefer plain text or Markdown over PDFs (Claude reads these more reliably)

```
context/
  domain-glossary.md      (was: "Company Glossary.pdf" in GPT Knowledge)
  tech-stack.md           (was: "Tech Standards.docx" in GPT Knowledge)
  team-conventions.md     (was: part of GPT Instructions)
```


### Step 5: Test and Iterate

1. Run the command: type `/brief` followed by a real stakeholder request
2. Compare the output to what your Custom GPT produced
3. Adjust the command file:
   - If output is too long, add a word limit to the Rules section
   - If sections are missing, make them explicit in Output Structure
   - If tone is wrong, add a tone instruction (e.g. "Write for a non-technical audience")
4. Commit and push -- your whole team gets the update instantly

---

## Common Pitfalls

**Putting everything in the command file.** Team-wide rules (tech stack, naming conventions, formatting standards) belong in CLAUDE.md, not in each command. If you duplicate them across commands, they will drift out of sync.

**Forgetting to define the output structure.** Custom GPTs often rely on conversation history to "learn" what you want. Commands run fresh each time. Be explicit about sections, format, and length in every command file.

**Uploading binary files as context.** PDFs and Word documents work, but Markdown files produce more reliable results. Convert your Knowledge files to .md when possible.

**Not testing with real inputs.** A command that works with a toy example may fail with a messy, real-world stakeholder email. Test with the most complex input you have, then simplify the command if needed.

**Skipping the example.** Including one concrete example input in your command file significantly improves output consistency. It takes two minutes and saves repeated corrections.

---

## Quick Reference: File Locations

```
your-project/
  .claude/
    commands/
      brief.md          --> /brief command
      story.md          --> /story command
      review.md         --> /review command
      testplan.md       --> /testplan command
      impact.md         --> /impact command
      handoff.md        --> /handoff command
  context/
    domain-glossary.md  --> shared terminology
    tech-stack.md       --> technology landscape
    team-conventions.md --> team standards
  CLAUDE.md             --> project-level instructions (loaded automatically)
```
