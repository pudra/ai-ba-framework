
# BA Command Cheat Sheet
## Claude Code Commands for Business Analysts

---

### Quick Start: Using a Command in 3 Steps

1. Open your project in Claude Code (the terminal or IDE integration)
2. Type the command name (e.g. `/brief`) and paste your input after it
3. Review the output, refine if needed, then copy into your documentation tool

---

### Commands Reference

#### /brief  --  Turn a rough request into a structured brief
Captures a stakeholder's raw request and produces a clear, organized brief with goals, scope, constraints, and open questions.

**Example usage:**
```
/brief The client wants to add a "save for later" feature to the product listing page.
They mentioned it should sync across devices. No deadline discussed yet.
```

**Output includes:** Problem statement, business goal, scope boundaries, affected systems, assumptions, open questions for stakeholders.

---

#### /story  --  Generate a user story with acceptance criteria
Takes a brief or feature description and produces a properly formatted user story with testable acceptance criteria.

**Example usage:**
```
/story Based on the "save for later" brief, write the user story for authenticated users
saving products from the listing page.
```

**Output includes:** User story (As a / I want / So that), acceptance criteria (Given/When/Then), out of scope items, dependencies.

---

#### /impact  --  Analyze the codebase for change impact
Scans the project files and identifies which components, services, APIs, and database tables a proposed change will affect.

**Example usage:**
```
/impact Adding a "saved items" feature that persists user selections to the database
and displays them on a new page.
```

**Output includes:** Affected frontend components, backend services, API endpoints, database tables, estimated complexity, risk areas.

---

#### /review  --  Check a story for completeness and gaps
Reviews an existing user story and flags missing acceptance criteria, ambiguous language, untestable conditions, and edge cases.

**Example usage:**
```
/review [paste your user story here]
```

**Output includes:** Completeness score, specific gaps found, suggested improvements, edge cases to consider, questions for the product owner.

---

#### /testplan  --  Generate test scenarios from a story
Produces a structured test plan with positive, negative, edge case, and integration test scenarios based on a user story.

**Example usage:**
```
/testplan [paste your reviewed user story here]
```

**Output includes:** Test scenario table (ID, description, steps, expected result, priority), coverage by acceptance criterion, suggested test data.

---

#### /handoff  --  Create a developer implementation brief
Packages a reviewed story into a developer-ready brief with technical context, API contracts, database changes, and implementation notes.

**Example usage:**
```
/handoff [paste your reviewed story here]
```

**Output includes:** Technical summary, API endpoint specifications, database migration notes, frontend component changes, definition of done, open items requiring PO/Tech Lead resolution.

---

### Tips for Better Output

1. **Give context, not just instructions.** Instead of "write a story for login," say "write a story for social login (Google OAuth) for our React frontend that calls the Spring Boot auth service." The more specific your input, the more accurate the output.

2. **Chain commands in order.** The recommended flow is: `/brief` then `/story` then `/review` then `/testplan` then `/handoff`. Each command's output becomes the next command's input. Skipping steps leads to gaps.

3. **Paste real content, not summaries.** When using `/review` or `/testplan`, paste the full user story text rather than describing it. Claude Code works best with the actual document.

4. **Use the project's CLAUDE.md file.** Your shared context (tech stack, naming conventions, glossary) is loaded automatically from CLAUDE.md. Keep it updated so every command reflects your current standards.
