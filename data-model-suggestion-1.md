# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Financial Reporting & Consolidation · Created: 2026-05-12

## Philosophy

This model follows a strict third-normal-form (3NF) relational design where every domain concept — legal entity, account, journal entry, intercompany transaction, ownership record, close task — occupies its own dedicated table with foreign key relationships enforcing referential integrity at the database level. The design mirrors the dimensional structure used by mature EPM platforms like Oracle FCCS (Entity, Account, Scenario, Period, Currency, Movement, Consolidation dimensions) but maps those dimensions into relational tables rather than an OLAP cube.

The approach is grounded in the principle that financial consolidation data is inherently structured, well-defined by accounting standards (IFRS 10, ASC 810, IAS 21), and must satisfy stringent audit requirements. Every relationship is explicit, every constraint is enforced, and every query can be answered with standard SQL joins. The trade-off is a larger number of tables and more complex queries for cross-cutting operations, but this is offset by the guarantees of data integrity, straightforward indexing, and compatibility with every SQL tool and ORM in existence.

Real-world systems that use this approach include SAP Group Reporting (S/4HANA relational tables), CCH Tagetik's underlying SQL Server schema, and virtually every ERP general ledger. This is the most proven architecture for financial data.

**Best for:** Teams that prioritise data integrity, regulatory auditability, and compatibility with standard SQL tooling and BI platforms over schema flexibility.

**Trade-offs:**
- Pro: Maximum referential integrity — the database enforces business rules (e.g., every journal entry must reference a valid entity, account, and period)
- Pro: Standard SQL queries, compatible with every BI tool, ORM, and reporting framework
- Pro: Clear migration path — schema changes are explicit ALTER TABLE operations with audit trails
- Pro: Well-understood by finance and accounting teams familiar with ERP data models
- Con: High table count (~45-55 tables) increases join complexity for cross-cutting queries
- Con: Schema changes for new jurisdictions or GAAP variants require DDL migrations, not just data changes
- Con: Multi-GAAP support requires parallel ledger tables or scenario-based partitioning, adding complexity
- Con: Less flexible for rapidly evolving requirements (e.g., CSRD/ESRS fields that are still being standardised)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IFRS 10 — Consolidated Financial Statements | Entity hierarchy, ownership records, and NCI calculations follow IFRS 10 control model. Consolidation method (full, proportional, equity) stored per ownership record |
| IAS 21 — Foreign Exchange Rates | Currency translation rules table maps account types to translation methods (current, historical, average). CTA posted to dedicated equity account per IAS 21.39 |
| ASC 810 — US GAAP Consolidation | Parallel consolidation method field supports both IFRS 10 control model and ASC 810 VIE/voting interest model |
| ASC 830 — Foreign Currency Matters | US GAAP translation rules stored alongside IFRS rules, supporting dual-GAAP consolidation |
| IFRS 3 — Business Combinations | Acquisition records table captures fair value allocations, goodwill, and bargain purchase gains per IFRS 3 |
| XBRL / iXBRL | Account taxonomy mapping table links chart of accounts to XBRL taxonomy elements (US GAAP 2026, IFRS 2025) |
| ISO 4217 | All currency codes reference ISO 4217 standard |
| ISO 3166-1 alpha-2 | Jurisdiction codes for entities and statutory reporting use ISO 3166 |
| ISO 8601 | All date/timestamp fields use ISO 8601 format with timezone |
| OAuth 2.0 / OIDC | User and API authentication tables support OAuth 2.0 tokens and OIDC claims |
| SOX Section 404 | Immutable audit_log table with segregation of duties enforced via role-permission model |

---

## Core Reference Data

### Tenant & Organisation

```sql
-- Multi-tenant isolation: every table includes tenant_id
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard', -- 'standard', 'professional', 'enterprise'
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE currency (
    code            CHAR(3) PRIMARY KEY,  -- ISO 4217
    name            VARCHAR(100) NOT NULL,
    decimal_places  SMALLINT NOT NULL DEFAULT 2,
    is_active       BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE exchange_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    from_currency   CHAR(3) NOT NULL REFERENCES currency(code),
    to_currency     CHAR(3) NOT NULL REFERENCES currency(code),
    rate_type        VARCHAR(20) NOT NULL, -- 'spot', 'average', 'historical', 'closing'
    effective_date  DATE NOT NULL,
    rate            NUMERIC(20, 10) NOT NULL,
    source          VARCHAR(100), -- 'ECB', 'FED', 'manual'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, from_currency, to_currency, rate_type, effective_date)
);
CREATE INDEX idx_exchange_rate_lookup ON exchange_rate (tenant_id, from_currency, to_currency, rate_type, effective_date);
```

### Fiscal Calendar & Periods

```sql
CREATE TABLE fiscal_calendar (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(100) NOT NULL,
    fiscal_year_start_month SMALLINT NOT NULL DEFAULT 1, -- 1=Jan, 4=Apr, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE fiscal_period (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    calendar_id     UUID NOT NULL REFERENCES fiscal_calendar(id),
    fiscal_year     SMALLINT NOT NULL,
    period_number   SMALLINT NOT NULL, -- 1-12 for monthly, 1-4 for quarterly
    period_type     VARCHAR(20) NOT NULL, -- 'month', 'quarter', 'year', 'adjustment'
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    is_closed       BOOLEAN NOT NULL DEFAULT false,
    closed_at       TIMESTAMPTZ,
    closed_by       UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, calendar_id, fiscal_year, period_number, period_type)
);
CREATE INDEX idx_fiscal_period_lookup ON fiscal_period (tenant_id, calendar_id, fiscal_year, period_type);
```

---

## Entity Management

```sql
CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL, -- 'operating', 'holding', 'spv', 'joint_venture', 'associate', 'elimination'
    jurisdiction    CHAR(2) NOT NULL,      -- ISO 3166-1 alpha-2
    functional_currency CHAR(3) NOT NULL REFERENCES currency(code),
    local_gaap      VARCHAR(50),           -- 'IFRS', 'US_GAAP', 'HGB', 'J_GAAP', etc.
    is_active       BOOLEAN NOT NULL DEFAULT true,
    is_consolidating BOOLEAN NOT NULL DEFAULT false, -- true = parent that consolidates children
    calendar_id     UUID NOT NULL REFERENCES fiscal_calendar(id),
    lei             VARCHAR(20),           -- ISO 17442 Legal Entity Identifier
    tax_id          VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_legal_entity_tenant ON legal_entity (tenant_id, is_active);
CREATE INDEX idx_legal_entity_jurisdiction ON legal_entity (tenant_id, jurisdiction);

-- Entity hierarchy using adjacency list with hierarchy type
CREATE TABLE entity_hierarchy (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    hierarchy_type  VARCHAR(50) NOT NULL,  -- 'statutory', 'management', 'regional', 'segment'
    parent_entity_id UUID REFERENCES legal_entity(id),
    child_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    sort_order      INTEGER NOT NULL DEFAULT 0,
    effective_from  DATE NOT NULL,
    effective_to    DATE,                  -- NULL = currently active
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, hierarchy_type, child_entity_id, effective_from)
);
CREATE INDEX idx_entity_hierarchy_parent ON entity_hierarchy (tenant_id, hierarchy_type, parent_entity_id)
    WHERE effective_to IS NULL;
CREATE INDEX idx_entity_hierarchy_child ON entity_hierarchy (tenant_id, hierarchy_type, child_entity_id);

-- Ownership records for consolidation calculations
CREATE TABLE ownership_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    child_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    ownership_pct   NUMERIC(7, 4) NOT NULL, -- e.g., 51.0000 = 51%
    voting_pct      NUMERIC(7, 4),          -- for ASC 810 VIE model
    consolidation_method VARCHAR(30) NOT NULL, -- 'full', 'proportional', 'equity', 'cost', 'none'
    ifrs_control_basis  VARCHAR(50),        -- 'voting_majority', 'contractual', 'de_facto', 'potential_rights'
    asc810_model    VARCHAR(30),            -- 'voting_interest', 'variable_interest'
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    acquisition_date DATE,
    acquisition_cost NUMERIC(20, 4),
    acquisition_currency CHAR(3) REFERENCES currency(code),
    goodwill_amount NUMERIC(20, 4),
    nci_measurement VARCHAR(30),            -- 'fair_value', 'proportionate_share' (IFRS 3.19)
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
CREATE TABLE account_group (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(20) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    parent_group_id UUID REFERENCES account_group(id),
    statement_type  VARCHAR(30) NOT NULL, -- 'balance_sheet', 'income_statement', 'cash_flow', 'equity_changes'
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(30) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    account_group_id UUID NOT NULL REFERENCES account_group(id),
    account_type    VARCHAR(30) NOT NULL, -- 'asset', 'liability', 'equity', 'revenue', 'expense', 'statistical'
    normal_balance  CHAR(1) NOT NULL,     -- 'D' (debit) or 'C' (credit)
    is_intercompany BOOLEAN NOT NULL DEFAULT false,
    is_elimination  BOOLEAN NOT NULL DEFAULT false,
    translation_method VARCHAR(20) NOT NULL DEFAULT 'current', -- 'current', 'historical', 'average', 'none'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_account_type ON account (tenant_id, account_type, is_active);
CREATE INDEX idx_account_ic ON account (tenant_id, is_intercompany) WHERE is_intercompany = true;

-- Map local entity accounts to group chart of accounts
CREATE TABLE account_mapping (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    source_account_code VARCHAR(50) NOT NULL,
    target_account_id UUID NOT NULL REFERENCES account(id),
    mapping_rule    VARCHAR(50) NOT NULL DEFAULT 'direct', -- 'direct', 'split', 'aggregate', 'reclassify'
    split_pct       NUMERIC(7, 4),         -- if mapping_rule = 'split'
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, source_account_code, target_account_id, effective_from)
);

-- XBRL taxonomy mapping
CREATE TABLE xbrl_taxonomy_element (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    taxonomy        VARCHAR(30) NOT NULL,   -- 'US_GAAP_2026', 'IFRS_2025', 'ESRS_2025'
    element_name    VARCHAR(500) NOT NULL,  -- e.g., 'us-gaap:Assets'
    element_label   VARCHAR(500) NOT NULL,
    element_type    VARCHAR(100),
    period_type     VARCHAR(20),            -- 'instant', 'duration'
    balance_type    VARCHAR(10),            -- 'debit', 'credit'
    UNIQUE (taxonomy, element_name)
);

CREATE TABLE account_xbrl_mapping (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    xbrl_element_id UUID NOT NULL REFERENCES xbrl_taxonomy_element(id),
    gaap_framework  VARCHAR(30) NOT NULL,   -- 'IFRS', 'US_GAAP'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, account_id, xbrl_element_id, gaap_framework)
);
```

---

## Financial Data (Trial Balances & Journals)

```sql
-- Scenario dimension (Actual, Budget, Forecast, etc.)
CREATE TABLE scenario (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(30) NOT NULL,
    name            VARCHAR(100) NOT NULL,
    scenario_type   VARCHAR(30) NOT NULL, -- 'actual', 'budget', 'forecast', 'adjustment', 'what_if'
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

-- Trial balance data loaded from ERPs
CREATE TABLE trial_balance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),  -- entity functional currency
    opening_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    debit_activity  NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_activity NUMERIC(20, 4) NOT NULL DEFAULT 0,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    movement_type   VARCHAR(30) NOT NULL DEFAULT 'activity', -- 'opening', 'activity', 'closing', 'reclassification'
    data_source     VARCHAR(50),  -- 'erp_import', 'manual', 'journal', 'elimination'
    import_batch_id UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, scenario_id, account_id, currency_code, movement_type)
);
CREATE INDEX idx_trial_balance_entity_period ON trial_balance (tenant_id, entity_id, period_id, scenario_id);
CREATE INDEX idx_trial_balance_account ON trial_balance (tenant_id, account_id, period_id);

-- Journal entries (manual adjustments, eliminations, translations)
CREATE TABLE journal_header (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    journal_number  VARCHAR(50) NOT NULL,
    journal_type    VARCHAR(30) NOT NULL, -- 'manual', 'elimination', 'translation', 'nci', 'gaap_bridge', 'reclassification'
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    description     TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft', -- 'draft', 'submitted', 'approved', 'posted', 'reversed'
    is_auto_generated BOOLEAN NOT NULL DEFAULT false,
    auto_gen_source VARCHAR(50),  -- 'ic_elimination', 'currency_translation', 'nci_allocation', 'ai_suggestion'
    posted_at       TIMESTAMPTZ,
    posted_by       UUID,
    approved_at     TIMESTAMPTZ,
    approved_by     UUID,
    reversed_by_journal_id UUID REFERENCES journal_header(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, journal_number)
);
CREATE INDEX idx_journal_header_period ON journal_header (tenant_id, period_id, journal_type, status);

CREATE TABLE journal_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    journal_id      UUID NOT NULL REFERENCES journal_header(id) ON DELETE CASCADE,
    line_number     INTEGER NOT NULL,
    account_id      UUID NOT NULL REFERENCES account(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    partner_entity_id UUID REFERENCES legal_entity(id), -- for IC elimination lines
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    debit_amount    NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_amount   NUMERIC(20, 4) NOT NULL DEFAULT 0,
    description     TEXT,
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
    transaction_type VARCHAR(50) NOT NULL, -- 'sale', 'purchase', 'loan', 'dividend', 'management_fee', 'royalty', 'transfer_price'
    sending_account_id UUID NOT NULL REFERENCES account(id),
    receiving_account_id UUID NOT NULL REFERENCES account(id),
    sending_amount  NUMERIC(20, 4) NOT NULL,
    sending_currency CHAR(3) NOT NULL REFERENCES currency(code),
    receiving_amount NUMERIC(20, 4) NOT NULL,
    receiving_currency CHAR(3) NOT NULL REFERENCES currency(code),
    fx_difference   NUMERIC(20, 4),
    reference       VARCHAR(200),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ic_txn_entities ON intercompany_transaction (tenant_id, period_id, sending_entity_id, receiving_entity_id);

CREATE TABLE intercompany_match (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    sending_txn_id  UUID NOT NULL REFERENCES intercompany_transaction(id),
    receiving_txn_id UUID NOT NULL REFERENCES intercompany_transaction(id),
    match_status    VARCHAR(20) NOT NULL, -- 'matched', 'partial', 'disputed', 'unmatched'
    match_method    VARCHAR(30) NOT NULL, -- 'automatic', 'manual', 'ai_suggested'
    difference_amount NUMERIC(20, 4),
    difference_reason VARCHAR(50),        -- 'fx_timing', 'cutoff', 'pricing', 'quantity', 'missing'
    dispute_notes   TEXT,
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID,
    elimination_journal_id UUID REFERENCES journal_header(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ic_match_status ON intercompany_match (tenant_id, period_id, match_status);
```

---

## Currency Translation

```sql
CREATE TABLE translation_rule (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    gaap_framework  VARCHAR(30) NOT NULL,   -- 'IFRS', 'US_GAAP'
    account_type    VARCHAR(30) NOT NULL,    -- 'asset', 'liability', 'equity', 'revenue', 'expense'
    balance_type    VARCHAR(20) NOT NULL,    -- 'balance_sheet', 'income_statement'
    translation_method VARCHAR(20) NOT NULL, -- 'closing_rate', 'historical_rate', 'average_rate'
    cta_account_id  UUID REFERENCES account(id), -- where CTA differences are posted
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, gaap_framework, account_type, balance_type)
);

CREATE TABLE translated_balance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    source_currency CHAR(3) NOT NULL REFERENCES currency(code),
    target_currency CHAR(3) NOT NULL REFERENCES currency(code),
    source_amount   NUMERIC(20, 4) NOT NULL,
    exchange_rate_used NUMERIC(20, 10) NOT NULL,
    translated_amount NUMERIC(20, 4) NOT NULL,
    cta_amount      NUMERIC(20, 4) NOT NULL DEFAULT 0,
    translation_method VARCHAR(20) NOT NULL,
    translation_run_id UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, scenario_id, account_id, source_currency, target_currency)
);
CREATE INDEX idx_translated_balance_lookup ON translated_balance (tenant_id, entity_id, period_id, target_currency);
```

---

## Consolidated Output

```sql
CREATE TABLE consolidation_run (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    hierarchy_type  VARCHAR(50) NOT NULL,
    top_entity_id   UUID NOT NULL REFERENCES legal_entity(id),
    reporting_currency CHAR(3) NOT NULL REFERENCES currency(code),
    gaap_framework  VARCHAR(30) NOT NULL,   -- 'IFRS', 'US_GAAP'
    status          VARCHAR(20) NOT NULL DEFAULT 'running', -- 'running', 'completed', 'failed', 'superseded'
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    started_by      UUID,
    entity_count    INTEGER,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_consol_run_period ON consolidation_run (tenant_id, period_id, scenario_id, status);

CREATE TABLE consolidated_balance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    consolidation_run_id UUID NOT NULL REFERENCES consolidation_run(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id), -- the consolidating parent
    account_id      UUID NOT NULL REFERENCES account(id),
    currency_code   CHAR(3) NOT NULL REFERENCES currency(code),
    -- Consolidation dimension breakdown (mirrors Oracle FCCS approach)
    component       VARCHAR(30) NOT NULL, -- 'entity_input', 'translated', 'proportional_share', 'elimination', 'nci', 'consolidated'
    opening_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    activity        NUMERIC(20, 4) NOT NULL DEFAULT 0,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, consolidation_run_id, entity_id, account_id, currency_code, component)
);
CREATE INDEX idx_consol_balance_entity ON consolidated_balance (tenant_id, consolidation_run_id, entity_id, component);
```

---

## Close Management

```sql
CREATE TABLE close_checklist_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE close_task_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    checklist_id    UUID NOT NULL REFERENCES close_checklist_template(id),
    task_name       VARCHAR(255) NOT NULL,
    task_type       VARCHAR(50) NOT NULL, -- 'data_load', 'reconciliation', 'ic_matching', 'journal_posting', 'review', 'approval', 'consolidation_run'
    sort_order      INTEGER NOT NULL,
    entity_scope    VARCHAR(30) NOT NULL DEFAULT 'all', -- 'all', 'leaf', 'parent', 'specific'
    depends_on_task_id UUID REFERENCES close_task_template(id),
    default_owner_role VARCHAR(50),
    sla_hours       INTEGER,
    instructions    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE close_period_instance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    checklist_id    UUID NOT NULL REFERENCES close_checklist_template(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'not_started', -- 'not_started', 'in_progress', 'review', 'closed'
    target_close_date DATE,
    actual_close_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, period_id)
);

CREATE TABLE close_task_instance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    close_period_id UUID NOT NULL REFERENCES close_period_instance(id),
    task_template_id UUID NOT NULL REFERENCES close_task_template(id),
    entity_id       UUID REFERENCES legal_entity(id),
    assigned_to     UUID,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending', 'in_progress', 'completed', 'skipped', 'blocked'
    due_at          TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    completed_by    UUID,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_close_task_status ON close_task_instance (tenant_id, close_period_id, status);
CREATE INDEX idx_close_task_entity ON close_task_instance (tenant_id, entity_id, status);
```

---

## Account Reconciliation

```sql
CREATE TABLE reconciliation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    gl_balance      NUMERIC(20, 4) NOT NULL,
    subledger_balance NUMERIC(20, 4),
    difference      NUMERIC(20, 4),
    status          VARCHAR(20) NOT NULL DEFAULT 'open', -- 'open', 'in_progress', 'reconciled', 'exception'
    reconciled_by   UUID,
    reconciled_at   TIMESTAMPTZ,
    reviewer        UUID,
    reviewed_at     TIMESTAMPTZ,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, account_id)
);
CREATE INDEX idx_reconciliation_status ON reconciliation (tenant_id, period_id, status);

CREATE TABLE reconciliation_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    reconciliation_id UUID NOT NULL REFERENCES reconciliation(id),
    item_type       VARCHAR(30) NOT NULL, -- 'timing_difference', 'permanent_difference', 'error', 'outstanding_check', 'deposit_in_transit'
    description     TEXT NOT NULL,
    amount          NUMERIC(20, 4) NOT NULL,
    expected_clear_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Users, Roles & Audit

```sql
CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    identity_provider VARCHAR(50), -- 'local', 'entra_id', 'okta', 'google'
    external_id     VARCHAR(255),  -- OIDC subject claim
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(100) NOT NULL, -- 'admin', 'group_controller', 'entity_controller', 'preparer', 'reviewer', 'auditor_readonly'
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE permission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE, -- 'journal.post', 'consolidation.run', 'period.close', etc.
    description     TEXT NOT NULL
);

CREATE TABLE role_permission (
    role_id         UUID NOT NULL REFERENCES role(id),
    permission_id   UUID NOT NULL REFERENCES permission(id),
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES app_user(id),
    role_id         UUID NOT NULL REFERENCES role(id),
    entity_scope    UUID REFERENCES legal_entity(id), -- NULL = all entities
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES app_user(id),
    PRIMARY KEY (user_id, role_id, entity_scope)
);

-- Immutable audit log (SOX Section 404 compliance)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL, -- 'journal.posted', 'period.closed', 'ownership.changed', etc.
    resource_type   VARCHAR(100) NOT NULL, -- 'journal_header', 'trial_balance', 'ownership_record', etc.
    resource_id     UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Partition by month for performance
-- CREATE TABLE audit_log PARTITION BY RANGE (created_at);
CREATE INDEX idx_audit_log_resource ON audit_log (tenant_id, resource_type, resource_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (tenant_id, user_id, created_at);
CREATE INDEX idx_audit_log_action ON audit_log (tenant_id, action, created_at);
```

---

## Multi-GAAP Bridge (Parallel Ledger)

```sql
CREATE TABLE gaap_adjustment_type (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    source_gaap     VARCHAR(30) NOT NULL,  -- 'US_GAAP'
    target_gaap     VARCHAR(30) NOT NULL,  -- 'IFRS'
    category        VARCHAR(50) NOT NULL,  -- 'revenue_recognition', 'lease_accounting', 'pension', 'stock_comp', 'tax', 'goodwill'
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE gaap_bridge_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    adjustment_type_id UUID NOT NULL REFERENCES gaap_adjustment_type(id),
    journal_id      UUID REFERENCES journal_header(id),
    source_amount   NUMERIC(20, 4) NOT NULL,
    adjustment_amount NUMERIC(20, 4) NOT NULL,
    target_amount   NUMERIC(20, 4) NOT NULL,
    rationale       TEXT,
    ai_generated    BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gaap_bridge_entity ON gaap_bridge_entry (tenant_id, entity_id, period_id);
```

---

## ERP Data Integration

```sql
CREATE TABLE erp_connection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    erp_type        VARCHAR(50) NOT NULL,  -- 'netsuite', 'sap', 'quickbooks', 'dynamics', 'workday', 'xero'
    connection_name VARCHAR(255) NOT NULL,
    auth_method     VARCHAR(30) NOT NULL,  -- 'oauth2', 'api_key', 'basic', 'sftp'
    credentials_vault_ref VARCHAR(255),    -- reference to secrets manager
    base_url        VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE data_import_batch (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    connection_id   UUID REFERENCES erp_connection(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    import_type     VARCHAR(30) NOT NULL,  -- 'trial_balance', 'journal', 'intercompany', 'subledger'
    status          VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending', 'processing', 'completed', 'failed', 'validated'
    total_rows      INTEGER,
    imported_rows   INTEGER,
    error_rows      INTEGER,
    validation_errors JSONB,
    file_reference  VARCHAR(500),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    imported_by     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_import_batch_entity ON data_import_batch (tenant_id, entity_id, period_id, status);
```

---

## Row-Level Security Policies

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE legal_entity ENABLE ROW LEVEL SECURITY;
ALTER TABLE trial_balance ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_header ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_line ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;
-- ... (repeat for all tenant-scoped tables)

-- Example RLS policy
CREATE POLICY tenant_isolation ON legal_entity
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY tenant_isolation ON trial_balance
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY tenant_isolation ON journal_header
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY tenant_isolation ON audit_log
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

---

## Example Queries

### Recursive entity hierarchy traversal

```sql
-- Get full statutory hierarchy below a given parent
WITH RECURSIVE entity_tree AS (
    SELECT
        eh.child_entity_id,
        eh.parent_entity_id,
        le.name,
        le.code,
        1 AS depth,
        ARRAY[le.code] AS path
    FROM entity_hierarchy eh
    JOIN legal_entity le ON le.id = eh.child_entity_id
    WHERE eh.parent_entity_id = :top_entity_id
      AND eh.hierarchy_type = 'statutory'
      AND eh.effective_to IS NULL
      AND eh.tenant_id = :tenant_id

    UNION ALL

    SELECT
        eh.child_entity_id,
        eh.parent_entity_id,
        le.name,
        le.code,
        et.depth + 1,
        et.path || le.code
    FROM entity_hierarchy eh
    JOIN legal_entity le ON le.id = eh.child_entity_id
    JOIN entity_tree et ON et.child_entity_id = eh.parent_entity_id
    WHERE eh.hierarchy_type = 'statutory'
      AND eh.effective_to IS NULL
      AND eh.tenant_id = :tenant_id
)
SELECT * FROM entity_tree ORDER BY path;
```

### Consolidated trial balance for a period

```sql
SELECT
    a.code AS account_code,
    a.name AS account_name,
    ag.name AS account_group,
    SUM(cb.closing_balance) AS consolidated_balance
FROM consolidated_balance cb
JOIN account a ON a.id = cb.account_id
JOIN account_group ag ON ag.id = a.account_group_id
WHERE cb.consolidation_run_id = :run_id
  AND cb.component = 'consolidated'
  AND cb.tenant_id = :tenant_id
GROUP BY a.code, a.name, ag.name, ag.sort_order
ORDER BY ag.sort_order, a.code;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Reference Data | 3 | tenant, currency, exchange_rate |
| Fiscal Calendar | 2 | fiscal_calendar, fiscal_period |
| Entity Management | 3 | legal_entity, entity_hierarchy, ownership_record |
| Chart of Accounts | 5 | account_group, account, account_mapping, xbrl_taxonomy_element, account_xbrl_mapping |
| Scenarios & Trial Balances | 2 | scenario, trial_balance |
| Journal Entries | 2 | journal_header, journal_line |
| Intercompany | 2 | intercompany_transaction, intercompany_match |
| Currency Translation | 2 | translation_rule, translated_balance |
| Consolidation Output | 2 | consolidation_run, consolidated_balance |
| Close Management | 4 | close_checklist_template, close_task_template, close_period_instance, close_task_instance |
| Account Reconciliation | 2 | reconciliation, reconciliation_item |
| Users & Audit | 5 | app_user, role, permission, role_permission, user_role |
| Audit Log | 1 | audit_log (partitioned) |
| Multi-GAAP Bridge | 2 | gaap_adjustment_type, gaap_bridge_entry |
| ERP Integration | 2 | erp_connection, data_import_batch |
| **Total** | **37** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed data generation from multiple ERPs and prevents ID collisions in multi-tenant environments. Slight storage overhead (~16 bytes vs. 4-8 bytes for integers) is acceptable for a financial system where row counts are moderate (millions, not billions).

2. **Tenant-scoped with PostgreSQL RLS** — every table carries `tenant_id` and RLS policies enforce isolation at the database layer, not just the application layer. This is critical for SOX compliance and prevents cross-tenant data leakage even if application code has bugs.

3. **Adjacency list for entity hierarchies** — chosen over ltree or nested sets because ownership structures change (acquisitions, disposals) and adjacency lists handle mid-period structural changes gracefully. Multiple hierarchy types (statutory, management, regional) supported via `hierarchy_type` discriminator. Recursive CTEs provide the traversal capability.

4. **Temporal ownership records** — `effective_from` / `effective_to` on ownership_record and entity_hierarchy enables point-in-time consolidation ("what was the group structure on 31 Dec 2025?") which is essential for restating prior periods and handling step acquisitions per IFRS 3.

5. **Consolidation dimension as a column** — the `component` field on consolidated_balance (entity_input, translated, proportional_share, elimination, nci, consolidated) mirrors the Oracle FCCS consolidation dimension approach, allowing drill-down from final consolidated figures to their constituent parts.

6. **Separate journal_header and journal_line tables** — standard double-entry accounting pattern. Every journal must balance (sum of debits = sum of credits), enforced at the application layer. Journal types distinguish manual adjustments from system-generated entries (IC eliminations, currency translation, NCI allocation).

7. **Immutable audit_log** — no UPDATE or DELETE permissions granted on this table. INSERT-only with partition-by-month for performance. Captures old_values/new_values as JSONB for full reconstruction capability, satisfying SOX Section 404 requirements.

8. **XBRL taxonomy as reference data** — pre-loaded taxonomy elements for US GAAP 2026, IFRS 2025, and ESRS 2025. Account-to-XBRL mappings enable automated iXBRL tagging of consolidated financial statements without manual element selection.

9. **Exchange rate types** — four rate types (spot, average, historical, closing) per currency pair per date, enabling IAS 21-compliant translation where different account types use different rates in the same period.

10. **Multi-GAAP bridge as first-class tables** — rather than treating GAAP adjustments as generic journals, dedicated gaap_adjustment_type and gaap_bridge_entry tables structure the IFRS-to-GAAP bridge with categorised adjustment types, enabling AI to propose bridge entries with per-category rationale.
