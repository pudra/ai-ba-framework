# Story Review: Add bulk import for vendor invoices via CSV upload

### Completeness Score

**Rating: 8 / 10**

| Category | Score (0-2) | Notes |
|----------|-------------|-------|
| User Story statement | 2 | Role specific (finance team member), goal clear, value stated (reduces data-entry time and errors). Value is qualitative but acceptable for an internal-tool story. |
| Acceptance Criteria | 2 | 8 criteria, all in Given/When/Then, all testable. Good coverage of happy path, validation, duplicates, and downloads. |
| Edge Cases | 2 | 5 well-chosen edge cases (empty file, bad numerics, in-file duplicates, unsupported currency, re-upload). Realistic and concrete. |
| Error Handling | 1 | Strong messages and blocking/non-blocking distinctions, but missing some scenarios (see below). |
| Dependencies | 1 | Listed with status, but several "not started" items combined with the explicit DoR-not-met flag means the story cannot move into a sprint as-is. Honest, but incomplete. |

The story is high quality and well structured. The two-point deduction reflects (a) several DoR-blocking unknowns the author has correctly flagged, and (b) gaps in error coverage and NFRs noted below — not structural defects.

---

### Missing Items

**Missing Error Handling:**
- **Malformed CSV (parser error):** What happens when the file is technically `.csv` but unparseable (unclosed quotes, mixed delimiters, BOM, mismatched column count per row)? No message defined.
- **Encoding mismatch:** Behavior for non-UTF-8 files (e.g., Windows-1252 with special characters in `description` or vendor names).
- **Virus scan failure / positive detection:** Security Considerations require virus scanning, but no user-facing message or AC defines what the user sees when scanning fails or detects a threat.
- **Concurrent submission by the same user:** What if the user clicks "Import" twice rapidly, or starts a second import before the first finishes?
- **AC6 conflates two distinct errors** (wrong file type vs. oversize) into one message. A user uploading a 200 MB CSV will see a misleading "must be a CSV" message. These should be separate.

**Missing Edge Cases:**
- CSV row containing leading/trailing whitespace in identifier fields (`vendor_id`, `invoice_number`) — trim or treat as different value?
- CSV row with `due_date` earlier than `invoice_date` — is that an error, a warning, or accepted?
- Future-dated `invoice_date` (e.g., next fiscal year) — accepted?
- `amount_total` rounding tolerance (e.g., `0.01` floating-point drift between `amount_net + tax_amount` and `amount_total`).
- Very long `description` field — is there a max length, and what happens when exceeded?

**Missing Performance Considerations:**
- No response time target (NFR) for the synchronous import endpoint. For "hundreds of rows," what is the maximum acceptable wait? Recommend a measurable target (e.g., "P95 under 10 seconds for 500 rows").
- No defined threshold at which the UI shows a progress indicator vs. a spinner.
- No SLA on the error report download generation.
- The 2000-row async cutoff is mentioned but not anchored to a measured limit.

**Missing Accessibility Requirements:**
- No keyboard navigation requirement for the file selector, "Import" button, or results table.
- No screen reader announcement defined for the per-row results table (especially the failure status — critical for finance users on assistive tech).
- No focus management defined after import completes (does focus move to the results summary?).
- No requirement for the results table to be navigable by keyboard (especially with hundreds of rows).

**Missing Security Considerations:**
- Security section is strong overall. Minor gaps:
  - No **rate limiting** specified on the bulk import endpoint (a finance role with import access could still be abused via stolen credentials).
  - No mention of **idempotency** at the API level (e.g., idempotency key) — relevant given the explicit "re-upload same file" edge case.
  - The error report download endpoint is referenced but its **authorization model** (how it scopes to the uploader's submission) is described as a requirement but not as an AC — it should be testable.

---

### Questions for the Author

1. **What is the maximum acceptable response time for a synchronous import of N rows?** — Without a quantitative NFR, "synchronous is acceptable" is unverifiable, and the team conventions require measurable targets for NFRs.
2. **How should `amount_total` equality be checked — exact decimal match, or tolerated rounding (e.g., ±0.01)?** — Currency arithmetic across rows will produce floating-point and rounding edge cases that determine real-world reject rates.
3. **AC6 combines two distinct failure modes (wrong file type, oversize). Should they show distinct messages?** — A user uploading a 50 MB CSV deserves a different message than one uploading a `.pdf`.
4. **What is the expected behavior if the virus scan fails or the file is quarantined?** — Security Considerations mandate scanning but no user-facing flow exists.
5. **Is there a maximum length on `description`, and how should overly long values be handled?** — Free-text fields without bounds are a common source of DB errors and CSV-injection vectors.
6. **Should the import endpoint support an idempotency key, given the explicit "re-upload same file" edge case?** — This determines whether duplicate-detection happens at the row level (current AC8) or the request level.
7. **Are there accessibility requirements (WCAG level) for the results table, given finance teams may include assistive-tech users?** — Needed before UX design begins.

---

### Suggested Improvements

- **Current:** AC6 — `File must be a CSV no larger than [MAX_FILE_SIZE_MB] MB` covers both wrong file type and oversize.
  **Suggested:** Split into two ACs with distinct messages: `Only CSV files are accepted. The selected file is a [type].` and `The selected file is [size] MB. Maximum allowed is [MAX_FILE_SIZE_MB] MB.`
  **Reason:** Specific error messages help users self-correct without contacting support, per the CLAUDE.md rule that error messages must specify what went wrong and what to do next.

- **Current:** Notes for Development say "Synchronous processing is acceptable within this bound" with no measurable target.
  **Suggested:** Add an NFR line: `Import endpoint must return a complete result within 10 seconds at P95 for files of 500 rows or fewer. Files exceeding this threshold trigger re-scoping per Open Question 1.`
  **Reason:** Aligns with the team's NFR convention that all non-functional requirements must include measurable targets.

- **Current:** AC4 references reasons including `amount_total does not equal amount_net + tax_amount`.
  **Suggested:** Add explicit tolerance: `amount_total must equal amount_net + tax_amount within ±0.01 in the row's currency`.
  **Reason:** Without a tolerance, CSV exports from accounting systems will fail validation due to legitimate rounding, producing high false-failure rates.

- **Current:** "Audit logging" is in Security Considerations but is not represented as an AC.
  **Suggested:** Add AC9: `Given an import has been attempted (success or failure), When the import completes or aborts, Then an audit record is persisted containing uploader identity, timestamp, file name, total/success/failure counts, and final status.`
  **Reason:** Audit logging is currently untestable by QA because it lives only in narrative form. Promoting it to an AC makes it verifiable.

- **Current:** Edge case "the same user uploads the same file twice in succession" relies on AC8 to catch duplicates.
  **Suggested:** Add a related edge case: `When the same finance user submits a second import while the first is still processing, the second submission is queued or rejected with a clear message — TBD per Open Question.` Add to Open Questions for the PO.
  **Reason:** Current wording assumes serial uploads; the real failure mode (concurrent click or two browser tabs) is unaddressed.

- **Current:** The downloadable error report's authorization scoping is described in Security Considerations only.
  **Suggested:** Strengthen AC5 with: `...and the downloaded file contains only failed rows from the current user's most recent import session.`
  **Reason:** Makes the data-exposure security requirement testable as part of the AC, not buried in narrative.

---

### Terminology Check

- All terminology in the story is consistent. Industry terms used (`vendor invoice`, `invoice number`, `currency code`, `approval workflow`, `audit log`) are not in `context/domain-glossary.md`.
- **Recommendation:** Add `Vendor Invoice`, `Approval Workflow`, and `Bulk Import` to the domain glossary so future stories in this domain reuse the same definitions. None of these are presently defined, but the story does not introduce conflicting synonyms.
- The story uses `finance team member` consistently and does not switch between synonyms (e.g., "accountant", "AP user").

---

### Convention Compliance

- [x] Story format matches team template — all 7 required sections present, plus optional Security section
- [x] Naming conventions followed — title begins with action verb ("Add"), DB columns shown in `snake_case`, API endpoint follows `/api/v{n}/{resource}` pattern, JSON envelope correct
- [x] Sprint-appropriate sizing — 5 points, at the upper boundary; the author has correctly flagged that async processing would push this over the limit and require a split
- [x] All required sections present
- [x] DoR status correctly flagged as not-met by the author

**No convention violations.** The story is well-aligned with team standards. Note for the author: per `team-conventions.md`, a story must be PO-approved and have UX designs attached before sprint planning — both are correctly listed as outstanding in the DoR block.

---

**Overall:** This is a strong, well-structured story. The author has done the hard work of surfacing assumptions, flagging open questions, and being honest about DoR status. The 8/10 reflects gaps that are realistic to close in one refinement pass — primarily a quantified performance NFR, splitting AC6, adding the audit-log AC, and resolving the open questions already flagged. Once Open Questions 1–4 and 6 from the brief are answered and UX is attached, this will be ready for sprint planning.
