# Implementation Brief: Bulk Import for Vendor Invoices via CSV Upload

> **DoR Warning:** The source story does NOT yet meet Definition of Ready. Open Questions 1, 2, 3, 4, and 6 (file size cap, mandatory field list, partial-failure rule, duplicate rule, role/audit policy) plus UX designs are unresolved. OQ5 (approval workflow) is already answered: existing approval rules apply unchanged (per the story's Out of Scope). This brief is written against the assumptions encoded in the story (AC4: import-valid-rows-and-report; AC8: reject duplicates; synchronous processing for hundreds of rows). Developers should not start coding until items 1–5 in the Open Items section below are answered, and step 9 (frontend build) cannot start until item 6 (UX designs) is delivered. Treat this brief as a planning artifact for refinement, not a sprint-ready ticket.

---

## Feature Overview
Finance team members need to create many vendor invoice records in a single operation by uploading a CSV file, instead of entering invoices one by one. This feature adds a new upload screen in the React frontend, a new bulk-import endpoint in the finance Spring Boot service that validates each row and persists valid invoices to PostgreSQL, and downloadable artifacts (CSV template + per-import error report) stored in the finance module's encrypted S3 bucket. Created invoices flow into the existing approval workflow unchanged.

---

## Technical Approach
- **Stack layers involved:** React/TypeScript frontend (new screen + API client), Java Spring Boot finance service (new controller, service, validators, repository writes), PostgreSQL (new audit table for import batches; reuse of existing `vendor_invoices` table), AWS S3 (file storage for uploaded CSVs and generated error reports).
- **Nature of change:** Extension of an existing module. Reuses the existing `vendor_invoices` write path and approval workflow — do **not** introduce a parallel insert path. The bulk endpoint should call the same domain service that today creates a single invoice, so business rules (e.g., approval routing) remain consistent.
- **Existing patterns to follow:** Standard Spring Boot layering (`controller` → `service` → `repository`) per `context/tech-stack.md`. Standard JSON envelope `{ data, error, meta }`. Flyway for migrations. React `services/` directory for the API client and a new `components/feature/` folder for the upload UI. Tailwind for styling if the surrounding finance module already uses it; otherwise match local convention.
- **Processing model:** Synchronous request/response, bounded by the row-count assumption (~hundreds, hard ceiling ~2000). The request is processed inside a single HTTP call; the response carries the per-row results. If Open Question 1 raises the bound, this story must be re-scoped to async with a job-status endpoint and split (>5 points).
- **Transaction boundary:** Per-row transactions, **not** a single import-wide transaction. Per AC4, valid rows must commit even when other rows fail. The endpoint-wide rollback called out in error handling applies only to unexpected server errors (HTTP 5xx).
- **Server-side authoritative validation:** All schema, type, business-rule, and CSV-injection sanitization must happen on the server. The frontend may pre-check file extension and size for UX but must not be trusted.

---

## Implementation Steps

1. **Add Flyway migration for import batch audit table**
   - What to do: Create a new Flyway migration adding a `vendor_invoice_import_batches` table (see Database Changes).
   - Where: Backend — finance service `src/main/resources/db/migration/`.
   - Depends on: none.

2. **Add CSV parsing + validation utilities (server-side)**
   - What to do: Add a parser that streams the CSV (e.g., Apache Commons CSV or OpenCSV), validates the header row against the expected schema, and produces typed row objects. Add validators for required fields, ISO 8601 dates (UTC), numeric amount checks (non-negative, `amount_total == amount_net + tax_amount`), supported currency lookup, and CSV-injection sanitization (`=`, `+`, `-`, `@` prefixes) for string fields.
   - Where: Backend — finance service `service/` and `util/` packages, plus `exception/` for typed validation errors.
   - Depends on: none.

3. **Add bulk-import service layer**
   - What to do: Implement an `InvoiceBulkImportService` that orchestrates: header validation → row iteration → per-row validation → duplicate detection (in-DB AC8 + within-file edge case) → delegation to the existing single-invoice creation service for valid rows → result aggregation → audit batch persistence. Each row is its own transaction; failures are collected, not thrown.
   - Where: Backend — finance service `service/` package. Reuse existing invoice creation service; do not duplicate write logic.
   - Depends on: 1, 2.

4. **Add bulk-import REST controller and DTOs**
   - What to do: Add `POST /api/v1/vendor-invoices/bulk-import` accepting `multipart/form-data` with the CSV file. Enforce authentication, finance-role authorization (returns 403 on miss), file-type and file-size pre-checks, and the empty-file check. Return the standard `{ data, error, meta }` envelope with the per-row results table in `data`. Add a `GET /api/v1/vendor-invoices/bulk-import/template` endpoint (or static asset) that returns `vendor-invoice-template.csv`. Add a `GET /api/v1/vendor-invoices/bulk-import/{batchId}/error-report` endpoint that returns the failed-rows CSV scoped to the requesting user.
   - Where: Backend — finance service `controller/` and `model/dto/` packages.
   - Depends on: 3.

5. **Wire S3 storage for uploaded files and generated error reports**
   - What to do: Persist the uploaded CSV to the finance module's encrypted S3 bucket on receipt; generate the error-report CSV (with `failure_reason` column) and persist it to the same bucket; store both S3 keys on the import batch row. Trigger the platform virus-scan hook before processing.
   - Where: Backend — finance service S3 client/util layer (follow existing finance module conventions).
   - Depends on: 3, 4.

6. **Add audit logging and observability**
   - What to do: Log every import attempt (success and failure) to Datadog with uploader identity, timestamp, file name, row counts. Send unexpected exceptions to Sentry. Ensure log fields match the finance service logging standard.
   - Where: Backend — finance service controller/service layer.
   - Depends on: 4.

7. **Add backend tests**
   - What to do: Unit tests for the parser, validators, duplicate detector, and CSV-injection sanitizer. Integration tests for the controller covering all ACs and edge cases. See Testing Strategy.
   - Where: Backend — `src/test/java/...`.
   - Depends on: 4, 5.

8. **Add React API client for the new endpoints**
   - What to do: Add typed client functions in `services/` for `bulkImportInvoices(file)`, `downloadInvoiceTemplate()`, and `downloadErrorReport(batchId)`. Define TypeScript types matching the backend DTOs.
   - Where: Frontend — `src/services/` and `src/types/`.
   - Depends on: 4.

9. **Build the bulk import screen UI**
   - What to do: Add the "Bulk Import Invoices" entry point in the finance area, plus the upload screen with file selector, "Download CSV template" link, "Import" button, results summary, per-row results table, and "Download error report" button. Implement client-side display of all error-handling messages from the story (file type/size, header mismatch, empty file, network failure, permission denied). UX must follow the (still pending) design — do not start until designs are attached.
   - Where: Frontend — `src/components/feature/vendorInvoices/BulkImport/` and a new route under the finance area.
   - Depends on: 8, plus pending UX designs.

10. **Add frontend tests**
    - What to do: React Testing Library tests for the upload component (rendering, validation messages, results table). Playwright E2E for the happy path and the mixed-valid/invalid path. See Testing Strategy.
    - Where: Frontend — `__tests__/` and Playwright project.
    - Depends on: 9.

---

## Files to Create or Modify

| Action | Path / Location | Purpose |
|--------|----------------|---------|
| Create | Backend — `src/main/resources/db/migration/V{n}__create_vendor_invoice_import_batches.sql` | Audit table for import batches |
| Create | Backend — `controller/VendorInvoiceBulkImportController.java` | New REST endpoints |
| Create | Backend — `service/InvoiceBulkImportService.java` | Orchestration of parsing, validation, persistence |
| Create | Backend — `service/CsvInvoiceParser.java` (or `util/`) | CSV parsing and header validation |
| Create | Backend — `service/InvoiceRowValidator.java` | Per-row business validation rules |
| Create | Backend — `model/dto/BulkImportRequest.java`, `BulkImportResultDto.java`, `RowResultDto.java` | Request/response DTOs |
| Create | Backend — `model/entity/VendorInvoiceImportBatch.java`, `repository/VendorInvoiceImportBatchRepository.java` | JPA entity + repository for audit table |
| Create | Backend — `exception/CsvValidationException.java` and handler additions | Typed validation errors |
| Create | Backend — `src/main/resources/templates/vendor-invoice-template.csv` (or generated) | Static template asset |
| Modify | Backend — finance service security config | Register finance-role authorization for the new endpoints |
| Modify | Backend — finance service S3 client/util | Add upload + download helpers if not already present |
| Create | Backend — `src/test/java/.../VendorInvoiceBulkImportControllerTest.java` and service/parser unit tests | Backend test coverage |
| Create | Frontend — `src/services/vendorInvoiceBulkImport.ts` | API client |
| Create | Frontend — `src/types/vendorInvoiceBulkImport.ts` | TypeScript types |
| Create | Frontend — `src/components/feature/vendorInvoices/BulkImport/BulkImportPage.tsx` | Upload screen |
| Create | Frontend — `src/components/feature/vendorInvoices/BulkImport/ResultsTable.tsx` | Per-row results table |
| Modify | Frontend — finance area routing/navigation | Add the "Bulk Import Invoices" entry point |
| Create | Frontend — `__tests__/BulkImportPage.test.tsx` | Component tests |
| Create | Frontend — Playwright `vendor-invoice-bulk-import.spec.ts` | E2E test |

---

## Database Changes

**New table: `vendor_invoice_import_batches`**

| Column | Type | Notes |
|--------|------|-------|
| `id` | `BIGSERIAL` (or UUID, match project) | Primary key |
| `uploaded_by_user_id` | `BIGINT` (FK → users) | Uploader identity |
| `original_file_name` | `VARCHAR(255)` | As provided by client |
| `uploaded_file_s3_key` | `VARCHAR(512)` | Pointer to original CSV in S3 |
| `error_report_s3_key` | `VARCHAR(512) NULL` | Pointer to generated error report (null if no failures) |
| `total_row_count` | `INTEGER` | Total data rows processed |
| `success_count` | `INTEGER` | Rows that produced an invoice |
| `failure_count` | `INTEGER` | Rows that failed |
| `created_at` | `TIMESTAMPTZ` | Per team convention |
| `updated_at` | `TIMESTAMPTZ` | Per team convention |

- Index on `uploaded_by_user_id` and `created_at` for audit queries.
- **No changes to `vendor_invoices`** — invoices are inserted via the existing write path.
- **No data migration** required for existing records.
- Confirm with the existing `vendor_invoices` schema whether a unique constraint on `(vendor_id, invoice_number)` already exists; if not, AC8 enforcement should still be done in application code (race-safe via per-row transaction + DB lookup), and a unique index should be considered as a follow-up (out of scope unless trivial).

---

## API Changes

All endpoints require an authenticated session and finance-role authorization (HTTP 403 on miss). All return the standard `{ data, error, meta }` envelope.

**1. `POST /api/v1/vendor-invoices/bulk-import`**
- Request: `multipart/form-data`, field `file` containing the CSV.
- Response 200:
  ```json
  {
    "data": {
      "batchId": 123,
      "summary": { "totalRows": 50, "successCount": 47, "failureCount": 3 },
      "rows": [
        { "rowNumber": 1, "status": "Success", "invoiceId": 9001 },
        { "rowNumber": 2, "status": "Failed", "failureReason": "Vendor not found: vendor_id=12345" }
      ]
    },
    "error": null,
    "meta": { ... }
  }
  ```
- Response 400 (block-level errors — file type/size, header mismatch, empty file): error envelope populated with the exact message strings from the story.
- Response 403 (permission denied), 5xx (unexpected server error — full rollback, Sentry log).

**2. `GET /api/v1/vendor-invoices/bulk-import/template`**
- Response 200: `text/csv`, `Content-Disposition: attachment; filename="vendor-invoice-template.csv"`. Body is the header row only.

**3. `GET /api/v1/vendor-invoices/bulk-import/{batchId}/error-report`**
- Response 200: `text/csv` of failed rows + `failure_reason` column. Server MUST verify the requesting user owns the batch (data-exposure rule).
- Response 403 if the batch belongs to another user; 404 if missing.

No breaking changes to existing APIs.

---

## Acceptance Criteria Reference

Every acceptance criterion from the source story is mapped to implementation steps below. Edge cases are covered in a separate table.

| AC # | Criterion Summary | Implemented In | How to Verify |
|------|------------------|----------------|---------------|
| 1 | Entry point + upload screen with file selector and template link | Steps 9 (UI), nav modification | Navigate to finance area; confirm entry point opens screen |
| 2 | "Download CSV template" returns `vendor-invoice-template.csv` with required headers | Steps 4 (`/template` endpoint), 9 (UI link) | Click link; inspect downloaded file headers |
| 3 | All-valid CSV creates one invoice per row, summary shows zero failures, invoices enter approval workflow | Steps 3, 4, 9 | Integration test with all-valid file; verify DB rows + workflow state + summary |
| 4 | Mixed file: only valid rows created; per-row results table with statuses and reasons | Steps 2, 3, 9 | Integration test with mixed file; assert per-row response and DB state |
| 5 | "Download error report" returns CSV of failed rows with `failure_reason` column | Steps 4 (`/error-report` endpoint), 5 (S3 generation), 9 (UI button) | Trigger import with failures; download report; verify columns and contents |
| 6 | Non-CSV or oversize file blocked with exact message | Steps 4 (controller pre-checks), 9 (UI message) | Integration test uploading `.pdf` and a too-large file |
| 7 | Header mismatch blocks import with missing/unknown columns listed | Steps 2 (header validator), 4 (controller), 9 | Integration test with malformed header |
| 8 | Existing `vendor_id` + `invoice_number` row reported as duplicate, no record modified | Steps 3 (duplicate check), 7 (test) | Integration test seeded with an existing invoice |

### Edge Case Reference

| Edge Case | Expected Behavior | Implemented In | How to Verify |
|-----------|------------------|----------------|---------------|
| Empty file (header only) | Block with `The uploaded file contains no invoice rows` | Steps 2, 4 | Test with header-only CSV |
| Invalid amounts (negative or non-numeric) | Row failed with `Invalid amount: [field]=[value]`, others continue | Steps 2, 3 | Test with negative/non-numeric amounts |
| Duplicate `vendor_id`+`invoice_number` within file | Second occurrence failed with `Duplicate invoice within file at row [N]` | Step 3 | Test with two identical rows |
| Unsupported currency | Row failed with `Unsupported currency: [code]` | Step 2 | Test with bad currency code |
| Same file uploaded twice | Second upload accepted; previously imported rows reported per AC8 | Step 3 | Re-upload test |

---

## Testing Strategy

**Unit Tests (JUnit / RTL):**
- CSV parser: header validation (match, missing columns, unknown columns, empty file).
- Row validator: required fields, ISO 8601 date parsing (accept/reject), amount sign + numeric checks, `amount_total == amount_net + tax_amount`, currency lookup, CSV-injection sanitization for each leading character.
- Duplicate detector: in-DB hit, within-file hit (second occurrence wins as failure).
- React: `BulkImportPage` renders entry states, displays each error-handling message, shows results table from a mocked response.

**Integration Tests (Spring Boot):**
- `POST /bulk-import` happy path: all-valid file → 200, all rows in DB, summary correct.
- `POST /bulk-import` mixed file → 200, only valid rows persisted, per-row results match expected reasons.
- `POST /bulk-import` block-level errors: oversize, wrong type, empty file, header mismatch → 400 with exact message.
- `POST /bulk-import` without finance role → 403.
- `GET /bulk-import/{batchId}/error-report` cross-user request → 403.
- Audit batch row written with correct counts and S3 keys.

**E2E Tests (Playwright):**
- Happy path: finance user navigates from finance area → uploads valid CSV → sees success summary → sees created invoices in the existing list.
- Mixed-validity path: upload file with failures → see per-row table → download error report → confirm contents.
- (Optional) Permission denied: non-finance user sees block message.
- Reference: align with any scenarios produced by `/testplan` once available.

**Manual Verification:**
- Visual review of upload screen against UX designs (once attached).
- S3 bucket: confirm encrypted storage of uploaded file and error report in the finance bucket.
- Datadog/Sentry: confirm log entries appear with expected fields after a test import.
- Virus-scan hook: confirm a flagged file is rejected per platform standard.

---

## Rollout Considerations
- **Feature flag:** Not required by the story, and the story explicitly says "no feature flag required unless requested by PO". Recommendation: still gate behind a simple role-based menu visibility — the finance role check already provides a natural gate. If the PO wants a phased rollout to a subset of finance users, request a feature flag at sprint planning.
- **Data backfill:** None — this is a new feature with a new audit table.
- **Staging deploy first:** Yes. BA + PO should verify on staging against AC1–AC8 and all edge cases before production deploy (per the team PR process). Run with realistic finance test data.
- **Monitoring/alerting:** Add Datadog dashboards/alerts for: bulk-import 5xx rate, p95 endpoint latency (watch for the row-count assumption breaking), and Sentry alerts on `CsvValidationException` spikes (may indicate a template-versioning issue with users).
- **Documentation:** Update OpenAPI/Swagger for the three new endpoints. Add a short Confluence note for the finance team explaining the screen and the template download.

---

## Open Items
The following must be resolved by the PO/Finance Lead **before** development begins. Developers should not start coding until items 1–5 are answered, and step 9 (frontend build) cannot start until item 6 (UX designs) is delivered. Items 7 and 8 are flagged for resolution during design and do not block coding start.

1. **`MAX_FILE_SIZE_MB` and maximum row count** (Open Question 1). If the row ceiling exceeds ~2000, this story must be re-scoped to async processing with a job-status endpoint and split (>5 points).
2. **Full mandatory field list and per-field validation rules** (Open Question 2). The story lists nine columns; confirm whether any are optional and the precise validation rule for each (e.g., `description` length cap, `invoice_number` format).
3. **Partial-failure rule** (Open Question 3). This brief assumes "import valid rows, report failures" per AC4. If the PO instead requires all-or-nothing, the transaction model in step 3 changes from per-row to a single import-wide transaction.
4. **Duplicate handling rule** (Open Question 4). This brief assumes "reject duplicates" per AC8. If the PO chooses "update existing", the service layer must call an update path instead of failing.
5. **Exact finance role name and audit-log retention policy** (Open Question 6). Required to wire authorization in step 4 and to size log retention in step 6.
6. **UX designs** for the upload screen and results table — required before step 9 (frontend build).
7. **Unique constraint on `(vendor_id, invoice_number)`** in the existing `vendor_invoices` table — confirm whether one already exists. Application-level duplicate detection is mandatory either way for the friendly error message, but the absence of a DB constraint creates a small race window under concurrent uploads. Flag during design.
8. **S3 retention period** for uploaded files and generated error reports — confirm against the finance module's existing convention.

> **Note on Open Question 5** (approval workflow for imported invoices): already answered in the source story — the existing approval workflow applies unchanged (per the story's Out of Scope section). No action required.
