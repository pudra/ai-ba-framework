# Technology Stack

Current technology landscape for the organization. Reference this when identifying affected systems, estimating complexity, or writing handoff documents.

---

## Frontend

| Technology | Usage | Notes |
|-----------|-------|-------|
| **React** | 90% of projects | Primary frontend framework. TypeScript required for all new projects. |
| **Next.js** | Select projects | Used when SSR or static generation is needed. |
| **React Testing Library** | Unit/component tests | Standard for frontend unit testing. |
| **Playwright** | E2E testing | Standard for all end-to-end and regression tests. |
| **Tailwind CSS** | Styling | Utility-first CSS framework. Used in newer projects. |
| **Storybook** | Component library | Used for shared component documentation and visual testing. |

### Typical Frontend Structure
```
src/
├── components/          # Reusable UI components
│   ├── common/          # Buttons, inputs, modals, layout
│   └── feature/         # Feature-specific components
├── pages/ or routes/    # Page-level components / route definitions
├── hooks/               # Custom React hooks
├── services/            # API client functions
├── store/               # State management (Redux or Zustand)
├── types/               # TypeScript type definitions
├── utils/               # Helper functions
└── __tests__/           # Test files (mirrors src structure)
```

---

## Backend

| Technology | Usage | Notes |
|-----------|-------|-------|
| **Java Spring Boot** | 60% of projects | Primary backend framework. Java 17+. |
| **Node.js** | 40% of projects | Used for lightweight services, BFF (Backend for Frontend), real-time features. |
| **Express.js** | With Node.js | Standard HTTP framework for Node services. |
| **Python** | Scripting, data tasks | Used for automation, data processing, and ML integration. Not for core services. |

### Typical Spring Boot Structure
```
src/main/java/com/company/service/
├── controller/          # REST API controllers
├── service/             # Business logic layer
├── repository/          # Database access (Spring Data JPA)
├── model/               # Entity classes / domain models
│   ├── entity/          # JPA entities (maps to DB tables)
│   └── dto/             # Data Transfer Objects (API request/response)
├── config/              # Spring configuration classes
├── exception/           # Custom exception classes and handlers
└── util/                # Utility classes
```

### Typical Node.js Structure
```
src/
├── routes/              # Express route definitions
├── controllers/         # Request handlers
├── services/            # Business logic
├── models/              # Database models (Sequelize or TypeORM)
├── middleware/           # Auth, logging, error handling
├── utils/               # Helper functions
└── __tests__/           # Test files
```

---

## Database

| Technology | Usage | Notes |
|-----------|-------|-------|
| **PostgreSQL** | Primary database | Used for all new projects. Version 14+. |
| **MySQL** | Legacy systems | Existing projects only. No new MySQL databases. |
| **Redis** | Caching, sessions | Used for session storage, API response caching, rate limiting. |
| **Flyway** | DB migrations (Java) | Version-controlled database migrations for Spring Boot projects. |

### Database Conventions
- Table names: `snake_case`, plural (e.g., `user_orders`)
- Column names: `snake_case` (e.g., `created_at`, `order_status`)
- Primary keys: `id` (auto-increment or UUID depending on project)
- Foreign keys: `{referenced_table_singular}_id` (e.g., `user_id`)
- Timestamps: `created_at`, `updated_at` on every table
- Soft deletes: `deleted_at` column where applicable
- Indexes: on all foreign keys and frequently queried columns

---

## Infrastructure

| Technology | Usage | Notes |
|-----------|-------|-------|
| **Kubernetes (K8s)** | Container orchestration | All services deployed as K8s pods. We run on AWS EKS (managed Kubernetes). |
| **Terraform** | Infrastructure as Code | AWS infrastructure provisioned via Terraform. |
| **AWS** | Cloud provider | Primary services: EKS (managed Kubernetes), RDS, S3, CloudFront, SQS, Lambda. |
| **Docker** | Containerization | All services containerized. Multi-stage builds for production. |
| **GitHub Actions** | CI/CD | Automated build, test, and deployment pipelines. |

### Environments
| Environment | Purpose | URL Pattern |
|------------|---------|-------------|
| Local | Developer machines | `localhost:XXXX` |
| Development | Integration testing | `dev.{service}.internal` |
| Staging | UAT and stakeholder review | `staging.{service}.company.com` |
| Production | Live users | `{service}.company.com` |

---

## Communication and Integration

| Technology | Usage |
|-----------|-------|
| **REST APIs** | Primary service-to-service communication |
| **SQS / Message Queues** | Async event processing, decoupled workflows |
| **WebSocket** | Real-time features (notifications, live updates) |
| **OpenAPI / Swagger** | API documentation standard |

---

## Monitoring

| Technology | Usage |
|-----------|-------|
| **Datadog** | Application performance monitoring, logging, alerting |
| **Sentry** | Error tracking and exception monitoring |
| **PagerDuty** | On-call alerting for production incidents |
