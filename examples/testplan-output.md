### Test Summary
- **Feature:** Bulk import for vendor invoices via CSV upload
- **Total Scenarios:** 28
- **Breakdown:** 4 Happy Path, 5 Edge Cases, 5 Boundary, 7 Error Scenarios, 3 Security, plus duplicate-handling coverage embedded in edge/error groups
- **Suggested Test Type:** Both — E2E (Playwright) for upload/results UI flows; Integration (JUnit) for backend validation, persistence, and security; Jest/RTL for upload screen component logic

> **Note on gaps:** This story does not yet meet DoR. Open Questions 1, 2, 3, 4, 6 are unresolved. Wherever a scenario depends on a value not yet defined (`MAX_FILE_SIZE_MB`, exact mandatory field list, finance role name, max row count), the gap is flagged inline rather than guessed.

---

### Happy Path Scenarios

| # | Scenario | Steps | Expected Result | Priority |
|---|----------|-------|-----------------|----------|
| 1 | Finance user discovers and opens the bulk import screen (AC #1) | 1. Log in as a user with the finance role. 2. Navigate to the finance area. 3. Click the "Bulk Import Invoices" entry point. | Upload screen renders with a file selector and a visible "Download CSV template" link. | P1 |
| 2 | Download the CSV template (AC #2) | 1. From the bulk import screen, click "Download CSV template". | Browser downloads `vendor-invoice-template.csv`; file contains exactly the header row `vendor_id,invoice_number,invoice_date,due_date,currency,amount_net,tax_amount,amount_total,description` and zero data rows. | P1 |
| 3 | Import a fully valid CSV of multiple invoices (AC #3) | 1. Prepare a CSV based on the template with 10 valid rows referencing existing vendors. 2. Select the file. 3. Click "Import". | All 10 vendor invoice records are persisted in PostgreSQL. Results summary shows `Total: 10, Created: 10, Failed: 0`. Each created invoice appears in the existing approval workflow with default status unchanged. API returns HTTP 200 with `{ data, error: null, meta }` envelope. | P1 |
| 4 | Mixed valid/invalid file imports valid rows and reports per-row results (AC #4) | 1. Upload a 5-row CSV: rows 1, 3, 5 valid; row 2 missing `invoice_date`; row 4 references non-existent `vendor_id=99999`. 2. Click "Import". | 3 invoices created (rows 1, 3, 5). Results table lists all 5 rows with status `Success`/`Failed`. Row 2 reason: `Missing required field: invoice_date`. Row 4 reason: `Vendor not found: vendor_id=99999`. Summary shows `Total: 5, Created: 3, Failed: 2`. | P1 |

---

### Edge Case Scenarios

| # | Scenario | Steps | Expected Result | Priority |
|---|----------|-------|-----------------|----------|
| 1 | Header-only CSV (zero data rows) | 1. Upload a CSV containing only the template header row. 2. Click "Import". | Import is blocked. Screen displays exactly `The uploaded file contains no invoice rows`. No records created. No batch row recorded as successful. | P2 |
| 2 | Duplicate `vendor_id`+`invoice_number` within the same uploaded file | 1. Upload a CSV where row 2 and row 5 share the same `vendor_id` and `invoice_number`. 2. Click "Import". | Row 2 is created. Row 5 is reported failed with reason `Duplicate invoice within file at row 5`. Summary shows `Total: N, Created: N-1, Failed: 1`. | P2 |
| 3 | Re-uploading the same file in succession (AC #8 reinforcement) | 1. Upload a 3-row valid CSV; confirm 3 created. 2. Without changing the file, upload it again. | Second upload is accepted. All 3 rows reported failed with reason `Duplicate invoice: vendor_id=[X], invoice_number=[Y] already exists`. No existing records modified. Summary shows `Total: 3, Created: 0, Failed: 3`. | P2 |
| 4 | Unsupported currency code | 1. Upload a CSV with one row whose `currency` is `XYZ`. 2. Click "Import". | That row is failed with reason `Unsupported currency: XYZ`. Other valid rows are imported. | P2 |
| 5 | Unicode and non-ASCII characters in `description` | 1. Upload a CSV with a valid row whose `description` contains emoji and accented characters (e.g., `Café résumé 🧾`). 2. Click "Import". | Row is imported successfully; `description` persists in the database byte-for-byte and renders correctly when the invoice is retrieved. No encoding corruption. | P3 |
| 6 | Date field with non-ISO 8601 format | 1. Upload a CSV with one row where `invoice_date` is `04/07/2026`. 2. Click "Import". | Row is failed with a reason indicating an invalid date format. Other valid rows are imported. **Gap:** exact failure message string not specified in story — confirm with PO. | P2 |

---

### Boundary Condition Scenarios

| # | Scenario | Steps | Expected Result | Priority |
|---|----------|-------|-----------------|----------|
| 1 | File size exactly at `MAX_FILE_SIZE_MB` | 1. Upload a CSV file whose size equals the configured maximum exactly. 2. Click "Import". | File is accepted and processed normally. **Gap:** `MAX_FILE_SIZE_MB` value pending Open Question 1. | P2 |
| 2 | File size one byte above `MAX_FILE_SIZE_MB` | 1. Upload a CSV file 1 byte over the configured maximum. 2. Click "Import". | Import is blocked before any row is read. Message: `File must be a CSV no larger than [MAX_FILE_SIZE_MB] MB`. | P2 |
| 3 | Single-row file (one data row) | 1. Upload a CSV with the header and exactly one valid data row. 2. Click "Import". | One invoice created. Summary shows `Total: 1, Created: 1, Failed: 0`. | P2 |
| 4 | File at synchronous-processing row ceiling (~2000 rows per Notes for Development) | 1. Upload a CSV with 2000 valid rows. 2. Click "Import". | Import completes synchronously without timeout; all 2000 records created; API returns within the finance service's standard timeout. **Gap:** confirm row ceiling with Finance Lead per Open Question 1. | P2 |
| 5 | Numeric amount at zero | 1. Upload a CSV with one row where `amount_net=0`, `tax_amount=0`, `amount_total=0`. 2. Click "Import". | **Gap:** Story does not state whether zero amounts are valid. Confirm with PO/Finance Lead before defining expected outcome. | P3 |
| 6 | `amount_total` not equal to `amount_net + tax_amount` (off-by-cent) | 1. Upload a row with `amount_net=100.00`, `tax_amount=20.00`, `amount_total=120.01`. 2. Click "Import". | Row is failed with reason `amount_total does not equal amount_net + tax_amount`. Other rows imported. | P2 |

---

### Error Scenarios

| # | Scenario | Steps | Expected Result | Priority |
|---|----------|-------|-----------------|----------|
| 1 | Wrong file type (`.xlsx`) (AC #6) | 1. Select an `.xlsx` file. 2. Click "Import". | Import blocked before any processing. Message: `File must be a CSV no larger than [MAX_FILE_SIZE_MB] MB`. No records created. No partial batch logged as successful. | P1 |
| 2 | Header schema mismatch — missing column (AC #7) | 1. Upload a CSV missing the `tax_amount` column. 2. Click "Import". | Import blocked. Message: `CSV header does not match the expected template. Missing columns: [tax_amount]. Unknown columns: [].` Zero records created. | P1 |
| 3 | Header schema mismatch — unknown column (AC #7) | 1. Upload a CSV containing all expected columns plus `extra_column`. 2. Click "Import". | Import blocked. Message: `CSV header does not match the expected template. Missing columns: []. Unknown columns: [extra_column].` Zero records created. | P1 |
| 4 | Negative numeric amount | 1. Upload a CSV with one row where `amount_net=-50.00`. 2. Click "Import". | That row failed with reason `Invalid amount: amount_net=-50.00`. Other rows imported. Summary reflects mixed result. | P1 |
| 5 | Non-numeric amount value | 1. Upload a CSV with one row where `tax_amount=abc`. 2. Click "Import". | Row failed with reason `Invalid amount: tax_amount=abc`. Other rows imported. | P2 |
| 6 | Backend timeout / 5xx during processing | 1. Trigger a server error mid-processing (e.g., DB unreachable). 2. Observe screen and database. | Message: `Import could not be completed. No invoices were created. Please try again or contact support if the problem persists.` All partially created records rolled back (verified via DB row count unchanged). API returns 5xx. Error logged to Sentry with stack trace. | P1 |
| 7 | Network failure during upload | 1. Begin upload. 2. Drop network connection before the request completes. | Message: `Upload failed due to a network error. Please check your connection and try again.` Retry available. No records created. No batch row persisted. | P2 |
| 8 | Download error report contains only failed rows (AC #5) | 1. Run an import producing 2 successes and 3 failures. 2. Click "Download error report". | Browser downloads a CSV containing exactly the 3 failed rows plus the original header columns and an additional `failure_reason` column populated for each row. Successful rows are absent. | P1 |

---

### Security Test Scenarios

| # | Scenario | Steps | Expected Result | Priority |
|---|----------|-------|-----------------|----------|
| 1 | Unauthenticated access to bulk import endpoint | 1. Without an authenticated session, send `POST /api/v1/vendor-invoices/bulk-import` with a valid CSV body. | API returns HTTP 401. No records created. No file persisted to S3. | P1 |
| 2 | Authenticated user lacking the finance role | 1. Log in as a non-finance user. 2. Attempt to navigate to the bulk import screen and call the bulk-import endpoint directly. | UI entry point not visible. Direct API call returns HTTP 403. Message: `You do not have permission to perform bulk invoice imports`. Audit log records the denied attempt. **Gap:** exact role name pending Open Question 6. | P1 |
| 3 | CSV formula injection in string fields | 1. Upload a CSV with a row whose `description` is `=cmd|'/c calc'!A1` and another whose `vendor_id` (or string field) starts with `+`, `-`, or `@`. 2. Click "Import". 3. Trigger a download of the error report (and inspect persisted data). | Stored value is sanitised (formula prefix neutralised, e.g., prefixed with `'`) before persistence and before being written into the downloadable error report. Opening the downloaded report in Excel does not execute a formula. | P1 |
| 4 | Cross-user data exposure via error report | 1. User A uploads a file producing failed rows. 2. User B uploads a different file producing failed rows. 3. User A clicks "Download error report" immediately after User B's upload completes. | User A's downloaded report contains only User A's submission rows. No rows from User B's upload appear. | P1 |
| 5 | Virus-infected file upload | 1. Upload a CSV containing the EICAR test signature. 2. Click "Import". | File is rejected by the virus scanner before any row is processed. No records created. Failure logged. **Gap:** exact user-facing message not specified in story — confirm with platform security standard. | P2 |

---

### Test Data Requirements

- **Users:**
  - 1 user in the finance role (exact role name pending Open Question 6)
  - 1 authenticated user with no finance role
  - 1 unauthenticated session
  - 2 distinct finance users for the cross-user data exposure test
- **Records:**
  - At least 5 existing vendor master records with known `vendor_id`s
  - At least 1 pre-existing vendor invoice (for the AC #8 cross-batch duplicate test)
  - List of supported currency codes seeded in reference data
- **CSV fixtures:**
  - `valid_10_rows.csv` — 10 fully valid rows
  - `mixed_valid_invalid.csv` — covers AC #4 cases
  - `header_only.csv`
  - `missing_column.csv`, `unknown_column.csv`
  - `intra_file_duplicates.csv`
  - `negative_amount.csv`, `non_numeric_amount.csv`, `mismatched_total.csv`
  - `unsupported_currency.csv`
  - `non_iso_date.csv`
  - `unicode_description.csv`
  - `formula_injection.csv`
  - `at_max_size.csv`, `over_max_size.csv` (size pending Open Question 1)
  - `2000_rows.csv` (pending Open Question 1)
  - `eicar_signature.csv`
  - `not_a_csv.xlsx`, `not_a_csv.pdf`
- **Configuration:**
  - `MAX_FILE_SIZE_MB` set to a known test value
  - Encrypted finance S3 bucket configured in the test environment
  - Virus scanner enabled in test environment
  - Datadog and Sentry mocked or routed to a test sink for assertion
  - Existing vendor invoice approval workflow enabled

---

### Automation Notes

**Playwright (E2E) — recommended:**
- Happy Path #1, #2, #3, #4
- Error #1, #2, #3, #8 (download error report)
- Edge #1 (header only), #3 (re-upload duplicates)
- Security #2 (UI access denial)

**JUnit Integration / Spring Boot — recommended:**
- All per-row validation logic: Edge #2, #4, #6; Boundary #5, #6; Error #4, #5
- AC #8 cross-batch duplicate (DB-level uniqueness)
- Error #6 (transaction rollback on 5xx) — must be integration-level to assert no partial writes
- Security #1 (unauthenticated 401), #2 (403), #3 (sanitization), #4 (cross-user isolation)
- Boundary #2, #4 (file size and row ceiling) — integration is faster and more reliable than E2E for size limits

**Jest / React Testing Library — recommended:**
- Upload screen rendering, file selector behavior, results table rendering, conditional "Download error report" button visibility

**Manual / exploratory:**
- Edge #5 (Unicode/emoji rendering across browsers and downloaded report opened in Excel)
- Security #5 (EICAR) — must run in an environment with the real virus scanner enabled; not suitable for CI unit/integration tiers
- Boundary #1 (exact-byte file size) — manual verification once `MAX_FILE_SIZE_MB` is finalised

---

### Coverage Gaps Requiring Resolution Before Test Execution

These gaps come directly from the story's open DoR items and must be closed before this test plan is finalised for sprint:

1. **Open Question 1** — `MAX_FILE_SIZE_MB` and max row count: blocks Boundary #1, #2, #4 and Error #1.
2. **Open Question 2** — full mandatory field list and per-field validation rules: may add scenarios for fields beyond those listed in AC #2.
3. **Open Question 3** — partial-failure rule: AC #4/test #4 assumes "import valid, report failed". If PO changes this, Happy Path #4 and several error tests must be rewritten.
4. **Open Question 4** — duplicate handling rule: AC #8/Edge #3 assume "reject". If PO changes to "update", several scenarios invert.
5. **Open Question 6** — finance role name and audit log fields: blocks Security #2 role assertion and any audit-log assertions.
6. **UX design** — exact button labels, results table layout, and error message placement: E2E selectors cannot be finalised until designs are approved.
