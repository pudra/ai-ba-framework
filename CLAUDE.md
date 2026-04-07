# AI-Assisted Business Analysis Framework

## Purpose
This repository contains shared context, templates, and Claude Code commands that help Business Analysts produce consistent, high-quality requirements documentation. Every team member should use these tools as part of their daily workflow.

## Before Every Command
Claude MUST read the following context files before executing any command:
- `context/domain-glossary.md` — approved terminology and definitions
- `context/tech-stack.md` — current technology landscape
- `context/team-conventions.md` — team standards and processes

If any of these files are missing, warn the user and proceed with available context.

---

## Our Technology Stack

The full stack reference lives in [`context/tech-stack.md`](context/tech-stack.md). That file is the single source of truth — when in doubt, read it directly. The summary below is for quick orientation only:

- **Frontend:** React (primary), TypeScript, Playwright for E2E
- **Backend:** Java Spring Boot (primary), Node.js (secondary), Python for scripting
- **Databases:** PostgreSQL (primary), MySQL (legacy)
- **Infrastructure:** Kubernetes + Terraform on AWS
- **Monitoring:** Datadog, Sentry, PagerDuty

---

## Coding Standards References

### Naming Conventions
- React components: PascalCase (`UserProfileCard.tsx`)
- Java classes: PascalCase (`OrderService.java`)
- Database tables: snake_case (`user_orders`)
- API endpoints: kebab-case (`/api/v1/user-orders`)
- Environment variables: UPPER_SNAKE_CASE (`DATABASE_URL`)

### API Design
- REST endpoints follow `/api/v{version}/{resource}` pattern
- All endpoints return consistent JSON envelope: `{ data, error, meta }`
- Pagination uses `page` and `size` query parameters
- Date/time fields use ISO 8601 format (UTC)

### Database
- Every table has `id`, `created_at`, `updated_at` columns
- Foreign keys use `{referenced_table}_id` naming
- Migrations are versioned and never modified after merge
- Soft deletes use `deleted_at` timestamp where applicable

---

## BA Workflow Conventions

### Story Lifecycle
1. **Brief** — Capture and clarify the stakeholder request (`/brief`)
2. **Story** — Write the user story with acceptance criteria (`/story`)
3. **Review** — Check the story for completeness and gaps (`/review`)
4. **Test Plan** — Generate test scenarios (`/testplan`)
5. **Handoff** — Create the developer implementation brief (`/handoff`)

### Writing Standards
- Use active voice in all documentation
- Define acronyms on first use unless they appear in `context/domain-glossary.md`
- Acceptance criteria must be testable — no subjective language ("fast", "user-friendly", "intuitive")
- Quantify where possible: response times in milliseconds, character limits as numbers, timeouts in seconds
- Every user story references at least one acceptance criterion
- Error messages must specify what went wrong and what the user should do next

### Output Formatting
- Use Markdown for all documents
- Headings use `##` for main sections, `###` for subsections
- Lists use `-` for unordered, `1.` for ordered/sequential items
- Code references use backticks: `UserService`, `POST /api/v1/orders`
- Table format for structured data (test plans, comparisons, mappings)

### What NOT to Do
- Do not include implementation code in BA documents
- Do not reference specific class names unless they already exist in the codebase
- Do not use jargon that is not defined in the domain glossary
- Do not write acceptance criteria that cannot be verified by a tester
- Do not assume technical knowledge from stakeholders in briefs

---

## Available Commands
| Command | Purpose | Input |
|---------|---------|-------|
| `/brief` | Turn rough stakeholder input into a structured brief | Raw request text |
| `/story` | Generate a complete user story with acceptance criteria | Brief or description |
| `/review` | Review a story for completeness and gaps | User story text |
| `/testplan` | Generate test scenarios from a story | User story text |
| `/impact` | Analyze codebase for change impact | Feature description |
| `/handoff` | Create developer implementation brief | Reviewed story |

---

## File Structure

The full structure is documented in [`README.md`](README.md). Single source of truth — do not duplicate here.
