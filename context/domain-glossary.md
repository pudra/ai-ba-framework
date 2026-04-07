# Domain Glossary

Standard terminology for all BA documents. Use these terms exactly as defined — do not introduce synonyms. If a term is not listed here, define it on first use in the document.

---

| Term | Definition |
|------|-----------|
| **AC** | Acceptance Criteria — the conditions a story must satisfy to be considered complete. Written in Given/When/Then format. |
| **API** | Application Programming Interface — a contract between systems for exchanging data over HTTP. |
| **BA** | Business Analyst — responsible for gathering requirements, writing stories, and bridging stakeholders and development teams. |
| **Backlog** | The prioritized list of user stories and tasks awaiting development. Managed by the Product Owner. |
| **CR** | Change Request — a formal request to modify an approved requirement or delivered feature. Must include justification and impact assessment. |
| **DoD** | Definition of Done — the checklist of conditions that must be met before a story is considered complete (code reviewed, tested, deployed to staging). |
| **DoR** | Definition of Ready — the checklist of conditions a story must meet before it can be pulled into a sprint (AC written, dependencies resolved, design approved). |
| **E2E** | End-to-End — a type of testing that verifies complete user flows from UI through backend to database. Run using Playwright in our stack. |
| **Epic** | A large body of work that can be broken down into multiple user stories. Typically spans 2-4 sprints. |
| **GL Code** | General Ledger Code — the account code used in finance to categorize a transaction (e.g., revenue, expense, asset). Required on every vendor invoice. |
| **Hotfix** | An urgent code change deployed outside the normal sprint cycle to fix a production defect. |
| **MVP** | Minimum Viable Product — the smallest version of a feature that delivers user value and enables learning. |
| **NFR** | Non-Functional Requirement — a requirement that specifies system quality attributes: performance, security, availability, scalability. Must include measurable targets (e.g., "response time under 500ms"). |
| **PO (Product Owner)** | The person responsible for defining and prioritizing the product backlog. The final authority on scope and acceptance. NOTE: do not abbreviate as "PO" in domain contexts where Purchase Order is also discussed — use the full term to avoid collision. |
| **PO Number / Purchase Order** | The reference number identifying a purchase order issued by the buyer to a vendor. In code and data fields use `purchase_order_number` (NOT `po_number`) to avoid collision with Product Owner. |
| **PR** | Pull Request — a request to merge code changes into the main branch. Must be reviewed by at least one team member before merging. |
| **QA** | Quality Assurance — the discipline and team responsible for verifying that delivered work meets acceptance criteria and quality standards. |
| **Regression** | Unintended breakage of existing functionality caused by new changes. Detected through automated regression test suites. |
| **SIT** | System Integration Testing — testing that verifies interactions between integrated system components. Runs after unit tests, before UAT. |
| **SLA** | Service Level Agreement — a measurable commitment for system performance or availability (e.g., "99.9% uptime", "API response under 200ms at P95"). |
| **Sprint** | A fixed time period (2 weeks in our team) during which a set of stories is developed, tested, and delivered. |
| **UAT** | User Acceptance Testing — testing performed by stakeholders or end users to verify the system meets business requirements. Happens after SIT, before production release. |
| **UI/UX** | User Interface / User Experience — the visual design and interaction patterns of the application. UI refers to the screens; UX refers to the overall user journey. |
