# Story: Add bulk import for vendor invoices via CSV upload

### User Story
**As a** finance team member,
**I want to** upload a CSV file containing multiple vendor invoices and have the system create invoice records in a single operation,
**So that** I can process invoice batches without manual one-by-one entry, reducing data-entry time and errors.

### Acceptance Criteria

1. **Given** I am authenticated as a finance team member,
   **When** I navigate to the finance area of the application,
   **Then** I see a "Bulk Import Invoices" entry point that opens an upload screen with a file selector and a "Download CSV template" link.

2. **Given** I am on the bulk import screen,
   **When** I click "Download CSV template",
   **Then** the browser downloads a file named `vendor-invoice-template.csv` containing the header row with all required columns: `vendor_id`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `amount_net`, `tax_amount`, `amount_total`, `description`.

3. **Given** I have selected a CSV file that conforms to the template and contains only valid rows,
   **When** I click "Import",
   **Then** the system creates one vendor invoice record per row, displays a results summary showing the total number of rows processed, the number created successfully, and zero failures, and each created invoice enters the existing approval workflow unchanged.

4. **Given** I upload a CSV file containing a mix of valid and invalid rows,
   **When** the import completes,
   **Then** the system creates invoice records only for valid rows, displays a per-row results table listing every input row with its status (`Success` or `Failed`) and, for failed rows, the row number and a specific failure reason (e.g., `Missing required field: invoice_date`, `Vendor not found: vendor_id=12345`, `amount_total does not equal amount_net + tax_amount`).

5. **Given** the results table contains at least one failed row,
   **When** I click "Download error report",
   **Then** the browser downloads a CSV file containing only the failed rows with an additional `failure_reason` column populated for each row.

6. **Given** I upload a file that is not a CSV (e.g., `.xlsx`, `.pdf`) or exceeds the configured maximum file size,
   **When** I click "Import",
   **Then** the import is blocked before any rows are processed, and the screen displays the message `File must be a CSV no larger than [MAX_FILE_SIZE_MB] MB`.

7. **Given** I upload a CSV file whose header row does not match the expected schema (missing or unknown columns),
   **When** I click "Import",
   **Then** the import is blocked, no invoice records are created, and the screen displays the message `CSV header does not match the expected template. Missing columns: [list]. Unknown columns: [list].`

8. **Given** I upload a CSV containing a row whose `vendor_id` and `invoice_number` combination already exists in the vendor invoice table,
   **When** the import processes that row,
   **Then** the row is reported as failed with the reason `Duplicate invoice: vendor_id=[X], invoice_number=[Y] already exists` and no existing record is modified.

### Edge Cases
- **When the uploaded CSV contains zero data rows (header only)**, the system should block the import and display `The uploaded file contains no invoice rows`.
- **When a CSV row contains an `amount_net`, `tax_amount`, or `amount_total` value that is negative or non-numeric**, the system should mark that row as failed with the reason `Invalid amount: [field]=[value]` and continue processing remaining rows.
- **When two rows within the same uploaded file share the same `vendor_id` + `invoice_number`**, the system should mark the second occurrence as failed with the reason `Duplicate invoice within file at row [N]` and create only the first.
- **When a CSV row references a `currency` code that is not in the system's supported currency list**, the system should mark the row as failed with the reason `Unsupported currency: [code]`.
- **When the same finance user uploads the same file twice in succession**, the second upload should still be accepted, with previously imported invoices being reported as duplicates per AC8 rather than blocking the entire upload.

### Error Handling
- **Invalid file type or oversize file:** Display message `File must be a CSV no larger than [MAX_FILE_SIZE_MB] MB`. Action: block.
- **Header schema mismatch:** Display message `CSV header does not match the expected template. Missing columns: [list]. Unknown columns: [list].` Action: block.
- **Empty file (header only):** Display message `The uploaded file contains no invoice rows`. Action: block.
- **Per-row validation failure:** Display the row number and reason inline in the results table. Action: non-blocking — valid rows are still imported.
- **Permission denied (user lacks finance role):** Display message `You do not have permission to perform bulk invoice imports`. Action: block, return HTTP 403.
- **Backend timeout or unexpected server error during processing:** Display message `Import could not be completed. No invoices were created. Please try again or contact support if the problem persists.` Action: block, roll back any partially created records, return HTTP 5xx, log to Sentry.
- **Network failure during upload:** Display message `Upload failed due to a network error. Please check your connection and try again.` Action: retry available, no records created.

### Dependencies
- **Existing vendor invoice table and write API in the finance backend service** — exists
- **Existing vendor master data (vendors must already exist in the system)** — exists
- **Existing finance role / permission for bulk import access** — unknown (Open Question 6 — confirm with PO/Compliance)
- **PO decision: partial-failure handling rule (Open Question 3)** — not started; this story assumes "import valid rows, report failures" per AC4
- **PO decision: duplicate invoice handling rule (Open Question 4)** — not started; this story assumes "reject duplicates" per AC8
- **PO decision: approval workflow for imported invoices (Open Question 5)** — answered: existing approval workflow applies unchanged per Out of Scope item 3 (no separate review step required)
- **Finance Lead input: maximum file size and row count (Open Question 1)** — not started; required to set `MAX_FILE_SIZE_MB` before development
- **Finance Lead input: full mandatory field list and validation rules (Open Question 2)** — not started; required to finalize schema in AC2
- **UX design for upload screen and results table** — not started

### Out of Scope
- Bulk import of historical invoices predating the current fiscal year
- Automatic vendor creation for unknown vendors referenced in the file
- Changes to the existing approval workflow for imported invoices
- Direct integration with external accounting systems or vendor portals
- Multiple CSV templates or column-mapping configuration
- Asynchronous / background processing of very large files (deferred until file-size assumption is confirmed)

### Notes for Development
- Target file size in this story is hundreds of rows per upload (assumption from brief). Synchronous processing is acceptable within this bound; if Open Question 1 returns a row count above ~2000, this story must be re-scoped for async processing with a job-status endpoint.
- API endpoint should follow the team REST convention `/api/v1/vendor-invoices/bulk-import` and return the consistent JSON envelope `{ data, error, meta }`.
- Persist a record of each import batch (uploader, timestamp, file name, total/success/failure counts) to support audit needs raised in Open Question 6. A new table or columns may be required — to be confirmed during design.
- Uploaded files and downloadable error reports should be stored in AWS S3 per existing finance module conventions; retention period to be confirmed during design.
- Log import attempts, validation failures, and unexpected errors to Datadog and Sentry per the existing finance service logging standard.
- All date fields in the CSV must be parsed as ISO 8601 (UTC); reject other formats per row.
- No feature flag required unless requested by the PO before sprint planning.
- Story sizing: estimated 5 points (multi-layer change: React upload screen, Spring Boot endpoint, validation logic, PostgreSQL writes, S3 storage). If async processing is added after Open Question 1, this exceeds 5 points and must be split.

### Security Considerations
- **Authentication:** The bulk import endpoint and screen must require an authenticated session.
- **Authorization:** Access must be restricted to users in the finance role. Confirm exact role name with Compliance (Open Question 6). Unauthorized access returns HTTP 403.
- **Input validation:** All CSV content must be validated server-side (do not trust client-side validation). Reject files exceeding `MAX_FILE_SIZE_MB`. Sanitize all string fields to prevent CSV injection (formula prefixes such as `=`, `+`, `-`, `@`) before persistence and before generating the downloadable error report.
- **File handling:** Uploaded files must be virus-scanned per existing platform standards before processing. Files stored in S3 must use the finance module's encrypted bucket.
- **Audit logging:** Every import attempt (success or failure) must be logged with uploader identity, timestamp, file name, total row count, success count, and failure count. Logs must be retained per the finance service retention policy.
- **Data exposure:** The downloadable error report must contain only rows from the uploader's own submission and must not include data from other users' uploads.

---

**DoR status:** This story does NOT yet meet Definition of Ready. The following must be resolved before sprint planning:
- Open Questions 1, 2, 3, 4, and 6 from the brief (file size, mandatory fields, partial-failure rule, duplicate rule, permissions/audit). OQ5 is already answered: existing approval workflow applies (see Out of Scope item 3).
- UX design for upload and results screens
- PO approval of the assumptions encoded in AC4 and AC8
