# Bulk Import Vendor Invoices via CSV Upload

### User Story
**As a** finance team member,
**I want to** upload a CSV file containing multiple vendor invoices in a single action,
**So that** I can create vendor invoice records in bulk and reduce the manual data-entry time required to clear the daily invoice queue.

### Acceptance Criteria

1. **Given** I am authenticated as a finance team member on the finance area of the application,
   **When** I navigate to the new "Bulk Import Invoices" entry point,
   **Then** the page displays a file selection control, a "Download CSV template" link, and instructions listing the required columns and accepted file format (`.csv`, UTF-8 encoded, max 5 MB, max 1000 rows per upload).

2. **Given** I am on the bulk import page,
   **When** I click "Download CSV template",
   **Then** the browser downloads a file named `vendor-invoice-template.csv` containing a header row with all required columns and one example row.

3. **Given** I have selected a valid CSV file that conforms to the template schema,
   **When** I click "Upload",
   **Then** the system parses the file, creates a vendor invoice record for every valid row, and displays a results view containing the total row count, success count, and failure count within 30 seconds of upload completion.

4. **Given** my uploaded file contains a mix of valid and invalid rows,
   **When** the import completes,
   **Then** the system creates invoice records only for valid rows, leaves invalid rows unprocessed, and displays a per-row results table showing row number, status (`Success` or `Failed`), and a failure reason for each failed row.

5. **Given** the import has completed with one or more failed rows,
   **When** I click "Download error report",
   **Then** the browser downloads a CSV file containing only the failed rows with an additional `error_reason` column populated for each row.

6. **Given** I attempt to upload a file that exceeds 5 MB or contains more than 1000 data rows,
   **When** I click "Upload",
   **Then** the system rejects the file before parsing and displays the message "File exceeds the maximum size of 5 MB or 1000 rows. Please split the file and try again."

7. **Given** I upload a CSV file that is missing one or more required columns,
   **When** the system validates the file header,
   **Then** the system rejects the entire file, creates no invoice records, and displays the message "The file is missing required columns: [list of missing column names]."

8. **Given** a row references a vendor identifier that does not exist in the system,
   **When** the row is validated,
   **Then** the row is marked as `Failed` with the reason "Vendor not found: [vendor identifier]" and no invoice record is created for that row.

### Edge Cases
- **When the uploaded CSV file is empty (header only, zero data rows)**, the system should display the message "The file contains no invoice rows to import" and create no records.
- **When two or more rows in the same file reference the same vendor and invoice number combination**, the system should mark all but the first occurrence as `Failed` with the reason "Duplicate of row [row number] in this file".
- **When a row in the file matches a vendor and invoice number that already exists in the database**, the system should mark the row as `Failed` with the reason "Invoice already exists for vendor [vendor identifier]".
- **When a numeric field (e.g., amount) contains a non-numeric value**, the system should mark the row as `Failed` with the reason "Invalid value in column [column name]: expected a number".
- **When the user navigates away from the page during processing**, the system should continue the import to completion and persist the results so the user can return and view them.

### Error Handling
- **File too large or too many rows:** Display message "File exceeds the maximum size of 5 MB or 1000 rows. Please split the file and try again." Action: block.
- **Unsupported file type:** Display message "Only .csv files are supported. Please upload a CSV file." Action: block.
- **Missing required columns:** Display message "The file is missing required columns: [list]." Action: block.
- **Malformed CSV (unparseable):** Display message "The file could not be parsed. Please verify it is a valid CSV and matches the template." Action: block.
- **Network failure during upload:** Display message "Upload failed due to a connection error. Please try again." Action: retry.
- **Permission denied (non-finance user):** Display message "You do not have permission to perform bulk imports. Contact your finance administrator." Action: block.
- **Server error during processing:** Display message "The import could not be completed due to a server error. The team has been notified. Please try again later." Action: block, log to Sentry.
- **Per-row validation failure:** Non-blocking — the row is reported in the results view with its specific failure reason; valid rows continue to process.

### Dependencies
- **Existing vendor invoice table and create-invoice service** — exists
- **Existing vendor master data (vendor lookup by identifier)** — exists
- **Finance role and permission model** — exists (assumes finance team members already have a distinct role)
- **PO decision on partial-failure handling (Open Question 3)** — resolved as "import valid rows, report failures" for this story; must be confirmed before DoR
- **PO / Finance Lead decision on duplicate handling (Open Question 4)** — resolved as "reject duplicates" for this story; must be confirmed before DoR
- **PO / Compliance decision on audit trail requirements (Open Question 6)** — unknown
- **Finance Lead confirmation of mandatory fields and validation rules per column (Open Question 2)** — unknown
- **UX design for upload page and results view** — not started

### Out of Scope
- Automatic creation of vendor records for unknown vendors referenced in the file.
- Bulk import of historical invoices predating the current fiscal year.
- A separate approval workflow for imported invoices — existing approval rules apply unchanged.
- Direct integration with external accounting systems or vendor portals.
- Asynchronous background processing for files larger than 1000 rows or 5 MB.
- Column-mapping UI for non-standard CSV formats.

### Notes for Development
- **Performance target:** A 1000-row file should be parsed, validated, and persisted within 30 seconds at P95.
- **File storage:** Uploaded files and generated error reports should be stored in AWS S3; retention period to be confirmed with Compliance (default suggestion: 90 days).
- **Logging:** Each import attempt should produce a log entry in Datadog including user identifier, file name, row count, success count, failure count, and total processing time. Per-row failures should not generate Sentry alerts; only system-level errors should.
- **Audit trail:** Pending Open Question 6 — assume an `import_batch` record is created per upload capturing user, timestamp, file reference, and outcome counts.
- **Database:** A new `import_batch` table and an `import_batch_id` foreign key on the vendor invoice table are likely required to link imported invoices back to their batch. Final schema decisions belong to the development team.
- **Validation parity:** Row-level validation rules must match the rules already enforced by the single-invoice entry form to ensure imported invoices are indistinguishable from manually entered ones downstream.
- **Permissions:** Restricted to users with the finance role. Non-finance users should not see the bulk import entry point in navigation.
- **Feature flag:** Release behind a `bulk_invoice_import` feature flag to allow staged rollout to a pilot finance group before general availability.
- **Testing:** Happy-path E2E coverage in Playwright; backend validation rules covered by JUnit tests; frontend results view covered by React Testing Library.
