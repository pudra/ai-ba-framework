# Acceptance Criteria: [Story ID] — [Feature Name]

**Story:** [Link or reference to parent user story]
**Author:** [Name]
**Date:** [YYYY-MM-DD]
**Review Status:** Draft / Reviewed / Approved

---

## Criteria

### Happy Path

1. **Given** [precondition or system state],
   **When** [user action or system event],
   **Then** [observable, verifiable outcome].

2. **Given** [precondition],
   **When** [action],
   **Then** [outcome with specific values].

3. **Given** [precondition],
   **When** [action],
   **Then** [outcome].

### Validation and Error Handling

4. **Given** [user provides invalid input — specify what makes it invalid],
   **When** [user submits or triggers action],
   **Then** [specific error message displayed, form state preserved].

5. **Given** [required field is empty],
   **When** [user submits],
   **Then** [specific validation message, field highlighted].

6. **Given** [system or network error occurs],
   **When** [user attempts action],
   **Then** [error message, retry option if applicable].

### Boundary Conditions

7. **Given** [input at maximum allowed value — specify the value],
   **When** [action],
   **Then** [system accepts and processes correctly].

8. **Given** [input exceeds maximum allowed value],
   **When** [action],
   **Then** [system rejects with message specifying the limit].

---

## Checklist Before Approval

- [ ] Every criterion tests exactly one behaviour
- [ ] All criteria use Given/When/Then format
- [ ] Specific values are used (no "appropriate", "reasonable", "quickly")
- [ ] Error messages include exact text
- [ ] Boundary values are numeric, not vague
- [ ] At least one happy path criterion exists
- [ ] At least one error/validation criterion exists
- [ ] A QA engineer can verify each criterion without asking questions
- [ ] Terminology matches `context/domain-glossary.md`

---

## Notes
- [Any context that helps reviewers understand why specific criteria exist]
- [Reference to related stories or dependencies]
