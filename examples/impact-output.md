> **Note:** This repository is the BA framework itself — it contains templates, context files, and Claude Code commands, not the application source code for the vendor invoice system. The analysis below is therefore based on the feature description and the documented tech stack in `context/tech-stack.md`, **not** on direct code inspection. Modules, file paths, and table names are inferred conventions and should be confirmed against the real codebase before commitment.

### Change Summary
Add an automated email notification capability to the bulk vendor invoice import workflow so that finance leads are alerted whenever an import batch fails outright or completes with one or more rejected rows. The notification supports the finance operations capability by surfacing import quality issues immediately, reducing the time between failure and remediation, and ensuring rejected invoices are not silently dropped.

### Affected Modules

| Module | File(s) | Type of Change | Confidence |
|--------|---------|---------------|------------|
| Vendor invoice import service | `service/VendorInvoiceImportService.java` (inferred) | Modified — emit completion event with success/failure counts | High |
| Import batch model | `model/entity/ImportBatch.java` (inferred) | Modified — ensure batch metadata (uploader, file name, counts) is persisted | High |
| Notification service (new or existing) | `service/NotificationService.java` / new `InvoiceImportNotifier.java` | New / Modified — formats and dispatches email | High |
| Email template store | `resources/templates/email/invoice-import-failure.html` | New — HTML/text template for the alert | High |
| Finance lead recipient configuration | `config/NotificationRecipientsConfig.java` or DB-backed table | New / Modified — source of truth for who receives alerts | High |
| Failure report download endpoint | `controller/ImportBatchController.java` | New / Modified — secure, tokenized download of failure report | High |
| Failure report generator | `service/ImportFailureReportService.java` (inferred) | New / Modified — produces CSV of rejected rows | Medium |
| Object storage integration (S3) | `util/S3StorageClient.java` | Modified — persist failure report artifact for download link | Medium |
| Email transport (SES / SMTP) | `config/MailConfig.java` | Modified — confirm sender identity and rate limits | Medium |
| Async messaging (SQS) | `messaging/ImportEventsConsumer.java` | New / Modified — decouple notification from import transaction | Medium |
| Audit logging | `service/AuditService.java` | Modified — log notification dispatch and recipients | Medium |
| Frontend import status page | `components/feature/InvoiceImport/ImportBatchDetail.tsx` | Modified — surface notification-sent indicator (optional) | Low |
| Admin recipients management UI | `pages/admin/NotificationRecipients.tsx` | New — manage finance lead distribution list (if not config-driven) | Low |

### Database Impact

| Table | Change Type | Details |
|-------|------------|---------|
| `import_batches` | Modified Column(s) | Confirm columns exist: `uploader_user_id`, `original_file_name`, `success_count`, `failure_count`, `status`. Add if missing. |
| `import_batches` | New Column | `notification_sent_at TIMESTAMP NULL` to prevent duplicate sends and support audit |
| `import_batch_failures` | New Table (if missing) | Stores rejected rows with `import_batch_id`, `row_number`, `error_code`, `error_message` for failure report generation |
| `notification_recipients` | New Table | `id`, `notification_type`, `email`, `active`, `created_at`, `updated_at` — source of truth for finance lead distribution list |
| `notification_log` | New Table | `id`, `notification_type`, `reference_id` (= `import_batch_id`), `recipients`, `sent_at`, `status`, `error_message` for delivery audit |
| `import_batches` | New Index | Index on `(status, notification_sent_at)` to support a retry/sweeper job |

All changes are additive and should be deliverable as Flyway migrations. No data backfill is required for existing rows beyond defaulting `notification_sent_at` to `NULL`.

### API Impact

| Endpoint | Method | Change Type | Breaking Change? |
|----------|--------|------------|-----------------|
| `/api/v1/vendor-invoices/import` | POST | Unchanged (existing upload endpoint) | No |
| `/api/v1/vendor-invoices/import-batches/{id}` | GET | Modified — include `notificationSentAt`, `successCount`, `failureCount` in response envelope | No |
| `/api/v1/vendor-invoices/import-batches/{id}/failure-report` | GET | New — returns CSV stream or signed download URL | No |
| `/api/v1/vendor-invoices/import-batches/{id}/notify` | POST | New (optional) — manual re-trigger of notification for ops use | No |
| `/api/v1/admin/notification-recipients` | GET / POST / PUT / DELETE | New — CRUD for finance lead distribution list (admin only) | No |

No API versioning is required — all changes are additive.

### Frontend Impact
- **Components to add/modify:**
  - `ImportBatchDetail.tsx` — display success/failure counts, notification-sent status, and a "Download failure report" button
  - `ImportBatchList.tsx` — add a visual indicator (badge or icon) for batches that failed or had rejections
  - `NotificationRecipients.tsx` (new admin page) — manage the finance lead distribution list, if not handled via config
- **Routes/pages affected:**
  - `/vendor-invoices/import-batches/:id` — batch detail
  - `/admin/notifications/recipients` — new admin route
- **New UI states:**
  - Loading state while failure report is being generated/downloaded
  - Error state if download link has expired or report is unavailable
  - Empty state when no failures exist (hide download button)
- **Shared components:**
  - Likely uses `Button`, `Badge`, `DownloadLink`, and toast/notification components from `components/common/` — confirm before modifying

### Estimated Complexity

| Aspect | Estimate | Rationale |
|--------|----------|-----------|
| Backend effort | Medium | New event emission, notification service wiring, failure report generator, recipients CRUD |
| Frontend effort | Small | Minor additions to existing batch detail page; admin recipients UI is optional |
| Database migration | Simple | Additive Flyway migrations — new tables and nullable columns, no backfill |
| Testing effort | Medium | Unit tests for notification logic, integration tests with mocked SES/SMTP, E2E for download flow, edge cases for partial failures |
| **Overall** | **Medium** | **3-5 days, 2-4 modules touched, additive schema changes, no breaking API changes** |

### Risk Areas

1. **Notification floods on large failed imports** — A single batch with thousands of rejected rows could lead to multiple notification triggers if retries occur. Mitigation: use `notification_sent_at` as an idempotency guard and dispatch via SQS with a deduplication key.
2. **Failure report download link security** — The link must not expose other batches' data, even to authenticated finance users. Mitigation: enforce row-level authorization on `import_batch_id` and use short-lived signed URLs (S3 presigned, ≤ 24 hours) rather than permanent endpoints.
3. **Email delivery failure is silent** — If SES/SMTP rejects or bounces, the import still appears "notified". Mitigation: persist delivery status in `notification_log`, integrate Sentry alerting on dispatch failures, and add a Datadog monitor for bounce rate.
4. **Recipient list drift** — Hard-coded or stale finance lead emails risk notifications going to ex-employees. Mitigation: store recipients in DB with an admin UI or sync from an authoritative source (HRIS/AD group); require quarterly review.
5. **Transactional coupling** — If notification is sent inside the import transaction, an email failure could roll back the import (or vice versa). Mitigation: emit a domain event after the import transaction commits and process it asynchronously via SQS, so notification failures cannot corrupt import state.

### Dependencies and Sequencing
1. **Schema migrations first** — Flyway migrations for `notification_recipients`, `notification_log`, and `import_batches.notification_sent_at` must deploy before service code that references them.
2. **Failure report generator before notification dispatch** — The download link is meaningless without a generated report; build and verify the report endpoint before wiring it into the email body.
3. **Recipients source of truth defined first** — Decide between config-file vs. DB-backed recipients before building the notification service, as it affects the service contract.
4. **Feature flag recommended** — Wrap the notification dispatch in a feature flag (e.g., `vendor-invoice-import-notifications-enabled`) so it can be enabled per environment and rolled back instantly if email volume or content issues arise in production.
5. **Not blocked by other known work**, but **may block** any planned dashboard/reporting work on import batch outcomes — coordinate with the finance ops team if such work is in flight.
6. **Confirm with infra/SRE** that SES sending limits and sender domain reputation can absorb the expected notification volume before go-live.
