# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Financial Reporting & Consolidation · Created: 2026-05-12

## Philosophy

This model uses a pragmatic hybrid approach: the core structural and financial data that is well-defined by accounting standards (entity hierarchies, chart of accounts, trial balances, journal entries) lives in typed relational columns with full referential integrity. Variable, jurisdiction-specific, GAAP-variant, and rapidly evolving data (local statutory fields, ESRS/ESG attributes, entity-level custom dimensions, AI-generated metadata) is stored in JSONB columns on the same tables.

The design recognises that financial consolidation operates at the intersection of the highly standardised (IFRS 10, ASC 810, IAS 21 define exactly what fields are needed for consolidation calculations) and the highly variable (each jurisdiction has different statutory filing requirements, each entity may have custom fields, ESG reporting standards are still evolving). A pure 3NF schema forces premature commitment to specific fields for every jurisdiction; a pure document store sacrifices the integrity guarantees that financial data demands. The hybrid approach lets you have both.

This pattern is used by modern SaaS platforms that must support multi-region, multi-standard deployments: Stripe stores core payment fields relationally with JSONB metadata; Shopify uses typed columns for commerce primitives with JSONB for merchant-customisable attributes; and GitHub stores structured issue data with JSONB for custom project fields. PostgreSQL's JSONB type with GIN indexes makes this approach performant and queryable.

**Best for:** Teams building an MVP that must ship quickly, support multiple jurisdictions without separate schema branches, and accommodate rapidly evolving requirements (CSRD/ESRS, IFRS 18) without blocking DDL migrations.

**Trade-offs:**
- Pro: Rapid schema evolution — new jurisdiction-specific fields added via JSONB without migrations
- Pro: Fewer tables than pure 3NF (~25-30 vs. ~37-45) — simpler to understand and maintain
- Pro: Core financial integrity preserved — consolidation-critical fields are typed and constrained
- Pro: Multi-GAAP and multi-jurisdiction support without schema forking
- Pro: Excellent for MVP/startup velocity — ship consolidation features quickly, refine schema later
- Pro: JSONB GIN indexes enable efficient queries on variable fields
- Con: JSONB fields bypass CHECK constraints and foreign keys — validation must happen at the application layer
- Con: Schema documentation is split between DDL and JSONB conventions — requires discipline
- Con: Reporting tools and BI platforms may struggle with JSONB fields compared to flat relational columns
- Con: Risk of "JSONB sprawl" — without governance, JSONB columns become undocumented dumping grounds
- Con: Aggregation queries on JSONB fields are slower than on typed columns, even with GIN indexes

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IFRS 10 — Consolidated Financial Statements | Core ownership and consolidation method fields are relational. IFRS 10-specific control assessment details stored in JSONB `ifrs_details` on ownership records |
| IAS 21 — Foreign Exchange Rates | Translation rules and rates are fully relational. Per-entity translation overrides in JSONB `translation_overrides` |
| ASC 810 — US GAAP Consolidation | VIE analysis details stored in JSONB `gaap_details` alongside relational consolidation_method field |
| IFRS 3 — Business Combinations | Core acquisition fields relational. Fair value allocation breakdowns in JSONB `acquisition_details` |
| IFRS 18 — Presentation and Disclosure | New income statement categories stored in JSONB `ifrs18_presentation` on account records until the standard is finalised and field names are stable enough for relational columns |
| ESRS / CSRD | ESG data collection uses JSONB `esg_data` on entity records — the standard is still evolving, making typed columns premature |
| XBRL / iXBRL | Taxonomy mapping stored relationally. Custom extension elements in JSONB |
| ISO 4217 | Currency code is a typed CHAR(3) column with FK constraint |
| ISO 3166-1 | Jurisdiction is a typed CHAR(2) column |
| SOX Section 404 | Audit log with old/new JSONB diffs. JSONB enables capturing changes to both relational and JSONB fields |

---

## Core Schema

### Tenant & Reference Data

```sql
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    -- JSONB for tenant-level settings that vary by deployment
    settings        JSONB NOT NULL DEFAULT '{}',
    /* settings example:
    {
        "default_reporting_currency": "USD",
        "fiscal_year_start_month": 1,
        "enabled_gaap_frameworks": ["IFRS", "US_GAAP"],
        "enabled_modules": ["consolidation", "close_management", "ic_matching"],
        "ai_features": {"ic_auto_match": true, "anomaly_detection": true, "narrative_generation": false},
        "branding": {"logo_url": "...", "primary_color": "#1E40AF"}
    }
    */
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
CREATE INDEX idx_exchange_rate_lookup ON exchange_rate (tenant_id, from_currency, to_currency, rate_type, effective_date);
```

### Fiscal Periods

```sql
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
    -- JSONB for close process metadata
    close_metadata  JSONB NOT NULL DEFAULT '{}',
    /* close_metadata example:
    {
        "target_close_date": "2026-02-15",
        "actual_close_date": "2026-02-14",
        "close_cycle_days": 12,
        "signoff_chain": [
            {"user_id": "...", "role": "controller", "signed_at": "2026-02-14T16:30:00Z"},
            {"user_id": "...", "role": "cfo", "signed_at": "2026-02-14T17:00:00Z"}
        ]
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, fiscal_year, period_number, period_type)
);
CREATE INDEX idx_fiscal_period_lookup ON fiscal_period (tenant_id, fiscal_year, is_closed);
```

---

## Entity Management

```sql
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
    -- JSONB for jurisdiction-specific and variable entity attributes
    entity_details  JSONB NOT NULL DEFAULT '{}',
    /* entity_details example (varies by jurisdiction):
    {
        "lei": "549300EXAMPLE000001",
        "tax_id": "12-3456789",
        "local_gaap": "US_GAAP",
        "company_registration_number": "DEL-12345-LLC",
        "registered_address": {
            "street": "100 Main Street",
            "city": "Wilmington",
            "state": "DE",
            "postal_code": "19801",
            "country": "US"
        },
        "statutory_auditor": "Deloitte LLP",
        "sector_codes": {"sic": "6199", "naics": "523130"},
        "date_of_incorporation": "2015-03-15",
        "fiscal_year_end_month": 12,
        -- German HGB-specific fields (only for jurisdiction=DE)
        "hgb_details": {
            "handelsregister_number": "HRB 123456",
            "rechtsform": "GmbH",
            "stammkapital": 25000.00
        },
        -- ESG/CSRD data (evolving standard)
        "esg_data": {
            "employee_count": 250,
            "scope1_emissions_tco2": 1500.5,
            "scope2_emissions_tco2": 800.2,
            "energy_consumption_mwh": 4500,
            "reporting_boundary": "operational_control"
        }
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_entity_tenant ON legal_entity (tenant_id, is_active);
CREATE INDEX idx_entity_jurisdiction ON legal_entity (tenant_id, jurisdiction);
-- GIN index for JSONB queries (e.g., find all entities with specific LEI)
CREATE INDEX idx_entity_details ON legal_entity USING GIN (entity_details);

-- Entity hierarchy: relational for structural integrity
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
CREATE INDEX idx_hierarchy_parent ON entity_hierarchy (tenant_id, hierarchy_type, parent_entity_id)
    WHERE effective_to IS NULL;

-- Ownership: core fields relational, GAAP-specific details in JSONB
CREATE TABLE ownership_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    child_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    ownership_pct   NUMERIC(7, 4) NOT NULL,
    consolidation_method VARCHAR(30) NOT NULL,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    -- JSONB for GAAP-framework-specific ownership details
    gaap_details    JSONB NOT NULL DEFAULT '{}',
    /* gaap_details example:
    {
        "ifrs": {
            "control_basis": "voting_majority",
            "potential_voting_rights": false,
            "structured_entity": false,
            "nci_measurement": "proportionate_share"
        },
        "us_gaap": {
            "model": "voting_interest",
            "vie_assessment": false,
            "primary_beneficiary": true
        }
    }
    */
    -- JSONB for acquisition details (IFRS 3)
    acquisition_details JSONB,
    /* acquisition_details example:
    {
        "acquisition_date": "2026-01-15",
        "acquisition_cost": 5000000.00,
        "acquisition_currency": "USD",
        "goodwill": 1200000.00,
        "bargain_purchase_gain": null,
        "fair_value_allocations": {
            "intangible_assets": 800000.00,
            "property_plant_equipment": 1500000.00,
            "deferred_tax_liability": -300000.00,
            "customer_relationships": 500000.00,
            "trademark": 200000.00
        },
        "contingent_consideration": {
            "type": "earnout",
            "fair_value": 500000.00,
            "max_amount": 1000000.00,
            "conditions": "Revenue target of $10M in Year 1"
        }
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, parent_entity_id, child_entity_id, effective_from)
);
CREATE INDEX idx_ownership_active ON ownership_record (tenant_id, parent_entity_id)
    WHERE effective_to IS NULL;
```

---

## Chart of Accounts

```sql
CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(30) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    parent_account_id UUID REFERENCES account(id), -- self-referencing hierarchy
    account_type    VARCHAR(30) NOT NULL,
    normal_balance  CHAR(1) NOT NULL,
    is_intercompany BOOLEAN NOT NULL DEFAULT false,
    translation_method VARCHAR(20) NOT NULL DEFAULT 'current',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for account-level metadata, XBRL mappings, and custom dimensions
    account_metadata JSONB NOT NULL DEFAULT '{}',
    /* account_metadata example:
    {
        "statement_section": "current_assets",
        "ifrs18_category": "operating",
        "xbrl_mappings": {
            "US_GAAP_2026": "us-gaap:CashAndCashEquivalentsAtCarryingValue",
            "IFRS_2025": "ifrs-full:CashAndCashEquivalents"
        },
        "custom_dimensions": {
            "product_line": true,
            "region": true,
            "cost_centre": false
        },
        "reconciliation_required": true,
        "materiality_threshold": 10000.00
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_account_type ON account (tenant_id, account_type, is_active);
CREATE INDEX idx_account_metadata ON account USING GIN (account_metadata);

-- Account mapping: local ERP accounts -> group chart of accounts
CREATE TABLE account_mapping (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    source_account_code VARCHAR(50) NOT NULL,
    target_account_id UUID NOT NULL REFERENCES account(id),
    mapping_rule    VARCHAR(50) NOT NULL DEFAULT 'direct',
    -- JSONB for complex mapping rules
    mapping_config  JSONB,
    /* mapping_config example for split rule:
    {
        "split_rules": [
            {"target_account": "6100", "pct": 60, "condition": "cost_centre = 'SALES'"},
            {"target_account": "6200", "pct": 40, "condition": "cost_centre = 'ADMIN'"}
        ]
    }
    */
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, source_account_code, target_account_id, effective_from)
);
```

---

## Financial Data

```sql
-- Trial balance: core financial fields relational, flexible dimensions in JSONB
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
    -- JSONB for custom dimension breakdowns
    dimensions      JSONB NOT NULL DEFAULT '{}',
    /* dimensions example:
    {
        "product_line": "software_licences",
        "region": "EMEA",
        "cost_centre": "CC-500",
        "project": "PRJ-2026-042"
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, scenario, account_id, currency_code)
);
CREATE INDEX idx_tb_entity_period ON trial_balance (tenant_id, entity_id, period_id, scenario);
CREATE INDEX idx_tb_account ON trial_balance (tenant_id, account_id, period_id);
CREATE INDEX idx_tb_dimensions ON trial_balance USING GIN (dimensions);

-- Journal entries: header + lines
CREATE TABLE journal_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    journal_number  VARCHAR(50) NOT NULL,
    journal_type    VARCHAR(30) NOT NULL,
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    scenario        VARCHAR(30) NOT NULL DEFAULT 'actual',
    description     TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    is_auto_generated BOOLEAN NOT NULL DEFAULT false,
    -- JSONB for journal metadata (AI confidence, approval chain, etc.)
    journal_metadata JSONB NOT NULL DEFAULT '{}',
    /* journal_metadata example:
    {
        "auto_gen_source": "ic_elimination",
        "ai_confidence": 0.94,
        "ai_reasoning": "Matched AR/AP invoices with 6% FX timing difference within tolerance",
        "approval_chain": [
            {"user_id": "...", "action": "submitted", "at": "2026-02-10T14:00:00Z"},
            {"user_id": "...", "action": "approved", "at": "2026-02-10T16:30:00Z"},
            {"user_id": "...", "action": "posted", "at": "2026-02-10T17:00:00Z"}
        ],
        "linked_reconciliation_id": "...",
        "reversal_of": null,
        "reversed_by": null
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, journal_number)
);
CREATE INDEX idx_journal_period ON journal_entry (tenant_id, period_id, journal_type, status);

CREATE TABLE journal_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    journal_id      UUID NOT NULL REFERENCES journal_entry(id) ON DELETE CASCADE,
    line_number     INTEGER NOT NULL,
    account_id      UUID NOT NULL REFERENCES account(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    partner_entity_id UUID REFERENCES legal_entity(id),
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    debit_amount    NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_amount   NUMERIC(20, 4) NOT NULL DEFAULT 0,
    description     TEXT,
    -- JSONB for line-level custom dimensions
    dimensions      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, journal_id, line_number)
);
CREATE INDEX idx_journal_line_account ON journal_line (tenant_id, account_id);
```

---

## Intercompany Management

```sql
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
    -- JSONB for match status, dispute details, and AI metadata
    match_data      JSONB NOT NULL DEFAULT '{}',
    /* match_data example:
    {
        "match_status": "matched",
        "matched_with_txn_id": "...",
        "match_method": "ai_suggested",
        "ai_confidence": 0.96,
        "difference": {
            "amount": 125.50,
            "reason": "fx_timing",
            "within_tolerance": true
        },
        "dispute": null,
        "elimination_journal_id": "..."
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ic_txn_entities ON intercompany_transaction (tenant_id, period_id, sending_entity_id, receiving_entity_id);
CREATE INDEX idx_ic_txn_match ON intercompany_transaction USING GIN (match_data);
```

---

## Consolidation

```sql
CREATE TABLE consolidation_run (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario        VARCHAR(30) NOT NULL DEFAULT 'actual',
    hierarchy_type  VARCHAR(50) NOT NULL,
    top_entity_id   UUID NOT NULL REFERENCES legal_entity(id),
    reporting_currency CHAR(3) NOT NULL REFERENCES currency(code),
    gaap_framework  VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'running',
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    -- JSONB for run statistics and configuration snapshot
    run_details     JSONB NOT NULL DEFAULT '{}',
    /* run_details example:
    {
        "entity_count": 45,
        "duration_seconds": 47,
        "exchange_rates_snapshot": {
            "EUR/USD": {"closing": 1.0850, "average": 1.0725},
            "GBP/USD": {"closing": 1.2650, "average": 1.2580}
        },
        "validation_warnings": [
            {"entity": "DE-SUB-003", "warning": "TB not balanced: diff=0.01"},
            {"entity": "UK-SUB-001", "warning": "Missing Q1 average rate for GBP/CHF"}
        ],
        "summary": {
            "total_assets": 123456789.00,
            "total_liabilities": 78901234.00,
            "total_equity": 44555555.00
        }
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_consol_run_period ON consolidation_run (tenant_id, period_id, scenario, status);

CREATE TABLE consolidated_balance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    consolidation_run_id UUID NOT NULL REFERENCES consolidation_run(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    component       VARCHAR(30) NOT NULL,
    opening_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    activity        NUMERIC(20, 4) NOT NULL DEFAULT 0,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    -- JSONB for translation details and component breakdown
    component_details JSONB NOT NULL DEFAULT '{}',
    /* component_details example (for 'translated' component):
    {
        "source_currency": "EUR",
        "source_amount": 100000.00,
        "exchange_rate": 1.0850,
        "translation_method": "closing_rate",
        "cta_amount": -1250.00
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, consolidation_run_id, entity_id, account_id, currency_code, component)
);
CREATE INDEX idx_consol_balance ON consolidated_balance (tenant_id, consolidation_run_id, entity_id, component);
```

---

## Close Management

```sql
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
    -- JSONB for task-specific configuration and completion details
    task_details    JSONB NOT NULL DEFAULT '{}',
    /* task_details example:
    {
        "template_id": "...",
        "instructions": "Post all month-end accruals per the standard accrual checklist",
        "sla_hours": 24,
        "started_at": "2026-02-09T09:00:00Z",
        "completed_at": "2026-02-09T14:30:00Z",
        "completed_by": "...",
        "completion_notes": "6 accruals posted, total $45,000",
        "attachments": [
            {"name": "accrual_schedule.xlsx", "storage_ref": "s3://..."}
        ],
        "ai_prediction": {
            "predicted_completion": "2026-02-09T15:00:00Z",
            "risk_score": 0.15
        }
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_close_task_status ON close_task (tenant_id, period_id, status);
CREATE INDEX idx_close_task_entity ON close_task (tenant_id, entity_id, period_id);
```

---

## Multi-GAAP Bridge

```sql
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
    -- JSONB for adjustment rationale, AI metadata, and standard references
    bridge_details  JSONB NOT NULL DEFAULT '{}',
    /* bridge_details example:
    {
        "category": "lease_accounting",
        "ifrs_standard": "IFRS 16",
        "us_gaap_standard": "ASC 842",
        "description": "Operating lease reclassification: IFRS 16 recognises ROU asset and lease liability; US GAAP ASC 842 maintains operating lease treatment",
        "ai_generated": true,
        "ai_confidence": 0.91,
        "ai_reasoning": "Identified 3 operating leases totalling $2.1M that require IFRS 16 on-balance-sheet treatment but remain off-balance-sheet under ASC 842 operating lease classification",
        "supporting_documents": ["lease_schedule_q1_2026.pdf"],
        "prior_period_reference": "Same adjustment applied in Q4 2025: $1.95M"
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gaap_bridge ON gaap_bridge_entry (tenant_id, entity_id, period_id, source_gaap, target_gaap);
```

---

## Users, Roles & Audit

```sql
CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for SSO claims, preferences, and entity-scoped permissions
    user_profile    JSONB NOT NULL DEFAULT '{}',
    /* user_profile example:
    {
        "identity_provider": "entra_id",
        "external_id": "00000000-0000-0000-0000-000000000000",
        "roles": ["group_controller"],
        "entity_permissions": {
            "US-HOLD-001": ["view", "edit", "approve"],
            "DE-SUB-003": ["view"],
            "*": ["view"]
        },
        "preferences": {
            "default_hierarchy": "statutory",
            "timezone": "America/New_York",
            "locale": "en-US"
        }
    }
    */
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
    /* metadata example:
    {
        "ip_address": "10.0.1.50",
        "user_agent": "Mozilla/5.0...",
        "correlation_id": "req-abc-123",
        "source": "web_ui"
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_resource ON audit_log (tenant_id, resource_type, resource_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (tenant_id, user_id, created_at);
```

---

## ERP Integration

```sql
CREATE TABLE erp_connection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    erp_type        VARCHAR(50) NOT NULL,
    connection_name VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    -- JSONB for connection config (auth details stored in vault, not here)
    connection_config JSONB NOT NULL DEFAULT '{}',
    /* connection_config example:
    {
        "auth_method": "oauth2",
        "credentials_vault_ref": "vault://erp-creds/netsuite-us-sub-001",
        "base_url": "https://12345.suitetalk.api.netsuite.com",
        "sync_schedule": "0 6 * * *",
        "account_mapping_profile": "us_gaap_standard",
        "field_mappings": {
            "account_code": "$.mainLine.account.internalId",
            "amount": "$.mainLine.amount",
            "posting_date": "$.tranDate"
        }
    }
    */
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
    -- JSONB for import statistics and error details
    import_results  JSONB NOT NULL DEFAULT '{}',
    /* import_results example:
    {
        "total_rows": 247,
        "imported_rows": 245,
        "error_rows": 2,
        "errors": [
            {"row": 103, "field": "account_code", "error": "No mapping found for account 9999"},
            {"row": 201, "field": "amount", "error": "Non-numeric value in amount field"}
        ],
        "validation_summary": {
            "total_debits": 15234567.89,
            "total_credits": 15234567.89,
            "is_balanced": true
        },
        "file_reference": "s3://imports/2026/02/batch-abc123.csv"
    }
    */
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    imported_by     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_import_batch ON data_import_batch (tenant_id, entity_id, period_id, status);
```

---

## Row-Level Security

```sql
ALTER TABLE legal_entity ENABLE ROW LEVEL SECURITY;
ALTER TABLE trial_balance ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_entry ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_line ENABLE ROW LEVEL SECURITY;
ALTER TABLE consolidated_balance ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON legal_entity
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY tenant_isolation ON trial_balance
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY tenant_isolation ON journal_entry
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

---

## Example Queries

### JSONB containment query: find entities with ESG data

```sql
-- Find all entities that have reported Scope 1 emissions
SELECT
    le.code,
    le.name,
    le.jurisdiction,
    le.entity_details->'esg_data'->>'scope1_emissions_tco2' AS scope1_tco2,
    le.entity_details->'esg_data'->>'employee_count' AS employees
FROM legal_entity le
WHERE le.tenant_id = :tenant_id
  AND le.is_active = true
  AND le.entity_details @> '{"esg_data": {"scope1_emissions_tco2": 0}}'::JSONB IS NOT TRUE
  AND le.entity_details ? 'esg_data'
  AND (le.entity_details->'esg_data'->>'scope1_emissions_tco2')::NUMERIC > 0
ORDER BY (le.entity_details->'esg_data'->>'scope1_emissions_tco2')::NUMERIC DESC;
```

### Custom dimension aggregation on trial balance

```sql
-- Revenue by product line across all entities for a period
SELECT
    tb.dimensions->>'product_line' AS product_line,
    le.name AS entity_name,
    SUM(tb.credit_activity - tb.debit_activity) AS net_revenue
FROM trial_balance tb
JOIN legal_entity le ON le.id = tb.entity_id
JOIN account a ON a.id = tb.account_id
WHERE tb.tenant_id = :tenant_id
  AND tb.period_id = :period_id
  AND tb.scenario = 'actual'
  AND a.account_type = 'revenue'
  AND tb.dimensions ? 'product_line'
GROUP BY tb.dimensions->>'product_line', le.name
ORDER BY net_revenue DESC;
```

### AI-suggested IC matches with confidence

```sql
-- Get all AI-suggested IC matches pending confirmation
SELECT
    ict.id,
    s.name AS sender,
    r.name AS receiver,
    ict.transaction_type,
    ict.sending_amount,
    ict.sending_currency,
    ict.match_data->>'match_status' AS match_status,
    ict.match_data->>'ai_confidence' AS confidence,
    ict.match_data->'difference'->>'amount' AS diff_amount,
    ict.match_data->'difference'->>'reason' AS diff_reason
FROM intercompany_transaction ict
JOIN legal_entity s ON s.id = ict.sending_entity_id
JOIN legal_entity r ON r.id = ict.receiving_entity_id
WHERE ict.tenant_id = :tenant_id
  AND ict.period_id = :period_id
  AND ict.match_data->>'match_status' = 'ai_suggested'
ORDER BY (ict.match_data->>'ai_confidence')::NUMERIC DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Reference Data | 3 | tenant, currency, exchange_rate |
| Fiscal Periods | 1 | fiscal_period (with close_metadata JSONB) |
| Entity Management | 3 | legal_entity, entity_hierarchy, ownership_record |
| Chart of Accounts | 2 | account, account_mapping |
| Financial Data | 3 | trial_balance, journal_entry, journal_line |
| Intercompany | 1 | intercompany_transaction (match data in JSONB) |
| Consolidation | 2 | consolidation_run, consolidated_balance |
| Close Management | 1 | close_task (with rich JSONB task_details) |
| Multi-GAAP Bridge | 1 | gaap_bridge_entry |
| Users & Audit | 2 | app_user, audit_log |
| ERP Integration | 2 | erp_connection, data_import_batch |
| **Total** | **21** | |

---

## Key Design Decisions

1. **JSONB for the variable, relational for the invariant** — the dividing line is clear: if IFRS 10, ASC 810, or IAS 21 defines the field as necessary for consolidation calculations (ownership_pct, consolidation_method, exchange_rate, account_type, debit/credit amounts), it is a typed relational column. If the field varies by jurisdiction, GAAP framework, or is still evolving (ESG data, IFRS 18 categories, AI confidence scores), it goes in JSONB.

2. **Fewer tables, same data** — this model achieves the same functional coverage as the normalized model (Suggestion 1) with ~21 tables instead of ~37. The reduction comes from collapsing match/dispute tables into JSONB on intercompany_transaction, collapsing role/permission tables into JSONB on app_user, and eliminating separate XBRL and template tables. This simplifies the codebase and reduces JOIN complexity.

3. **GIN indexes on JSONB columns** — PostgreSQL GIN indexes enable efficient containment queries (`@>`), existence checks (`?`), and path-based queries on JSONB columns. This makes queries like "find all entities in jurisdiction DE with HGB details" performant without requiring a separate table for German statutory fields.

4. **JSONB for multi-GAAP details** — the `gaap_details` column on ownership_record stores IFRS-specific and US GAAP-specific assessment details in a structured JSON object. This avoids the need for separate ifrs_ownership_assessment and us_gaap_ownership_assessment tables, and gracefully extends to additional GAAP frameworks (J-GAAP, HGB, etc.) without schema changes.

5. **Custom dimensions via JSONB** — the `dimensions` column on trial_balance and journal_line enables entity-level custom dimensions (product line, region, cost centre, project) without the multi-dimensional schema complexity that Oracle FCCS requires. New dimensions are added by convention, not by DDL.

6. **Role/permission in JSONB** — user roles and entity-scoped permissions are stored in the `user_profile` JSONB column rather than in separate role, permission, and junction tables. This trades referential integrity for flexibility — a reasonable trade-off for a SaaS application where permission models evolve frequently. Application-layer validation enforces the permission structure.

7. **Match data inline on IC transactions** — rather than a separate intercompany_match table, match status, AI confidence, dispute details, and elimination journal references are stored in the `match_data` JSONB column on intercompany_transaction. This simplifies the most common query pattern (show me all IC transactions with their match status) to a single-table query.

8. **Acquisition details as JSONB** — IFRS 3 fair value allocations, contingent consideration structures, and goodwill calculations are stored as structured JSON on ownership_record. These complex, one-time data structures vary significantly per acquisition and are rarely queried in aggregate — a perfect fit for JSONB.

9. **AI metadata alongside business data** — AI confidence scores, reasoning text, and prediction outputs are stored in the same JSONB columns as business data (e.g., `match_data.ai_confidence` on IC transactions, `journal_metadata.ai_reasoning` on journals). This keeps AI-generated content co-located with the data it refers to, simplifying both the write path and the read path.

10. **Migration path to relational** — as JSONB fields stabilise (e.g., ESRS/CSRD fields become standardised by 2027), they can be promoted to typed relational columns via a simple migration: `ALTER TABLE legal_entity ADD COLUMN scope1_emissions NUMERIC; UPDATE legal_entity SET scope1_emissions = (entity_details->'esg_data'->>'scope1_emissions_tco2')::NUMERIC;`. The JSONB approach is explicitly designed as a bridge, not a permanent architecture.
