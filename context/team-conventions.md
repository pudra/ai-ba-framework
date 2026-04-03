# Team Conventions

Standards and processes for the BA and development team. All documents and workflows must follow these conventions.

---

## Sprint Structure

| Item | Detail |
|------|--------|
| Sprint length | 2 weeks (Monday to Friday) |
| Sprint planning | Monday morning, Week 1 |
| Daily standup | 9:30 AM daily, 15 minutes max |
| Backlog refinement | Wednesday afternoon, Week 1 |
| Sprint review (demo) | Friday afternoon, Week 2 |
| Retrospective | Friday after sprint review, Week 2 |

### Sprint Capacity
- Each developer commits to 6-8 story points per sprint
- Stories larger than 5 points should be split before sprint planning
- Carry-over stories from the previous sprint are discussed first in planning

---

## Story Format

### Required Sections
Every user story MUST include:
1. **User Story statement** — As a / I want to / So that
2. **Acceptance Criteria** — 5-8 items in Given/When/Then format
3. **Edge Cases** — 3-5 identified scenarios
4. **Error Handling** — specific error messages and behaviours
5. **Dependencies** — with status
6. **Out of Scope** — explicitly excluded items
7. **Notes for Development** — non-functional requirements and constraints

### Story Sizing Guide
| Points | Description | Example |
|--------|------------|---------|
| 1 | Config change, copy update, simple flag toggle | Change button label |
| 2 | Single-layer change with clear scope | Add validation to existing form field |
| 3 | Multi-layer change (frontend + backend) | New filter on existing list page |
| 5 | New feature touching multiple modules | New notification preferences page |
| 8 | Large feature, should consider splitting | New user onboarding flow |
| 13 | Too large for a single sprint — must be split | New reporting module |

---

## Naming Conventions

### Story Titles
- Format: `[Action verb] [feature/object] [context]`
- Examples: "Add email notification for order status changes", "Display payment history on user profile"
- Do NOT start with "As a user..." — that goes in the story body

### Branch Names
- Format: `feature/PROJ-XXX-short-description`
- Examples: `feature/PROJ-123-order-notifications`, `bugfix/PROJ-456-login-timeout`

### PR Titles
- Format: `[PROJ-XXX] Short description of change`
- Example: `[PROJ-123] Add email notification for order status changes`

### Commit Messages
- Format: `PROJ-XXX: Verb + description`
- Example: `PROJ-123: Add order status email template`
- Keep under 72 characters
- Use present tense: "Add", "Fix", "Update", "Remove" — not "Added", "Fixed"

---

## PR Process

1. Developer creates PR with description linking to the story
2. At least 1 code review approval required
3. All CI checks must pass (lint, unit tests, E2E tests)
4. QA reviews on staging before merge to main
5. BA verifies acceptance criteria on staging before production deploy
6. PR author merges after all approvals

### PR Description Template
```
## Story
[Link to story]

## Changes
- [Bullet list of what changed]

## Testing
- [ ] Unit tests added/updated
- [ ] E2E tests added/updated
- [ ] Manually tested on staging

## Screenshots
[If UI changes, include before/after screenshots]
```

---

## Definition of Ready (DoR)

A story is "Ready" for sprint planning when:
- [ ] User story statement is complete (As a / I want / So that)
- [ ] Acceptance criteria written in Given/When/Then format (5-8 items)
- [ ] Edge cases identified (3-5 items)
- [ ] Error handling defined with specific messages
- [ ] Dependencies identified and status known
- [ ] UX/UI designs attached (if applicable)
- [ ] Story sized at 5 points or fewer
- [ ] PO has approved the story scope

---

## Definition of Done (DoD)

A story is "Done" when:
- [ ] All acceptance criteria verified by QA
- [ ] Code reviewed and approved (minimum 1 reviewer)
- [ ] Unit tests written and passing
- [ ] E2E tests written for happy path (Playwright)
- [ ] No critical or high-severity bugs open
- [ ] Deployed to staging and verified
- [ ] API documentation updated (if API changes)
- [ ] PO has accepted the story on staging

---

## Communication Channels

| Channel | Purpose |
|---------|---------|
| Jira | Story tracking, sprint boards, backlog management |
| Confluence | Long-form documentation, architecture decisions, meeting notes |
| Slack `#project-name` | Day-to-day project communication |
| Slack `#ba-team` | BA team discussions, template sharing, peer review |
| GitHub | Code, PRs, code review discussions |

---

## Document Storage

| Document Type | Location |
|--------------|----------|
| User stories | Jira (source of truth) |
| Briefs and research | Confluence, project space |
| Technical decisions (ADRs) | Repository `/docs/adr/` folder |
| Meeting notes | Confluence, tagged with sprint number |
| Templates | This repository `/templates/` folder |

---

## Review Cadence

- Stories reviewed by a peer BA before refinement
- Test plans reviewed by QA lead before sprint starts
- Handoff documents shared with tech lead 1 day before sprint planning
- Retrospective action items tracked in Jira and reviewed next retro
