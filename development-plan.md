# Development Plan: Financial Reporting & Consolidation

> Project: 073-financial-reporting-consolidation
> Generated: 2026-05-25
> Status: Comprehensive phased plan — ready for implementation

---

## Technology Decisions

### Database: PostgreSQL 16+ with Hybrid Relational + JSONB (Data Model Suggestion 3)

**Rationale:** After evaluating all four data model suggestions, the Hybrid Relational + JSONB model (Suggestion 3) is selected as the primary architecture, with selective adoption of graph concepts from Suggestion 4 for ownership traversal.

- **Why not pure 3NF (Suggestion 1)?** The 37+ table count and rigid schema make it difficult to iterate during MVP. Multi-GAAP and multi-jurisdiction support requires DDL migrations for every new statutory field, slowing development velocity when standards are still evolving (IFRS 18 effective 2027, ESRS XBRL taxonomy still stabilising).
- **Why not event-sourced CQRS (Suggestion 2)?** While the immutable audit trail is compelling for SOX compliance, the architectural complexity of event replay, projection management, snapshot housekeeping, and eventual consistency is disproportionate for an initial release. The CQRS pattern can be introduced later for specific aggregates (journal entries, close process) where temporal replay is most valuable.
- **Why Hybrid (Suggestion 3)?** At 21 tables, it delivers the same functional scope as the 37-table 3NF model. Core financial fields (amounts, exchange rates, ownership percentages) remain typed and constrained. Variable fields (jurisdiction-specific statutory attributes, ESG data, AI confidence scores, IFRS 18 presentation categories) live in JSONB with GIN indexes. This supports rapid iteration without sacrificing financial data integrity.
- **Graph elements from Suggestion 4:** The ownership chain traversal and first-common-parent IC elimination logic are implemented via PostgreSQL recursive CTEs on the entity_hierarchy and ownership_record tables (as in Suggestion 3), rather than introducing a separate graph layer. If the product scales to groups with 500+ entities, Apache AGE or a dedicated graph database can be introduced as a dedicated query layer.

### Backend: Rust (Axum)

**Rationale:**
- Financial calculations (currency translation, intercompany elimination, NCI allocation) are computationally intensive when run across hundreds of entities and thousands of accounts. Rust's zero-cost abstractions and memory safety provide both performance and correctness guarantees.
- The consolidation engine must process large volumes of trial balance data with exact decimal arithmetic. Rust's `rust_decimal` crate provides arbitrary-precision decimal arithmetic without floating-point errors, critical for financial calculations.
- Axum provides an ergonomic async HTTP framework with tower middleware for authentication, rate limiting, and tracing. The ecosystem includes `sqlx` for compile-time checked SQL queries against PostgreSQL and `serde` for JSON serialization.
- Type system catches entire classes of errors (null references, data races, incorrect enum variants) at compile time, reducing the audit burden for SOX-relevant code paths.

### Frontend: Next.js 15 (App Router) + React 19

**Rationale:**
- Server components reduce client-side bundle for data-heavy financial dashboards (consolidated trial balances, close management task lists, IC match tables).
- React Server Actions provide a clean pattern for form submissions (journal entry posting, close task completion, IC match confirmation) with built-in optimistic updates.
- ShadCN UI components provide an accessible, enterprise-grade component library. AG Grid (or TanStack Table) for high-performance data grids capable of rendering thousands of trial balance rows with sorting, filtering, and column pinning.
- Next.js API routes serve as a BFF (Backend for Frontend) layer, aggregating calls to the Rust backend API and handling session management.

### Authentication: Clerk or Auth.js with OIDC/SAML 2.0

**Rationale:**
- Enterprise buyers require SSO federation with Microsoft Entra ID, Okta, and PingFederate. OIDC and SAML 2.0 support are procurement requirements for SOX-governed applications.
- Clerk provides pre-built organization/tenant management, role-based access, and SSO federation out of the box, eliminating 4-6 weeks of auth infrastructure buildout.
- If self-hosted deployment is prioritised, Auth.js (NextAuth v5) with custom OIDC/SAML providers is the alternative.

### AI/ML: Claude API (Anthropic) + Custom Models

**Rationale:**
- Natural-language commentary generation (MD&A drafting, variance explanations) and multi-GAAP bridge entry proposals require a capable LLM with strong reasoning. Claude's extended thinking mode and large context window handle complex IFRS/GAAP reconciliation logic.
- Intercompany matching and anomaly detection use custom ML models (scikit-learn or XGBoost for tabular data) trained on historical IC transaction pairs and journal posting patterns. These run as sidecar services called by the Rust backend.
- Prompt caching on the Claude API reduces cost for repeated consolidation commentary tasks that share common financial statement context.

### Infrastructure: Docker + Kubernetes (cloud-agnostic)

**Rationale:**
- Open-source positioning requires cloud-agnostic deployment. Docker Compose for local development and small-scale self-hosted deployments; Kubernetes (Helm charts) for production SaaS and large enterprise self-hosted deployments.
- PostgreSQL deployed via managed service (AWS RDS, GCP Cloud SQL, Azure Database for PostgreSQL) for SaaS; self-managed for on-premise.
- Redis for session management, background job queuing, and consolidation run progress tracking.
- MinIO (S3-compatible) for file storage: imported trial balance files, generated reports, XBRL output documents.

### Testing: Comprehensive Multi-Layer Strategy

- **Unit tests:** Rust (`cargo test`) for consolidation engine logic, currency translation, NCI calculations, IC elimination. Jest for React components.
- **Integration tests:** `sqlx` test fixtures with real PostgreSQL (via testcontainers) for data access layer. API integration tests via `reqwest` against a test server.
- **End-to-end tests:** Playwright for critical user workflows (data import -> IC matching -> consolidation run -> report generation).
- **Property-based tests:** `proptest` (Rust) for financial calculations — verify that consolidation of any valid entity hierarchy produces balanced financial statements.
- **Golden file tests:** Expected consolidation output for reference datasets compared byte-for-byte against actual output, catching regressions in financial calculations.

---

## Project Structure

```
financial-reporting-consolidation/
├── backend/                          # Rust backend (Axum)
│   ├── Cargo.toml
│   ├── src/
│   │   ├── main.rs
│   │   ├── lib.rs
│   │   ├── config/                   # Configuration management
│   │   ├── api/                      # HTTP handlers (Axum routes)
│   │   │   ├── mod.rs
│   │   │   ├── entities.rs           # Entity CRUD endpoints
│   │   │   ├── accounts.rs           # Chart of accounts endpoints
│   │   │   ├── trial_balance.rs      # TB import/query endpoints
│   │   │   ├── journals.rs           # Journal entry endpoints
│   │   │   ├── intercompany.rs       # IC transaction/match endpoints
│   │   │   ├── consolidation.rs      # Consolidation run endpoints
│   │   │   ├── close.rs              # Close management endpoints
│   │   │   ├── reports.rs            # Report generation endpoints
│   │   │   └── auth.rs               # Authentication middleware
│   │   ├── domain/                   # Core business logic (pure Rust, no I/O)
│   │   │   ├── mod.rs
│   │   │   ├── entity.rs             # Entity & hierarchy logic
│   │   │   ├── ownership.rs          # Ownership chain & NCI calculations
│   │   │   ├── currency.rs           # Currency translation (IAS 21)
│   │   │   ├── consolidation.rs      # Consolidation engine
│   │   │   ├── elimination.rs        # IC elimination logic
│   │   │   ├── journal.rs            # Journal entry validation
│   │   │   ├── close.rs              # Close workflow state machine
│   │   │   └── gaap_bridge.rs        # Multi-GAAP bridge logic
│   │   ├── db/                       # Database access layer (sqlx)
│   │   │   ├── mod.rs
│   │   │   ├── entities.rs
│   │   │   ├── accounts.rs
│   │   │   ├── trial_balance.rs
│   │   │   ├── journals.rs
│   │   │   ├── intercompany.rs
│   │   │   ├── consolidation.rs
│   │   │   ├── close.rs
│   │   │   └── audit.rs
│   │   ├── services/                 # Application services (orchestration)
│   │   │   ├── mod.rs
│   │   │   ├── import_service.rs     # ERP data import orchestration
│   │   │   ├── consolidation_service.rs  # Consolidation run orchestration
│   │   │   ├── ic_matching_service.rs    # IC matching orchestration
│   │   │   └── report_service.rs     # Report generation orchestration
│   │   ├── ai/                       # AI integration layer
│   │   │   ├── mod.rs
│   │   │   ├── ic_matcher.rs         # AI-powered IC matching
│   │   │   ├── anomaly_detector.rs   # Continuous close anomaly detection
│   │   │   ├── narrative_gen.rs      # MD&A narrative generation
│   │   │   └── gaap_bridge_assist.rs # Multi-GAAP bridge assistant
│   │   └── errors.rs                 # Error types
│   ├── migrations/                   # SQL migrations (sqlx-migrate)
│   └── tests/                        # Integration & property tests
│       ├── consolidation_tests.rs
│       ├── currency_translation_tests.rs
│       ├── ic_elimination_tests.rs
│       ├── nci_tests.rs
│       └── fixtures/                 # Test data (reference datasets)
├── frontend/                         # Next.js 15 frontend
│   ├── package.json
│   ├── next.config.ts
│   ├── src/
│   │   ├── app/                      # App Router pages
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx              # Dashboard
│   │   │   ├── entities/             # Entity management
│   │   │   ├── accounts/             # Chart of accounts
│   │   │   ├── data-import/          # ERP data import
│   │   │   ├── intercompany/         # IC matching & elimination
│   │   │   ├── consolidation/        # Consolidation runs & results
│   │   │   ├── close/                # Close management
│   │   │   ├── reports/              # Report viewer & generation
│   │   │   ├── settings/             # Tenant settings
│   │   │   └── api/                  # API routes (BFF)
│   │   ├── components/               # Shared UI components
│   │   │   ├── ui/                   # ShadCN primitives
│   │   │   ├── data-grid/            # AG Grid wrapper
│   │   │   ├── hierarchy-tree/       # Entity hierarchy tree
│   │   │   ├── financial-table/      # Financial statement table
│   │   │   └── close-dashboard/      # Close status dashboard
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── lib/                      # Utility functions
│   │   └── types/                    # TypeScript type definitions
│   └── tests/                        # Frontend tests
│       ├── components/               # Component tests (Jest)
│       └── e2e/                      # Playwright E2E tests
├── docker/                           # Docker configuration
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── docker-compose.yml
├── k8s/                              # Kubernetes manifests
│   └── helm/
├── docs/                             # Documentation
│   ├── api/                          # OpenAPI spec
│   └── architecture/                 # Architecture decision records
└── scripts/                          # Development & deployment scripts
    ├── seed-demo-data.sql
    └── generate-xbrl-taxonomy.py
```

---

## Phase Dependency Graph

```
Phase 1 ─────────────────────────────────────────────────────────────┐
  Foundation & Core Data Model                                       │
                                                                     │
Phase 2 ─────────────────────────────────────────────────────────────┤
  Entity Management & Hierarchies                                    │
  (depends on: Phase 1)                                              │
                                                                     │
Phase 3 ─────────────────────────────────────────────────────────────┤
  Financial Data: Trial Balances, Journals, Data Import              │
  (depends on: Phase 1, Phase 2)                                     │
                                                                     │
Phase 4A ──────────────────────┐                                     │
  Currency Translation         │                                     │
  (depends on: Phase 3)        │                                     │
                               │                                     │
Phase 4B ──────────────────────┤                                     │
  Intercompany Management      │  ← Phase 4A and 4B are parallel     │
  (depends on: Phase 3)        │                                     │
                               │                                     │
Phase 5 ───────────────────────┘─────────────────────────────────────┤
  Consolidation Engine                                               │
  (depends on: Phase 4A, Phase 4B)                                   │
                                                                     │
Phase 6 ─────────────────────────────────────────────────────────────┤
  Close Management & Audit                                           │
  (depends on: Phase 5)                                              │
                                                                     │
Phase 7 ─────────────────────────────────────────────────────────────┤
  Reporting & Financial Statements                                   │
  (depends on: Phase 5, Phase 6)                                     │
                                                                     │
Phase 8 ─────────────────────────────────────────────────────────────┤
  Multi-GAAP Support (Parallel Ledgers)                              │
  (depends on: Phase 5)                                              │
                                                                     │
Phase 9 ─────────────────────────────────────────────────────────────┤
  AI-Powered Features                                                │
  (depends on: Phase 5, Phase 7)                                     │
                                                                     │
Phase 10 ────────────────────────────────────────────────────────────┤
  XBRL/iXBRL & Regulatory Filing                                    │
  (depends on: Phase 7, Phase 8)                                     │
                                                                     │
Phase 11 ────────────────────────────────────────────────────────────┤
  ESG/CSRD Consolidation                                             │
  (depends on: Phase 5, Phase 7)                                     │
                                                                     │
Phase 12 ────────────────────────────────────────────────────────────┘
  Enterprise Hardening & SaaS Operations
  (depends on: Phases 1-9 complete)
```

---

## Phase 1: Foundation & Core Data Model

**Goal:** Establish the project scaffolding, database schema foundation, authentication, and API skeleton. At phase end, a developer can start the system locally, authenticate, and interact with the tenant/currency/period reference data through the API and a minimal frontend shell.

**Duration:** 4 weeks

### Task 1.1: Project Scaffolding & Toolchain

**What:** Initialise the Rust backend (Cargo workspace), Next.js frontend, Docker Compose development environment, CI pipeline, and linting configuration.

**Design:**
```rust
// backend/Cargo.toml
[workspace]
members = ["backend"]

// backend/src/main.rs
use axum::{Router, routing::get};
use sqlx::postgres::PgPoolOptions;
use tower_http::cors::CorsLayer;
use tower_http::trace::TraceLayer;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    tracing_subscriber::init();

    let db_url = std::env::var("DATABASE_URL")?;
    let pool = PgPoolOptions::new()
        .max_connections(20)
        .connect(&db_url)
        .await?;

    sqlx::migrate!().run(&pool).await?;

    let app = Router::new()
        .route("/health", get(|| async { "ok" }))
        .layer(TraceLayer::new_for_http())
        .layer(CorsLayer::permissive())
        .with_state(pool);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await?;
    axum::serve(listener, app).await?;
    Ok(())
}
```

```yaml
# docker/docker-compose.yml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: frc
      POSTGRES_USER: frc
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  backend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.backend
    environment:
      DATABASE_URL: postgres://frc:dev_password@db:5432/frc
    depends_on:
      - db
      - redis
    ports:
      - "8080:8080"
  frontend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.frontend
    environment:
      BACKEND_URL: http://backend:8080
    ports:
      - "3000:3000"
volumes:
  pgdata:
```

**Testing:**
- `docker compose up` starts all services without errors within 60 seconds
- `curl http://localhost:8080/health` returns 200 with body "ok"
- `http://localhost:3000` renders the Next.js shell page
- CI pipeline (GitHub Actions) runs `cargo check`, `cargo clippy`, `cargo test`, `npm run lint`, `npm run build` and passes on push
- `cargo fmt --check` and `npx prettier --check` pass with zero formatting violations

---

### Task 1.2: Database Schema — Reference Data Tables

**What:** Create SQL migrations for the foundational tables: tenant, currency, exchange_rate, fiscal_period. Seed ISO 4217 currency data and sample exchange rates.

**Design:**
```sql
-- migrations/001_foundation.sql

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE currency (
    code            CHAR(3) PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    decimal_places  SMALLINT NOT NULL DEFAULT 2,
    is_active       BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE exchange_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    from_currency   CHAR(3) NOT NULL REFERENCES currency(code),
    to_currency     CHAR(3) NOT NULL REFERENCES currency(code),
    rate_type       VARCHAR(20) NOT NULL,
    effective_date  DATE NOT NULL,
    rate            NUMERIC(20, 10) NOT NULL,
    source          VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, from_currency, to_currency, rate_type, effective_date)
);
CREATE INDEX idx_exchange_rate_lookup
    ON exchange_rate (tenant_id, from_currency, to_currency, rate_type, effective_date);

CREATE TABLE fiscal_period (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    fiscal_year     SMALLINT NOT NULL,
    period_number   SMALLINT NOT NULL,
    period_type     VARCHAR(20) NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    is_closed       BOOLEAN NOT NULL DEFAULT false,
    closed_at       TIMESTAMPTZ,
    closed_by       UUID,
    close_metadata  JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, fiscal_year, period_number, period_type)
);
CREATE INDEX idx_fiscal_period_lookup
    ON fiscal_period (tenant_id, fiscal_year, is_closed);
```

**Testing:**
- Migration applies cleanly on a fresh database: `sqlx migrate run` exits with code 0
- Migration is idempotent: running twice does not error
- Seed script inserts all 180 ISO 4217 currencies; `SELECT count(*) FROM currency` returns 180
- Exchange rate UNIQUE constraint rejects duplicate (tenant, from, to, type, date) tuples: INSERT returns 23505 unique_violation
- Fiscal period UNIQUE constraint rejects duplicate (tenant, year, number, type) tuples
- `EXPLAIN ANALYZE` on exchange_rate lookup query uses idx_exchange_rate_lookup index (verify via `Index Scan` in plan)

---

### Task 1.3: Authentication & Multi-Tenancy

**What:** Implement JWT-based authentication with OIDC support (Clerk SDK or Auth.js), tenant resolution middleware, and PostgreSQL Row-Level Security policies.

**Design:**
```rust
// backend/src/api/auth.rs
use axum::{extract::State, http::Request, middleware::Next, response::Response};
use sqlx::PgPool;

pub struct AuthContext {
    pub user_id: uuid::Uuid,
    pub tenant_id: uuid::Uuid,
    pub email: String,
    pub roles: Vec<String>,
}

pub async fn auth_middleware(
    State(pool): State<PgPool>,
    mut request: Request<axum::body::Body>,
    next: Next,
) -> Result<Response, AuthError> {
    let token = extract_bearer_token(&request)?;
    let claims = verify_jwt(token).await?;
    let tenant_id = resolve_tenant(&claims, &pool).await?;

    // Set PostgreSQL session variable for RLS
    sqlx::query("SELECT set_config('app.current_tenant_id', $1, true)")
        .bind(tenant_id.to_string())
        .execute(&pool)
        .await?;

    let auth_ctx = AuthContext {
        user_id: claims.sub,
        tenant_id,
        email: claims.email,
        roles: claims.roles,
    };

    request.extensions_mut().insert(auth_ctx);
    Ok(next.run(request).await)
}
```

```sql
-- migrations/002_auth_and_rls.sql

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    user_profile    JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

-- Immutable audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_resource
    ON audit_log (tenant_id, resource_type, resource_id, created_at);
CREATE INDEX idx_audit_log_user
    ON audit_log (tenant_id, user_id, created_at);

-- Row-Level Security
ALTER TABLE app_user ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON app_user
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
CREATE POLICY tenant_isolation ON audit_log
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Prevent UPDATE/DELETE on audit_log
REVOKE UPDATE, DELETE ON audit_log FROM frc_app;
```

**Testing:**
- Request without Authorization header returns 401
- Request with invalid JWT returns 401 with descriptive error
- Request with valid JWT for tenant A cannot read tenant B data (RLS verification): query returns 0 rows
- Audit log INSERT succeeds; UPDATE/DELETE on audit_log returns permission denied
- `/api/me` endpoint returns authenticated user's profile with correct tenant_id
- Load test: 100 concurrent authenticated requests complete without connection pool exhaustion

---

### Task 1.4: Frontend Shell & Navigation

**What:** Create the Next.js application shell with authentication-gated layout, sidebar navigation, and placeholder pages for each major module.

**Design:**
```tsx
// frontend/src/app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          <TenantProvider>
            <div className="flex h-screen">
              <Sidebar />
              <main className="flex-1 overflow-auto p-6">
                {children}
              </main>
            </div>
          </TenantProvider>
        </AuthProvider>
      </body>
    </html>
  );
}

// frontend/src/components/sidebar.tsx
const navItems = [
  { label: 'Dashboard', href: '/', icon: LayoutDashboard },
  { label: 'Entities', href: '/entities', icon: Building2 },
  { label: 'Chart of Accounts', href: '/accounts', icon: FileSpreadsheet },
  { label: 'Data Import', href: '/data-import', icon: Upload },
  { label: 'Intercompany', href: '/intercompany', icon: ArrowLeftRight },
  { label: 'Consolidation', href: '/consolidation', icon: Layers },
  { label: 'Close Management', href: '/close', icon: CheckCircle },
  { label: 'Reports', href: '/reports', icon: BarChart3 },
  { label: 'Settings', href: '/settings', icon: Settings },
];
```

**Testing:**
- Unauthenticated access to any page redirects to the login page
- Successful login renders the dashboard with sidebar navigation
- Each sidebar link navigates to the correct placeholder page
- Sidebar highlights the active page
- Responsive: sidebar collapses on mobile viewport (< 768px)
- Playwright test: login -> navigate to each page -> verify page title renders

---

### Task 1.5: CRUD API for Reference Data

**What:** Implement REST API endpoints for tenant management, currency listing, exchange rate CRUD, and fiscal period CRUD. Include OpenAPI documentation generation.

**Design:**
```rust
// backend/src/api/exchange_rates.rs
use axum::{extract::{Path, Query, State}, Json};
use sqlx::PgPool;

#[derive(Deserialize)]
pub struct ExchangeRateQuery {
    from_currency: String,
    to_currency: String,
    rate_type: Option<String>,
    effective_date: Option<chrono::NaiveDate>,
}

pub async fn get_exchange_rate(
    State(pool): State<PgPool>,
    auth: AuthContext,
    Query(q): Query<ExchangeRateQuery>,
) -> Result<Json<ExchangeRate>, AppError> {
    let rate = sqlx::query_as!(
        ExchangeRate,
        r#"SELECT id, from_currency, to_currency, rate_type, effective_date,
                  rate, source, created_at
           FROM exchange_rate
           WHERE tenant_id = $1
             AND from_currency = $2
             AND to_currency = $3
             AND rate_type = COALESCE($4, rate_type)
             AND effective_date <= COALESCE($5, CURRENT_DATE)
           ORDER BY effective_date DESC
           LIMIT 1"#,
        auth.tenant_id,
        q.from_currency,
        q.to_currency,
        q.rate_type,
        q.effective_date,
    )
    .fetch_one(&pool)
    .await?;

    Ok(Json(rate))
}
```

**Testing:**
- `POST /api/exchange-rates` with valid payload creates a rate and returns 201 with the created resource
- `POST /api/exchange-rates` with duplicate (tenant, from, to, type, date) returns 409 Conflict
- `GET /api/exchange-rates?from_currency=EUR&to_currency=USD` returns the most recent rate
- `GET /api/exchange-rates?from_currency=EUR&to_currency=USD&effective_date=2026-01-15` returns the rate effective on or before that date
- `POST /api/fiscal-periods` creates a period; `GET /api/fiscal-periods?fiscal_year=2026` lists all periods for that year
- Invalid currency code (not in ISO 4217 table) returns 422 with validation error
- OpenAPI spec generated at `/api/docs` and renders in Swagger UI

### Definition of Done — Phase 1

- [ ] All services start via `docker compose up` with zero manual steps
- [ ] Database migrations apply cleanly on fresh database
- [ ] Authentication flow works end-to-end (login -> JWT -> API call -> RLS enforcement)
- [ ] RLS verified: tenant A cannot access tenant B data
- [ ] Audit log captures user creation and exchange rate modifications
- [ ] All reference data CRUD endpoints return correct HTTP status codes
- [ ] Frontend shell renders with sidebar navigation and auth guard
- [ ] CI pipeline passes: cargo check, clippy, test, fmt; npm lint, build, test
- [ ] OpenAPI spec generated and accessible
- [ ] Code coverage > 80% on backend reference data module

---

## Phase 2: Entity Management & Hierarchies

**Goal:** Implement legal entity management, configurable entity hierarchies (statutory, management, regional), and ownership records with effective dating. At phase end, a user can create entities, build hierarchies, record ownership relationships, and view the entity tree.

**Duration:** 3 weeks

### Task 2.1: Legal Entity CRUD

**What:** Database migration for legal_entity table, REST API for entity CRUD, and frontend entity management page with list/detail views.

**Design:**
```sql
-- migrations/003_entities.sql
CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    jurisdiction    CHAR(2) NOT NULL,
    functional_currency CHAR(3) NOT NULL REFERENCES currency(code),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    is_consolidating BOOLEAN NOT NULL DEFAULT false,
    entity_details  JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_entity_tenant ON legal_entity (tenant_id, is_active);
CREATE INDEX idx_entity_jurisdiction ON legal_entity (tenant_id, jurisdiction);
CREATE INDEX idx_entity_details ON legal_entity USING GIN (entity_details);
ALTER TABLE legal_entity ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON legal_entity
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

```rust
// backend/src/domain/entity.rs
pub struct LegalEntity {
    pub id: Uuid,
    pub tenant_id: Uuid,
    pub code: String,
    pub name: String,
    pub entity_type: EntityType,
    pub jurisdiction: String,
    pub functional_currency: String,
    pub is_active: bool,
    pub is_consolidating: bool,
    pub entity_details: serde_json::Value,
}

pub enum EntityType {
    Operating,
    Holding,
    Spv,
    JointVenture,
    Associate,
    Elimination,
}
```

**Testing:**
- `POST /api/entities` creates an entity with all required fields; returns 201
- `POST /api/entities` with duplicate code returns 409
- `POST /api/entities` with invalid jurisdiction code (not ISO 3166-1 alpha-2) returns 422
- `POST /api/entities` with invalid currency code returns 422
- `GET /api/entities` lists all active entities for the tenant; pagination works with `?page=1&per_page=20`
- `GET /api/entities/:id` returns entity detail including entity_details JSONB
- `PATCH /api/entities/:id` updates entity name; old value captured in audit_log
- `DELETE /api/entities/:id` soft-deletes (sets is_active=false); entity no longer appears in default listing
- Frontend: entity list page renders with sortable columns (code, name, jurisdiction, currency)
- Frontend: entity detail page shows all fields including expandable entity_details JSON

---

### Task 2.2: Entity Hierarchy Management

**What:** Database migration for entity_hierarchy table, API endpoints for building and querying hierarchies, recursive CTE for full tree retrieval, and an interactive tree view component.

**Design:**
```sql
-- migrations/004_hierarchy.sql
CREATE TABLE entity_hierarchy (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    hierarchy_type  VARCHAR(50) NOT NULL,
    parent_entity_id UUID REFERENCES legal_entity(id),
    child_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    sort_order      INTEGER NOT NULL DEFAULT 0,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, hierarchy_type, child_entity_id, effective_from)
);
CREATE INDEX idx_hierarchy_parent
    ON entity_hierarchy (tenant_id, hierarchy_type, parent_entity_id)
    WHERE effective_to IS NULL;
ALTER TABLE entity_hierarchy ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON entity_hierarchy
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

```rust
// backend/src/db/entities.rs — recursive hierarchy query
pub async fn get_hierarchy_tree(
    pool: &PgPool,
    tenant_id: Uuid,
    hierarchy_type: &str,
    top_entity_id: Uuid,
) -> Result<Vec<HierarchyNode>, sqlx::Error> {
    sqlx::query_as!(
        HierarchyNode,
        r#"
        WITH RECURSIVE entity_tree AS (
            SELECT
                eh.child_entity_id AS entity_id,
                eh.parent_entity_id,
                le.name, le.code, le.entity_type, le.jurisdiction,
                le.functional_currency,
                1 AS depth,
                ARRAY[le.code] AS path
            FROM entity_hierarchy eh
            JOIN legal_entity le ON le.id = eh.child_entity_id
            WHERE eh.parent_entity_id = $3
              AND eh.hierarchy_type = $2
              AND eh.effective_to IS NULL
              AND eh.tenant_id = $1
            UNION ALL
            SELECT
                eh.child_entity_id,
                eh.parent_entity_id,
                le.name, le.code, le.entity_type, le.jurisdiction,
                le.functional_currency,
                et.depth + 1,
                et.path || le.code
            FROM entity_hierarchy eh
            JOIN legal_entity le ON le.id = eh.child_entity_id
            JOIN entity_tree et ON et.entity_id = eh.parent_entity_id
            WHERE eh.hierarchy_type = $2
              AND eh.effective_to IS NULL
              AND eh.tenant_id = $1
        )
        SELECT * FROM entity_tree ORDER BY path
        "#,
        tenant_id,
        hierarchy_type,
        top_entity_id
    )
    .fetch_all(pool)
    .await
}
```

**Testing:**
- `POST /api/hierarchies` creates a parent-child relationship; returns 201
- Circular hierarchy detection: if A -> B -> C, then POST C -> A returns 422 "Circular hierarchy detected"
- `GET /api/hierarchies/tree?hierarchy_type=statutory&top_entity_id=X` returns full tree with depth and path
- Hierarchy supports multiple types: statutory and management hierarchies are independent
- Effective dating: hierarchy change with effective_from in the future does not affect current tree queries
- Point-in-time query: `GET /api/hierarchies/tree?as_of_date=2025-12-31` returns the hierarchy valid on that date
- Frontend: interactive tree view renders with expand/collapse; drag-and-drop reordering updates sort_order
- Tree with 200 entities renders in under 500ms (performance test)

---

### Task 2.3: Ownership Records

**What:** Database migration for ownership_record table, API for recording ownership with IFRS 10 / ASC 810 details in JSONB, effective ownership calculation via recursive traversal.

**Design:**
```sql
-- migrations/005_ownership.sql
CREATE TABLE ownership_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    child_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    ownership_pct   NUMERIC(7, 4) NOT NULL,
    consolidation_method VARCHAR(30) NOT NULL,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    gaap_details    JSONB NOT NULL DEFAULT '{}',
    acquisition_details JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, parent_entity_id, child_entity_id, effective_from)
);
CREATE INDEX idx_ownership_active
    ON ownership_record (tenant_id, parent_entity_id)
    WHERE effective_to IS NULL;
ALTER TABLE ownership_record ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON ownership_record
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

```rust
// backend/src/domain/ownership.rs
use rust_decimal::Decimal;

pub struct EffectiveOwnership {
    pub entity_id: Uuid,
    pub entity_code: String,
    pub direct_pct: Decimal,
    pub effective_pct: Decimal,
    pub consolidation_method: ConsolidationMethod,
    pub depth: i32,
    pub path: Vec<String>,
}

pub fn compute_effective_ownership(
    ownership_chain: &[OwnershipRecord],
) -> Decimal {
    ownership_chain
        .iter()
        .fold(Decimal::ONE_HUNDRED, |acc, record| {
            acc * record.ownership_pct / Decimal::ONE_HUNDRED
        })
}
```

**Testing:**
- `POST /api/ownership` records ownership with IFRS control basis in gaap_details; returns 201
- Ownership percentage validation: rejects values < 0 or > 100 with 422
- Consolidation method auto-suggestion: >50% ownership suggests "full", 20-50% suggests "equity", <20% suggests "cost"
- Effective ownership calculation: HoldCo -> 80% SubHold -> 60% OpCo = 48% effective. Verify via `GET /api/ownership/effective?top_entity_id=X`
- Step acquisition: adding a second ownership record for the same parent-child pair with a later effective_from date supersedes the previous record
- `GET /api/ownership?as_of_date=2025-06-30` returns the ownership state valid on that date
- IFRS 10 vs. ASC 810: gaap_details JSONB stores both frameworks' assessment data; both retrievable via API
- Audit log captures ownership changes with old_values / new_values

### Definition of Done — Phase 2

- [ ] Legal entities CRUD works end-to-end (API + frontend)
- [ ] Entity hierarchies support multiple types (statutory, management) with effective dating
- [ ] Recursive tree query returns correct depth and path for hierarchies up to 10 levels deep
- [ ] Circular hierarchy detection prevents invalid structures
- [ ] Ownership records support IFRS 10 and ASC 810 details via JSONB
- [ ] Effective ownership calculation correct for multi-level chains (verified with test fixtures)
- [ ] Point-in-time queries return the correct hierarchy and ownership state for any historical date
- [ ] All mutations logged in audit_log
- [ ] Frontend tree view renders interactive hierarchy with expand/collapse
- [ ] Code coverage > 80% on entity, hierarchy, and ownership modules

---

## Phase 3: Financial Data — Trial Balances, Journals & Data Import

**Goal:** Implement the chart of accounts, trial balance storage, journal entry system (with double-entry validation), and ERP data import pipeline. At phase end, users can define accounts, import trial balance data from CSV/ERP, post manual journal entries, and view entity-level financial data.

**Duration:** 4 weeks

### Task 3.1: Chart of Accounts

**What:** Database migration for account and account_mapping tables, API for group chart of accounts management, and entity-level account mapping configuration.

**Design:**
```sql
-- migrations/006_accounts.sql
CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(30) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    parent_account_id UUID REFERENCES account(id),
    account_type    VARCHAR(30) NOT NULL,
    normal_balance  CHAR(1) NOT NULL CHECK (normal_balance IN ('D', 'C')),
    is_intercompany BOOLEAN NOT NULL DEFAULT false,
    translation_method VARCHAR(20) NOT NULL DEFAULT 'current'
        CHECK (translation_method IN ('current', 'historical', 'average', 'none')),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    account_metadata JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE account_mapping (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    source_account_code VARCHAR(50) NOT NULL,
    target_account_id UUID NOT NULL REFERENCES account(id),
    mapping_rule    VARCHAR(50) NOT NULL DEFAULT 'direct',
    mapping_config  JSONB,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, source_account_code, target_account_id, effective_from)
);
```

**Testing:**
- `POST /api/accounts` creates an account; hierarchical (parent_account_id) structure validated
- Account type must be one of: asset, liability, equity, revenue, expense, statistical
- Normal balance must be D or C; validated at DB and API level
- Translation method CHECK constraint enforced
- Account mapping: `POST /api/account-mappings` maps entity source account to group account
- Mapping with rule "split" requires mapping_config JSONB with split percentages summing to 100
- `GET /api/accounts/tree` returns hierarchical account structure
- Duplicate account code within tenant returns 409

---

### Task 3.2: Trial Balance Import & Storage

**What:** Implement trial balance table, CSV/Excel import pipeline with validation, and API for querying trial balance data by entity/period.

**Design:**
```sql
-- migrations/007_trial_balance.sql
CREATE TABLE trial_balance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario        VARCHAR(30) NOT NULL DEFAULT 'actual',
    account_id      UUID NOT NULL REFERENCES account(id),
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    opening_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    debit_activity  NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_activity NUMERIC(20, 4) NOT NULL DEFAULT 0,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    data_source     VARCHAR(50),
    import_batch_id UUID,
    dimensions      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, scenario, account_id, currency_code)
);
```

```rust
// backend/src/services/import_service.rs
pub struct TrialBalanceImportRow {
    pub account_code: String,
    pub opening_balance: Decimal,
    pub debit_activity: Decimal,
    pub credit_activity: Decimal,
    pub closing_balance: Decimal,
}

pub async fn import_trial_balance(
    pool: &PgPool,
    tenant_id: Uuid,
    entity_id: Uuid,
    period_id: Uuid,
    rows: Vec<TrialBalanceImportRow>,
) -> Result<ImportResult, ImportError> {
    // 1. Validate: closing_balance = opening_balance + debit_activity - credit_activity
    // 2. Map source account codes to group accounts via account_mapping
    // 3. Validate total debits = total credits (trial balance must balance)
    // 4. Upsert into trial_balance table
    // 5. Create data_import_batch record
    // 6. Log to audit_log
}
```

**Testing:**
- CSV import with 500 rows completes in under 3 seconds
- Validation: closing_balance != opening + debit - credit returns error with row number
- Validation: total debits != total credits returns error "Trial balance does not balance"
- Unmapped source account codes return error with list of unmapped codes
- Re-import for same entity/period/scenario replaces previous data (upsert)
- `GET /api/trial-balance?entity_id=X&period_id=Y` returns all TB rows for that entity/period
- `GET /api/trial-balance?entity_id=X&period_id=Y&account_type=asset` filters by account type
- Import batch record tracks total_rows, imported_rows, error_rows, and validation_errors
- Audit log records the import event

---

### Task 3.3: Journal Entry System

**What:** Implement journal_entry and journal_line tables, double-entry validation, approval workflow (draft -> submitted -> approved -> posted), and journal reversal.

**Design:**
```rust
// backend/src/domain/journal.rs
pub fn validate_journal_balance(lines: &[JournalLine]) -> Result<(), JournalError> {
    let total_debits: Decimal = lines.iter().map(|l| l.debit_amount).sum();
    let total_credits: Decimal = lines.iter().map(|l| l.credit_amount).sum();

    if total_debits != total_credits {
        return Err(JournalError::Unbalanced {
            debits: total_debits,
            credits: total_credits,
            difference: total_debits - total_credits,
        });
    }

    // Each line must have either debit or credit, not both
    for line in lines {
        if line.debit_amount > Decimal::ZERO && line.credit_amount > Decimal::ZERO {
            return Err(JournalError::LineHasBothDebitAndCredit {
                line_number: line.line_number,
            });
        }
    }

    Ok(())
}
```

**Testing:**
- `POST /api/journals` creates a journal in "draft" status; returns 201
- Unbalanced journal (debits != credits) returns 422 with difference amount
- Line with both debit and credit > 0 returns 422
- Journal with zero lines returns 422
- Status transitions: draft -> submitted (by preparer), submitted -> approved (by reviewer), approved -> posted (by controller)
- Invalid status transition (e.g., draft -> posted) returns 422
- Posted journal updates the trial_balance closing_balance for affected accounts
- Journal reversal: `POST /api/journals/:id/reverse` creates a mirror-image journal and links both via reversed_by_journal_id
- Reversal of a non-posted journal returns 422
- Journal posted to a closed period returns 422 "Period is closed"
- Audit log captures each status transition with user and timestamp

---

### Task 3.4: ERP Connection & Automated Import

**What:** Implement erp_connection and data_import_batch tables, NetSuite connector (OAuth 2.0 + SuiteQL), and CSV file upload fallback.

**Design:**
```sql
-- migrations/008_erp_integration.sql
CREATE TABLE erp_connection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    erp_type        VARCHAR(50) NOT NULL,
    connection_name VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    connection_config JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE data_import_batch (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    connection_id   UUID REFERENCES erp_connection(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    import_type     VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    import_results  JSONB NOT NULL DEFAULT '{}',
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    imported_by     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- `POST /api/erp-connections` creates a connection with erp_type="netsuite" and connection_config JSONB
- Credentials vault reference stored in connection_config, not raw credentials
- CSV upload: `POST /api/imports/csv` accepts multipart file upload, validates, and imports
- CSV with invalid headers returns 422 with expected headers list
- Import batch status transitions: pending -> processing -> completed (or failed)
- Failed import records error details in import_results JSONB
- `GET /api/imports?entity_id=X&period_id=Y` lists all import batches with status
- Re-import for same entity/period overwrites previous trial balance data and creates new batch record

### Definition of Done — Phase 3

- [ ] Chart of accounts supports hierarchical structure with all required fields
- [ ] Account mappings map entity-level source accounts to group chart of accounts
- [ ] Trial balance import works from CSV with full validation (balance check, account mapping)
- [ ] Journal entry system enforces double-entry accounting (debits = credits)
- [ ] Journal approval workflow (draft -> submitted -> approved -> posted) enforced
- [ ] Posted journals update trial balance closing balances
- [ ] Journal reversal creates mirror-image entries
- [ ] ERP connection configuration stored securely; CSV fallback import works
- [ ] Import batch tracking with success/failure statistics
- [ ] All mutations logged in audit_log
- [ ] Code coverage > 80% on financial data modules

---

## Phase 4A: Currency Translation (IAS 21 / ASC 830)

**Goal:** Implement multi-currency translation per IAS 21 and ASC 830, supporting current rate, historical rate, and average rate methods with automated CTA posting. At phase end, entity trial balances in functional currencies can be translated to the group reporting currency.

**Duration:** 3 weeks (runs in parallel with Phase 4B)

### Task 4A.1: Translation Rules Configuration

**What:** API and UI for configuring translation rules: which account types use which exchange rate method (closing, historical, average) per GAAP framework.

**Design:**
```rust
// backend/src/domain/currency.rs
pub struct TranslationRule {
    pub gaap_framework: GaapFramework,
    pub account_type: AccountType,
    pub translation_method: TranslationMethod,
}

/// IAS 21 default rules
pub fn default_ifrs_translation_rules() -> Vec<TranslationRule> {
    vec![
        TranslationRule { gaap_framework: IFRS, account_type: Asset, translation_method: ClosingRate },
        TranslationRule { gaap_framework: IFRS, account_type: Liability, translation_method: ClosingRate },
        TranslationRule { gaap_framework: IFRS, account_type: Equity, translation_method: HistoricalRate },
        TranslationRule { gaap_framework: IFRS, account_type: Revenue, translation_method: AverageRate },
        TranslationRule { gaap_framework: IFRS, account_type: Expense, translation_method: AverageRate },
    ]
}
```

**Testing:**
- Default IAS 21 rules auto-populated on tenant creation
- `GET /api/translation-rules?gaap_framework=IFRS` returns 5 rules (asset, liability, equity, revenue, expense)
- Custom override: equity sub-accounts (e.g., share capital) can be individually set to historical rate
- Validation: each (gaap_framework, account_type) combination has exactly one rule
- US GAAP (ASC 830) rules stored alongside IFRS rules independently

---

### Task 4A.2: Currency Translation Engine

**What:** Build the core translation engine that translates entity trial balances from functional currency to reporting currency, computing CTA automatically.

**Design:**
```rust
// backend/src/domain/currency.rs
pub struct TranslationResult {
    pub entity_id: Uuid,
    pub account_id: Uuid,
    pub source_currency: String,
    pub target_currency: String,
    pub source_amount: Decimal,
    pub exchange_rate_used: Decimal,
    pub translated_amount: Decimal,
    pub cta_amount: Decimal,
    pub translation_method: TranslationMethod,
}

pub fn translate_trial_balance(
    trial_balance: &[TrialBalanceRow],
    rates: &ExchangeRateSet,
    rules: &[TranslationRule],
    prior_period_equity_translated: &HashMap<Uuid, Decimal>,
) -> Result<Vec<TranslationResult>, TranslationError> {
    let mut results = Vec::new();
    let mut total_cta = Decimal::ZERO;

    for tb_row in trial_balance {
        let rule = rules.iter()
            .find(|r| r.account_type == tb_row.account_type)
            .ok_or(TranslationError::MissingRule(tb_row.account_type))?;

        let rate = match rule.translation_method {
            ClosingRate => rates.closing_rate,
            HistoricalRate => rates.historical_rate_for(&tb_row.account_id)?,
            AverageRate => rates.average_rate,
        };

        let translated = tb_row.closing_balance * rate;

        results.push(TranslationResult {
            source_amount: tb_row.closing_balance,
            exchange_rate_used: rate,
            translated_amount: translated,
            cta_amount: Decimal::ZERO, // calculated below
            translation_method: rule.translation_method,
            // ...
        });
    }

    // CTA = Total assets translated - total liabilities translated - total equity translated
    // (the plug that makes the balance sheet balance after translation)
    let cta = compute_cta(&results, prior_period_equity_translated);
    // Post CTA to the designated CTA equity account
    results.push(cta_entry);

    Ok(results)
}
```

**Testing:**
- Simple case: entity with USD functional, EUR reporting. 3 accounts (cash/asset, payables/liability, revenue). Verify each translated at correct rate.
- CTA calculation: balance sheet does not balance after individual translations due to rate differences; CTA amount makes it balance exactly.
- CTA posted to correct equity account (configurable per tenant)
- Historical rate accounts (e.g., share capital) translated at the rate from the original issuance date, not closing rate
- Average rate for income statement accounts uses the period average rate
- Missing exchange rate for a currency pair returns error with the specific missing pair and date
- Re-running translation for same entity/period replaces previous translated balances
- Property-based test: for any valid trial balance and any valid set of rates, the translated balance sheet balances (assets = liabilities + equity + CTA)
- Golden file test: reference dataset "3-entity group with EUR, GBP, JPY functional currencies translated to USD" produces expected output

---

### Task 4A.3: Translation UI & Reporting

**What:** Frontend page showing translated balances per entity, with drill-down to source amounts, rates used, and CTA breakdown.

**Testing:**
- Translation results page shows: entity, account, source amount, rate used, translated amount, CTA
- Drill-down: clicking a translated amount shows the source trial balance row and the specific exchange rate record used
- CTA summary view shows CTA by entity with movement analysis (opening CTA + period movement = closing CTA)
- Currency pair filter: show all translations for a specific currency pair

### Definition of Done — Phase 4A

- [ ] Translation rules configurable per GAAP framework (IFRS default rules auto-populated)
- [ ] Translation engine correctly applies closing, historical, and average rates by account type
- [ ] CTA calculated automatically and posted to designated equity account
- [ ] Translated balance sheet balances (verified by property-based test)
- [ ] Historical rate tracking for equity accounts across periods
- [ ] Golden file test passes for reference multi-currency dataset
- [ ] Frontend shows translated balances with drill-down to source data

---

## Phase 4B: Intercompany Management

**Goal:** Implement intercompany transaction recording, matching (manual and rule-based), dispute resolution workflow, and elimination journal generation. At phase end, entities can report IC transactions, controllers can match and confirm them, and the system generates elimination journal entries.

**Duration:** 3 weeks (runs in parallel with Phase 4A)

### Task 4B.1: IC Transaction Recording

**What:** Database migration for intercompany_transaction table, API for recording IC transactions from both sides (sender and receiver), and IC balance summary.

**Design:**
```sql
-- migrations/009_intercompany.sql
CREATE TABLE intercompany_transaction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    sending_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    receiving_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    transaction_type VARCHAR(50) NOT NULL,
    sending_account_id UUID NOT NULL REFERENCES account(id),
    receiving_account_id UUID NOT NULL REFERENCES account(id),
    sending_amount  NUMERIC(20, 4) NOT NULL,
    sending_currency CHAR(3) NOT NULL REFERENCES currency(code),
    receiving_amount NUMERIC(20, 4) NOT NULL,
    receiving_currency CHAR(3) NOT NULL REFERENCES currency(code),
    reference       VARCHAR(200),
    match_data      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- `POST /api/intercompany` records an IC transaction; returns 201
- Validation: sending_entity_id != receiving_entity_id
- Validation: both entities belong to the same tenant
- IC balance summary: `GET /api/intercompany/summary?period_id=X` shows net IC position by entity pair
- IC transactions filterable by period, entity pair, transaction_type, and match_status

---

### Task 4B.2: IC Matching & Dispute Resolution

**What:** Rule-based matching engine that pairs sender and receiver IC transactions, handles FX differences within tolerance, and provides dispute workflow.

**Design:**
```rust
// backend/src/services/ic_matching_service.rs
pub struct MatchResult {
    pub sending_txn_id: Uuid,
    pub receiving_txn_id: Uuid,
    pub match_status: MatchStatus,
    pub match_method: String,
    pub difference_amount: Decimal,
    pub difference_reason: Option<String>,
}

pub fn auto_match_ic_transactions(
    transactions: &[IntercompanyTransaction],
    tolerance: Decimal,
) -> Vec<MatchResult> {
    // 1. Group by entity pair (sender, receiver) and (receiver, sender)
    // 2. Match by reference number (exact match)
    // 3. Match by amount within FX tolerance (configurable, default 1%)
    // 4. Match by amount + transaction_type combination
    // 5. Remaining transactions are "unmatched"
}
```

**Testing:**
- Exact match: sender amount 100,000 USD, receiver 100,000 USD -> status "matched"
- FX tolerance: sender 100,000 USD, receiver 92,500 EUR (at 1.08 rate) with 1% tolerance -> status "matched" with difference_reason "fx_timing"
- Over tolerance: difference > 1% -> status "unmatched"
- Dispute workflow: `POST /api/intercompany/:id/dispute` changes status to "disputed" with notes
- Dispute resolution: `POST /api/intercompany/:id/resolve` marks as resolved and triggers elimination
- `GET /api/intercompany/unmatched?period_id=X` lists all unmatched IC transactions
- IC match summary dashboard: matched count/amount, unmatched count/amount, disputed count

---

### Task 4B.3: IC Elimination Journal Generation

**What:** Generate elimination journal entries for matched IC transactions at the first common parent entity, following IFRS 10 elimination rules.

**Design:**
```rust
// backend/src/domain/elimination.rs
pub fn generate_ic_elimination_journal(
    match_result: &MatchResult,
    sending_txn: &IntercompanyTransaction,
    receiving_txn: &IntercompanyTransaction,
    common_parent_id: Uuid,
    period_id: Uuid,
) -> JournalEntry {
    // Elimination journal debits the receiving side account
    // and credits the sending side account at the common parent
    JournalEntry {
        journal_type: "elimination",
        entity_id: common_parent_id,
        status: "draft", // requires controller approval before posting
        is_auto_generated: true,
        lines: vec![
            JournalLine {
                account_id: sending_txn.sending_account_id,
                credit_amount: sending_txn.sending_amount,
                partner_entity_id: Some(receiving_txn.receiving_entity_id),
                ..
            },
            JournalLine {
                account_id: receiving_txn.receiving_account_id,
                debit_amount: receiving_txn.receiving_amount,
                partner_entity_id: Some(sending_txn.sending_entity_id),
                ..
            },
        ],
        journal_metadata: json!({
            "auto_gen_source": "ic_elimination",
            "matched_txn_ids": [sending_txn.id, receiving_txn.id],
        }),
    }
}
```

**Testing:**
- Matched IC pair generates a balanced elimination journal at the first common parent
- First common parent determined by traversing entity hierarchy (recursive CTE)
- Elimination journal is created in "draft" status requiring controller approval
- Approval and posting of elimination journal updates match_data on the IC transactions
- FX difference on matched pair: the FX difference is posted to a configurable FX gain/loss account
- Elimination of revenue/expense IC: revenue eliminated against COGS/expense on the counterpart
- Elimination journal cannot be posted if the period is closed
- `GET /api/intercompany/eliminations?period_id=X` lists all elimination journals with their linked IC transactions

### Definition of Done — Phase 4B

- [ ] IC transactions recordable from both sender and receiver perspectives
- [ ] Auto-matching by reference, amount, and FX-adjusted amount within tolerance
- [ ] Dispute workflow (dispute -> resolution) with notes and audit trail
- [ ] Elimination journals generated at first common parent entity
- [ ] FX differences on IC matches posted to gain/loss account
- [ ] IC summary dashboard: matched/unmatched/disputed counts and amounts
- [ ] All IC operations logged in audit_log

---

## Phase 5: Consolidation Engine

**Goal:** Build the core consolidation engine that traverses the entity hierarchy, aggregates translated trial balances, applies IC eliminations, computes NCI allocations, and produces consolidated financial statements. This is the central phase of the project.

**Duration:** 5 weeks

### Task 5.1: Consolidation Run Orchestration

**What:** Implement the consolidation_run and consolidated_balance tables, orchestration service that coordinates the end-to-end consolidation process, and progress tracking.

**Design:**
```rust
// backend/src/services/consolidation_service.rs
pub async fn run_consolidation(
    pool: &PgPool,
    tenant_id: Uuid,
    params: ConsolidationParams,
) -> Result<ConsolidationRun, ConsolidationError> {
    // 1. Create consolidation_run record (status: running)
    // 2. Resolve entity hierarchy (get all entities in scope via recursive CTE)
    // 3. Determine processing order (leaves first, parents last — topological sort)
    // 4. For each entity (bottom-up):
    //    a. Load trial balance (entity input)
    //    b. Translate to reporting currency (store as 'translated' component)
    //    c. Apply proportional share based on ownership percentage
    // 5. At each consolidating parent:
    //    a. Aggregate children's translated balances
    //    b. Apply IC elimination journals
    //    c. Compute NCI allocation
    //    d. Sum to get consolidated balance
    // 6. Store consolidated_balance rows with component breakdown
    // 7. Run validation checks (assets = liabilities + equity)
    // 8. Update consolidation_run status to completed
}

pub struct ConsolidationParams {
    pub period_id: Uuid,
    pub scenario: String,
    pub hierarchy_type: String,
    pub top_entity_id: Uuid,
    pub reporting_currency: String,
    pub gaap_framework: String,
}
```

**Testing:**
- Simple 2-entity consolidation: parent + 100%-owned subsidiary, same currency. Consolidated = sum of both TBs minus IC eliminations.
- Multi-level: HoldCo -> SubHold (80%) -> OpCo (100%). Effective ownership 80%. NCI = 20% of OpCo net income.
- Consolidation run creates consolidated_balance rows with component breakdown (entity_input, translated, elimination, nci, consolidated)
- Balance validation: consolidated assets = consolidated liabilities + consolidated equity. If not, run fails with diagnostic.
- Consolidation run status tracked: running -> completed (or failed with error_message)
- `GET /api/consolidation/runs?period_id=X` lists all runs for a period with status
- Re-running consolidation for same period/scenario supersedes previous run (status: superseded)
- Progress tracking: percentage complete updated as each entity is processed
- Performance: consolidation of 100-entity group with 200 accounts completes in under 30 seconds

---

### Task 5.2: NCI (Non-Controlling Interest) Allocation

**What:** Implement NCI computation per IFRS 10 and ASC 810, allocating the minority share of net income and equity to the NCI line items.

**Design:**
```rust
// backend/src/domain/ownership.rs
pub struct NCIAllocation {
    pub entity_id: Uuid,
    pub nci_percentage: Decimal,
    pub nci_net_income: Decimal,
    pub nci_equity: Decimal,
    pub nci_other_comprehensive_income: Decimal,
}

pub fn compute_nci(
    entity_id: Uuid,
    ownership_pct: Decimal,
    entity_net_income: Decimal,
    entity_equity: Decimal,
    nci_measurement: NCIMeasurement,
) -> NCIAllocation {
    let nci_pct = Decimal::ONE_HUNDRED - ownership_pct;

    NCIAllocation {
        entity_id,
        nci_percentage: nci_pct,
        nci_net_income: entity_net_income * nci_pct / Decimal::ONE_HUNDRED,
        nci_equity: entity_equity * nci_pct / Decimal::ONE_HUNDRED,
        nci_other_comprehensive_income: Decimal::ZERO, // calculated separately
    }
}
```

**Testing:**
- 80% owned subsidiary: NCI = 20% of subsidiary net income, 20% of subsidiary equity
- 100% owned subsidiary: NCI = 0 (no NCI journal entries generated)
- Equity method investee (20-50%): no line-by-line consolidation, just equity method income pickup
- NCI on losses: NCI absorbs its share of losses even if NCI balance goes negative (IFRS 10.B94)
- Multi-level NCI: HoldCo 80% -> SubHold 75% -> OpCo. Effective NCI in OpCo = 1 - (0.80 * 0.75) = 40%
- NCI allocation posted as a separate component in consolidated_balance
- Golden file test: reference dataset with 5 entities at varying ownership levels produces expected NCI amounts

---

### Task 5.3: Consolidation Validation & Diagnostics

**What:** Post-consolidation validation rules that verify the integrity of consolidated results and produce diagnostic reports for controllers.

**Design:**
```rust
// backend/src/domain/consolidation.rs
pub struct ValidationResult {
    pub rule_name: String,
    pub passed: bool,
    pub detail: String,
    pub severity: Severity, // Error, Warning, Info
}

pub fn validate_consolidation(
    consolidated: &[ConsolidatedBalance],
) -> Vec<ValidationResult> {
    let mut results = Vec::new();

    // Rule 1: Balance sheet balances (total assets = total liabilities + total equity)
    let total_assets: Decimal = consolidated.iter()
        .filter(|b| b.account_type == "asset" && b.component == "consolidated")
        .map(|b| b.closing_balance)
        .sum();
    // ... similar for liabilities, equity
    results.push(ValidationResult {
        rule_name: "balance_sheet_balances".into(),
        passed: (total_assets - total_liabilities - total_equity).abs() < Decimal::new(1, 2),
        detail: format!("Assets: {}, L+E: {}", total_assets, total_liabilities + total_equity),
        severity: Severity::Error,
    });

    // Rule 2: IC balances fully eliminated
    // Rule 3: NCI + parent equity = total equity
    // Rule 4: Retained earnings continuity (opening + net income - dividends = closing)
    // Rule 5: Cash flow reconciles to balance sheet cash movement

    results
}
```

**Testing:**
- Validation passes for a correctly consolidated dataset (all rules green)
- Intentionally unbalanced consolidation: validation catches the imbalance with exact amounts
- Incomplete IC elimination: validation warns that IC balances remain
- NCI + parent equity != total equity: validation reports the discrepancy
- Validation results stored on consolidation_run record in run_details JSONB
- `GET /api/consolidation/runs/:id/validation` returns all validation results with severity
- Consolidation run with Error-severity validation failures gets status "completed_with_errors" (not "failed" — the data is preserved for diagnosis)

### Definition of Done — Phase 5

- [ ] Consolidation engine processes entity hierarchies bottom-up (leaves first)
- [ ] Currency translation integrated into consolidation flow
- [ ] IC eliminations applied at the correct consolidating parent
- [ ] NCI allocated correctly for partial ownership at all levels
- [ ] Consolidated balance sheet balances (property-based test)
- [ ] Component breakdown available: entity_input, translated, proportional_share, elimination, nci, consolidated
- [ ] Validation rules catch common errors (imbalance, incomplete eliminations, NCI discrepancy)
- [ ] Golden file tests pass for 3 reference datasets (simple, multi-level, multi-currency)
- [ ] Performance: 100-entity consolidation under 30 seconds
- [ ] Consolidation runs tracked with full status and diagnostics

---

## Phase 6: Close Management & Audit

**Goal:** Implement close process management with task checklists, entity-level status tracking, approval workflows, period close/lock, and comprehensive audit trail. At phase end, controllers can manage the end-to-end close cycle through a unified dashboard.

**Duration:** 3 weeks

### Task 6.1: Close Task Management

**What:** Implement close_task table, task template system, and API for managing close tasks by entity and period.

**Design:**
```sql
-- migrations/010_close_management.sql
CREATE TABLE close_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    entity_id       UUID REFERENCES legal_entity(id),
    task_name       VARCHAR(255) NOT NULL,
    task_type       VARCHAR(50) NOT NULL,
    sort_order      INTEGER NOT NULL,
    depends_on_task_id UUID REFERENCES close_task(id),
    assigned_to     UUID,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    due_at          TIMESTAMPTZ,
    task_details    JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- `POST /api/close/initialise?period_id=X` generates close tasks from templates for all active entities
- Task dependencies enforced: task B (depends on A) cannot be started until A is completed
- `PATCH /api/close/tasks/:id` updates status; valid transitions: pending -> in_progress -> completed (or skipped)
- Task assignment: `PATCH /api/close/tasks/:id` with assigned_to sets the owner
- Overdue detection: tasks past due_at flagged as overdue in queries
- `GET /api/close/dashboard?period_id=X` returns: total_tasks, completed, overdue, blocked, pct_complete
- Entity-level rollup: `GET /api/close/entities?period_id=X` shows status per entity (all tasks complete, some pending, blocked)
- Bulk operations: `POST /api/close/tasks/bulk-assign` assigns multiple tasks to a user

---

### Task 6.2: Period Close & Lock

**What:** Implement period close workflow: all close tasks must be completed, final consolidation must pass validation, CFO approval required, then period is locked (no further data changes).

**Design:**
```rust
// backend/src/domain/close.rs
pub async fn close_period(
    pool: &PgPool,
    tenant_id: Uuid,
    period_id: Uuid,
    closed_by: Uuid,
) -> Result<(), CloseError> {
    // 1. Verify all close tasks for this period are completed or skipped
    // 2. Verify a consolidation run exists with status "completed" and no Error-severity validations
    // 3. Verify the CFO (or designated approver) has signed off
    // 4. Set fiscal_period.is_closed = true, closed_at = now(), closed_by = user
    // 5. Prevent further trial balance imports, journal postings, and consolidation runs for this period
    // 6. Log to audit_log
}
```

**Testing:**
- Cannot close period with incomplete close tasks: returns 422 with list of incomplete tasks
- Cannot close period without a completed consolidation run: returns 422
- Cannot close period without CFO sign-off: returns 422
- Successful close sets is_closed=true; subsequent imports/journals for this period return 422 "Period is closed"
- Period re-open: `POST /api/periods/:id/reopen` (requires admin role) reverts is_closed to false
- Audit log records the close event with the user who closed it
- Close metadata JSONB stores the signoff chain (who signed off, when, in what role)

---

### Task 6.3: Close Dashboard UI

**What:** Build the close management dashboard: visual status grid (entities vs. tasks), Gantt-style timeline, and drill-down to individual tasks.

**Testing:**
- Dashboard renders entity-vs-task grid with color-coded status (green=complete, yellow=in progress, red=overdue, grey=pending)
- Clicking an entity row expands to show all tasks for that entity with assignee and due date
- Clicking a task opens the task detail panel with status history, notes, and completion controls
- Filter by status: show only overdue tasks, or only blocked tasks
- Close button disabled until all preconditions met; hover shows missing preconditions
- Real-time updates: task completion by one user reflects immediately for other users viewing the dashboard (via polling or SSE)

### Definition of Done — Phase 6

- [ ] Close tasks generated from templates for all entities in a period
- [ ] Task dependencies enforced (cannot start dependent task until predecessor completes)
- [ ] Close dashboard shows entity-vs-task grid with real-time status
- [ ] Period close enforces preconditions (all tasks done, consolidation valid, CFO sign-off)
- [ ] Closed periods reject further data modifications
- [ ] Period re-open available for admin role
- [ ] All close operations logged in audit_log

---

## Phase 7: Reporting & Financial Statements

**Goal:** Generate consolidated financial statements (P&L, balance sheet, cash flow, equity changes) and management reporting packs from consolidated data. At phase end, users can view and export publication-quality financial statements.

**Duration:** 3 weeks

### Task 7.1: Financial Statement Templates

**What:** Define configurable statement templates mapping account groups to statement line items for P&L, balance sheet, cash flow (indirect method), and statement of changes in equity.

**Design:**
```rust
// backend/src/domain/reports.rs
pub struct StatementTemplate {
    pub statement_type: StatementType, // ProfitAndLoss, BalanceSheet, CashFlow, EquityChanges
    pub gaap_framework: GaapFramework,
    pub sections: Vec<StatementSection>,
}

pub struct StatementSection {
    pub label: String,
    pub line_items: Vec<LineItem>,
    pub subtotal: bool,
}

pub struct LineItem {
    pub label: String,
    pub account_filter: AccountFilter, // by account_type, account_group, or specific account codes
    pub sign_convention: SignConvention, // Natural, Reversed (for expenses shown as positive)
    pub is_calculated: bool, // subtotal, total, or derived line
}
```

**Testing:**
- IFRS balance sheet template: Current Assets, Non-Current Assets, Current Liabilities, Non-Current Liabilities, Equity sections
- P&L template: Revenue, Cost of Sales, Gross Profit (calculated), Operating Expenses, Operating Income (calculated), etc.
- Templates are tenant-customisable: add/remove/reorder line items
- Cash flow (indirect method): starts from net income, adjusts for non-cash items, working capital changes
- Template renders correctly with actual consolidated data from Phase 5 golden file dataset
- Comparative periods: template can show current period alongside prior period and variance

---

### Task 7.2: Report Generation Engine

**What:** Generate financial statements from consolidated data using templates, with support for comparative periods, variance analysis, and export to PDF/Excel.

**Design:**
```rust
// backend/src/services/report_service.rs
pub async fn generate_financial_statement(
    pool: &PgPool,
    params: ReportParams,
) -> Result<FinancialStatement, ReportError> {
    // 1. Load consolidated_balance for current period and comparison period
    // 2. Map account balances to template line items
    // 3. Compute calculated lines (subtotals, totals, ratios)
    // 4. Compute variances (amount change, percentage change)
    // 5. Return structured report data
}
```

**Testing:**
- Consolidated P&L generated with correct revenue, expenses, and net income
- Balance sheet: total assets = total liabilities + total equity (validated in report output)
- Comparative report: current period vs. prior period with absolute and percentage variance
- Excel export: downloads XLSX with formatted financial statements (column widths, number formatting, borders)
- PDF export: renders publication-quality financial statements via headless Chromium or wkhtmltopdf
- Management reporting pack: bundles P&L + balance sheet + cash flow into a single document with cover page

---

### Task 7.3: Report Viewer UI

**What:** Interactive report viewer with drill-down from summary lines to account-level detail to entity-level detail to individual journal entries.

**Testing:**
- Financial statement displays with proper formatting (thousands separator, parentheses for negatives)
- Click on a line item (e.g., "Revenue: $12,345,678") drills down to account-level breakdown
- Click on an account balance drills down to entity-level contributions
- Click on an entity balance drills down to journal entries that make up that balance
- Full data lineage: from consolidated report line -> accounts -> entities -> journals -> source import
- Export buttons for PDF and Excel on every report view

### Definition of Done — Phase 7

- [ ] Financial statement templates for P&L, balance sheet, cash flow, equity changes (IFRS default)
- [ ] Templates are customisable per tenant
- [ ] Report generation produces correct figures matching consolidation output
- [ ] Comparative period reporting with variance analysis
- [ ] Drill-down from report line -> accounts -> entities -> journals
- [ ] PDF and Excel export produce publication-quality output
- [ ] Management reporting pack bundles multiple statements

---

## Phase 8: Multi-GAAP Support (Parallel Ledgers)

**Goal:** Implement simultaneous IFRS and US GAAP consolidation from a single source of actuals, with structured GAAP bridge entries and per-difference rationale tracking.

**Duration:** 3 weeks

### Task 8.1: GAAP Bridge Entry System

**What:** Implement gaap_bridge_entry table, API for creating and managing bridge entries categorised by adjustment type (lease accounting, revenue recognition, pension, etc.).

**Design:**
```sql
-- migrations/011_gaap_bridge.sql
CREATE TABLE gaap_bridge_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    source_gaap     VARCHAR(30) NOT NULL,
    target_gaap     VARCHAR(30) NOT NULL,
    adjustment_category VARCHAR(50) NOT NULL,
    journal_id      UUID REFERENCES journal_entry(id),
    source_amount   NUMERIC(20, 4) NOT NULL,
    adjustment_amount NUMERIC(20, 4) NOT NULL,
    target_amount   NUMERIC(20, 4) NOT NULL,
    bridge_details  JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- Bridge entry created with source_gaap=US_GAAP, target_gaap=IFRS, category=lease_accounting
- Validation: target_amount = source_amount + adjustment_amount
- `GET /api/gaap-bridge?entity_id=X&period_id=Y` returns all bridge entries with rationale
- Bridge summary: `GET /api/gaap-bridge/summary?period_id=Y` shows total adjustments by category
- Bridge entries linked to journal entries for the adjustment postings
- IFRS 16 lease reclassification: operating lease under US GAAP becomes ROU asset + lease liability under IFRS

---

### Task 8.2: Dual-GAAP Consolidation

**What:** Extend the consolidation engine to run both IFRS and US GAAP consolidations from the same source actuals, applying the bridge entries to produce parallel consolidated outputs.

**Testing:**
- Consolidation can be run with gaap_framework=IFRS and gaap_framework=US_GAAP independently
- US GAAP source data + bridge entries = IFRS consolidated output
- Both outputs available for the same period: `GET /api/consolidation/runs?period_id=X&gaap_framework=IFRS` and `...US_GAAP`
- GAAP reconciliation report: side-by-side comparison of IFRS vs. US GAAP consolidated figures with bridge entry breakdown
- Bridge entries are period-specific: each period requires its own bridge entries (no automatic roll-forward without review)

### Definition of Done — Phase 8

- [ ] GAAP bridge entries categorised by adjustment type with rationale
- [ ] Dual consolidation produces both IFRS and US GAAP consolidated statements from single source
- [ ] GAAP reconciliation report shows side-by-side differences with bridge explanation
- [ ] Bridge entries linked to underlying journal entries
- [ ] Bridge summary by category for management review

---

## Phase 9: AI-Powered Features

**Goal:** Implement the AI-native features that differentiate this platform from incumbents: automated IC matching, continuous close anomaly detection, and natural-language narrative generation.

**Duration:** 4 weeks

### Task 9.1: AI-Powered IC Matching

**What:** ML model that learns from historical IC match confirmations and disputes to suggest matches with confidence scoring.

**Design:**
```rust
// backend/src/ai/ic_matcher.rs
pub struct AIMatchSuggestion {
    pub sending_txn_id: Uuid,
    pub receiving_txn_id: Uuid,
    pub confidence: f64,
    pub reasoning: String,
    pub features: MatchFeatures,
}

pub struct MatchFeatures {
    pub amount_similarity: f64,         // normalised amount difference
    pub reference_similarity: f64,       // string similarity of references
    pub historical_pair_frequency: f64,  // how often these entities matched before
    pub transaction_type_match: bool,    // sender sale = receiver purchase
    pub timing_gap_days: i32,           // days between sender and receiver posting
}
```

**Testing:**
- AI matcher trained on 1000+ historical IC match pairs achieves > 85% precision at 90% recall threshold
- Confidence threshold configurable: default 0.80 (only suggest matches above this)
- Suggested matches presented to controller with confidence score and reasoning
- Controller confirms or rejects; feedback used to improve model
- Matches below threshold presented as "possible" rather than "suggested"
- Performance: matching 500 IC transactions across 50 entity pairs completes in under 10 seconds

---

### Task 9.2: Anomaly Detection (Continuous Close)

**What:** Statistical and ML-based anomaly detection on trial balance data, journal entries, and account balances to flag unusual patterns during the month.

**Design:**
```rust
// backend/src/ai/anomaly_detector.rs
pub struct Anomaly {
    pub entity_id: Uuid,
    pub anomaly_type: AnomalyType,
    pub severity: Severity,
    pub description: String,
    pub affected_accounts: Vec<Uuid>,
    pub evidence: serde_json::Value,
}

pub enum AnomalyType {
    UnusualBalance,          // account balance deviates >2 std dev from historical
    MissingAccrual,          // expected recurring accrual not posted
    LargeJournal,            // journal entry exceeds threshold for account/entity
    BalanceSignReversal,     // asset account goes credit, or liability goes debit
    IntercompanyImbalance,   // IC payable/receivable out of balance mid-month
    UnusualPostingPattern,   // journals posted outside normal business hours or by unusual users
}
```

**Testing:**
- Balance sign reversal: asset account with credit balance flagged with severity "Warning"
- Missing accrual: monthly accrual present in prior 6 months but absent in current month flagged
- Large journal: journal > 3x the average for that account/entity flagged
- Anomaly dashboard: `GET /api/anomalies?period_id=X` lists all detected anomalies with severity
- Controller can dismiss anomalies with notes (dismissed anomalies don't reappear)
- Anomaly detection runs on trial balance import and journal posting (near-real-time)
- False positive rate target: < 20% of flagged anomalies are dismissed without investigation

---

### Task 9.3: Natural-Language Commentary Generation

**What:** Use Claude API to generate draft MD&A commentary, variance explanations, and board-ready narrative from structured financial data.

**Design:**
```rust
// backend/src/ai/narrative_gen.rs
pub async fn generate_variance_commentary(
    client: &anthropic::Client,
    current_period: &FinancialStatement,
    prior_period: &FinancialStatement,
    template: &CommentaryTemplate,
) -> Result<NarrativeOutput, AIError> {
    let prompt = format!(
        "You are a financial controller drafting management commentary. \
         Analyse the following comparative financial data and write variance \
         explanations for material movements (>5% or >$100K change). \
         Use professional financial language suitable for a board report. \
         \n\nCurrent Period: {}\n\nPrior Period: {}\n\nTemplate: {}",
        serde_json::to_string(current_period)?,
        serde_json::to_string(prior_period)?,
        template.instructions,
    );

    let response = client
        .messages()
        .create(MessageCreateParams {
            model: "claude-sonnet-4-20250514",
            max_tokens: 4096,
            messages: vec![Message { role: "user", content: prompt }],
            ..Default::default()
        })
        .await?;

    Ok(NarrativeOutput {
        commentary: response.content[0].text.clone(),
        ai_generated: true,
        requires_review: true,
    })
}
```

**Testing:**
- Commentary generated for revenue variance > 10%: mentions revenue amount, percentage change, and possible drivers
- Commentary is factually accurate: stated amounts match the financial data provided
- Commentary uses professional financial language (no colloquialisms, no emojis)
- Commentary marked as ai_generated=true, requires_review=true (must be reviewed by controller before publication)
- Controller can edit, approve, or regenerate commentary
- Prompt caching: repeated calls with same financial context (different commentary sections) benefit from cached context
- Latency: commentary for a 5-section report generated in under 15 seconds

### Definition of Done — Phase 9

- [ ] AI IC matching achieves > 85% precision at 90% recall on test dataset
- [ ] Anomaly detection flags balance reversals, missing accruals, and large journals
- [ ] Anomaly dashboard with dismiss/acknowledge workflow
- [ ] Natural-language commentary generation produces factually accurate, professional-grade text
- [ ] All AI suggestions require human review/approval before taking effect
- [ ] AI confidence scores displayed alongside all suggestions
- [ ] AI features can be disabled per tenant via settings

---

## Phase 10: XBRL/iXBRL & Regulatory Filing

**Goal:** Implement XBRL taxonomy mapping, iXBRL document generation, and SEC EDGAR filing preparation for US public company users.

**Duration:** 3 weeks

### Task 10.1: XBRL Taxonomy Management

**What:** Load US GAAP 2026, IFRS 2025, and ESRS 2025 XBRL taxonomies as reference data. Provide UI for mapping group chart of accounts to taxonomy elements.

**Testing:**
- US GAAP 2026 taxonomy loaded: > 15,000 elements queryable by name and label
- IFRS 2025 taxonomy loaded: > 5,000 elements
- Account-to-XBRL mapping: `POST /api/xbrl-mappings` maps account to taxonomy element
- Mapping validation: period_type (instant vs. duration) matches account type (balance sheet vs. income statement)
- Coverage report: `GET /api/xbrl-mappings/coverage` shows percentage of accounts mapped and unmapped accounts

---

### Task 10.2: iXBRL Document Generation

**What:** Generate Inline XBRL documents (XHTML with embedded XBRL tags) from consolidated financial statements, suitable for SEC EDGAR filing.

**Testing:**
- Generated iXBRL document is valid XHTML (passes W3C validator)
- XBRL tags correctly reference taxonomy elements from the mapping
- Numeric facts tagged with correct unitRef, decimals, and contextRef
- SEC EDGAR filing viewer (Inline XBRL Viewer) renders the document correctly
- Document includes both human-readable financial statements and machine-readable XBRL tags
- Generated document passes the SEC EDGAR validation tool (EDGAR Filing Validator)

### Definition of Done — Phase 10

- [ ] XBRL taxonomies loaded and queryable (US GAAP 2026, IFRS 2025)
- [ ] Account-to-XBRL mapping UI with coverage reporting
- [ ] iXBRL document generation produces valid, EDGAR-compliant output
- [ ] Generated documents render correctly in the EDGAR Inline XBRL Viewer

---

## Phase 11: ESG/CSRD Consolidation

**Goal:** Add ESG data collection at entity level aligned to ESRS taxonomy, and roll up to group-level sustainability disclosures alongside financial consolidation.

**Duration:** 3 weeks

### Task 11.1: ESG Data Collection

**What:** Entity-level ESG data input forms aligned to ESRS disclosure requirements, stored in the entity_details JSONB field.

**Testing:**
- ESG data input form captures: Scope 1/2/3 emissions, energy consumption, employee metrics, governance indicators
- ESRS taxonomy mapping for each ESG data point
- Entity-level ESG data aggregatable across the group hierarchy
- Validation rules: mandatory ESRS fields flagged if missing
- Data quality checks: emissions intensity ratios calculated and cross-verified

---

### Task 11.2: Group-Level ESG Consolidation

**What:** Roll up entity-level ESG data to the group level following the same hierarchy and boundary rules used for financial consolidation.

**Testing:**
- ESG consolidation follows the same entity scope as financial consolidation (IFRS 10 control boundary)
- Emissions rolled up additively (Scope 1 + Scope 2 at group = sum of all entities)
- Proportional consolidation for joint ventures: ESG data included at ownership percentage
- ESG consolidation report output includes both absolute figures and intensity ratios
- ESRS XBRL tagging applied to group-level ESG disclosures

### Definition of Done — Phase 11

- [ ] Entity-level ESG data collection aligned to ESRS
- [ ] Group-level ESG rollup following financial consolidation boundaries
- [ ] ESG report output with ESRS XBRL tagging
- [ ] Proportional consolidation for JV ESG data

---

## Phase 12: Enterprise Hardening & SaaS Operations

**Goal:** Harden the platform for production SaaS deployment with enterprise-grade security, performance optimisation, monitoring, and operational tooling.

**Duration:** 4 weeks

### Task 12.1: Performance Optimisation

**What:** Optimise database queries, add connection pooling (PgBouncer), implement caching (Redis), and add query performance monitoring.

**Testing:**
- Consolidation of 500-entity group completes in under 60 seconds
- Dashboard page load under 2 seconds with 1000 trial balance rows
- Database query p95 latency under 100ms for read endpoints
- Connection pool handles 200 concurrent users without exhaustion
- Redis cache hit rate > 80% for reference data (currencies, exchange rates, account hierarchy)

---

### Task 12.2: Security Hardening

**What:** Penetration testing remediation, OWASP Top 10 compliance, API rate limiting, input sanitisation audit, and SOX control documentation.

**Testing:**
- OWASP ZAP scan produces zero high/critical findings
- API rate limiting: 100 requests/minute per user, 1000 requests/minute per tenant
- SQL injection: parameterised queries verified (sqlx compile-time checking)
- XSS: all user-supplied content sanitised in frontend rendering
- CORS: restricted to known origins in production
- SOX control matrix: documented controls for data access, approval workflows, and audit trail

---

### Task 12.3: Monitoring, Logging & Alerts

**What:** Structured logging (JSON), distributed tracing (OpenTelemetry), metrics (Prometheus), dashboards (Grafana), and PagerDuty/Slack alerting.

**Testing:**
- All API requests logged with request_id, user_id, tenant_id, duration, status_code
- Consolidation run duration tracked as a metric; alert if > 120 seconds
- Error rate alert: > 1% of requests returning 5xx triggers PagerDuty
- Database connection pool utilisation monitored; alert at > 80%
- Audit log retention: verified that no audit_log records are deleted (SOX compliance)

---

### Task 12.4: SaaS Multi-Tenancy & Billing

**What:** Tenant onboarding workflow, subscription tier management, usage metering, and Stripe billing integration.

**Testing:**
- New tenant signup creates tenant, admin user, seeds default data (currencies, translation rules, statement templates)
- Subscription tiers: standard (up to 20 entities), professional (up to 100 entities), enterprise (unlimited)
- Usage metering: entity count, user count, consolidation runs per month tracked
- Stripe webhook: subscription created, updated, cancelled events processed correctly
- Tenant deletion: soft-delete with 30-day data retention, then hard purge

### Definition of Done — Phase 12

- [ ] Performance targets met (500-entity consolidation < 60s, dashboard < 2s)
- [ ] OWASP ZAP scan clean
- [ ] SOX control matrix documented
- [ ] Monitoring and alerting operational (Prometheus + Grafana + PagerDuty)
- [ ] Tenant onboarding and billing integration working
- [ ] Production deployment on Kubernetes with auto-scaling
- [ ] Disaster recovery: database backup + restore tested, RPO < 1 hour, RTO < 4 hours
- [ ] Load test: 200 concurrent users, zero errors, p95 < 2 seconds

---

## Summary

| Phase | Name | Duration | Dependencies | Key Deliverable |
|-------|------|----------|--------------|-----------------|
| 1 | Foundation & Core Data Model | 4 weeks | None | Project scaffold, auth, reference data API |
| 2 | Entity Management & Hierarchies | 3 weeks | Phase 1 | Entity CRUD, hierarchies, ownership |
| 3 | Financial Data | 4 weeks | Phase 1, 2 | Trial balance, journals, data import |
| 4A | Currency Translation | 3 weeks | Phase 3 | IAS 21 / ASC 830 translation engine |
| 4B | Intercompany Management | 3 weeks | Phase 3 | IC matching, disputes, elimination journals |
| 5 | Consolidation Engine | 5 weeks | Phase 4A, 4B | Core consolidation with NCI and validation |
| 6 | Close Management & Audit | 3 weeks | Phase 5 | Close tasks, period lock, dashboard |
| 7 | Reporting & Financial Statements | 3 weeks | Phase 5, 6 | P&L, balance sheet, cash flow, export |
| 8 | Multi-GAAP Support | 3 weeks | Phase 5 | IFRS/US GAAP parallel consolidation |
| 9 | AI-Powered Features | 4 weeks | Phase 5, 7 | IC matching AI, anomaly detection, narrative gen |
| 10 | XBRL/iXBRL & Regulatory Filing | 3 weeks | Phase 7, 8 | SEC EDGAR-compliant iXBRL output |
| 11 | ESG/CSRD Consolidation | 3 weeks | Phase 5, 7 | ESRS-aligned ESG data rollup |
| 12 | Enterprise Hardening | 4 weeks | Phases 1-9 | Production SaaS readiness |

**Total estimated duration:** ~45 weeks (with Phase 4A/4B parallel, and Phases 8/9/10/11 partially parallelisable)

**Critical path:** Phase 1 -> 2 -> 3 -> 4A -> 5 -> 7 -> 10 (regulatory filing readiness)

**MVP (Phases 1-7):** ~25 weeks to a functional consolidation platform with close management and reporting. This is the minimum viable product for mid-market controllers.
