# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Financial Reporting & Consolidation · Created: 2026-05-12

## Philosophy

This model treats every state change in the consolidation system as an immutable event appended to an event store. The current state of any entity, trial balance, ownership record, or consolidation is derived by replaying the relevant event stream — there are no mutable "current state" tables at the write layer. Read-optimised materialised views (projections) are maintained asynchronously for query performance, implementing the CQRS (Command Query Responsibility Segregation) pattern.

The approach is rooted in the observation that financial consolidation is fundamentally a series of temporal, auditable state transitions: an entity is acquired, a trial balance is loaded, an intercompany transaction is matched, a journal is posted, a period is closed. Every one of these transitions must be traceable, explainable, and reversible. Traditional relational designs bolt on audit logging as an afterthought; an event-sourced design makes the audit trail the primary data structure, with current-state views derived from it.

This architecture is used in production by major financial systems including modern banking cores (Thought Machine Vault, Mambu), payment processors (Stripe's ledger), and trading platforms. The immutable event log provides cryptographic-grade auditability, natural support for temporal queries ("what was the consolidated balance sheet as of the data we had on 15 January?"), and enables AI/ML analytics on the full history of changes without separate ETL.

**Best for:** Organisations where regulatory audit trails are paramount (SOX, BCBS 239), where temporal queries are frequent (restatements, prior-period adjustments), and where AI-powered anomaly detection benefits from access to the full event history.

**Trade-offs:**
- Pro: Complete, immutable audit trail is the system — not a bolt-on. SOX and BCBS 239 compliance is inherent
- Pro: Temporal queries are trivial — replay events up to any point in time to reconstruct state
- Pro: AI/ML can analyse the full event stream for anomaly detection, pattern recognition, and predictive close timing
- Pro: Events are naturally idempotent and support event replay for debugging, data recovery, and migration
- Pro: Schema evolution is simpler — new event types can be added without altering existing data
- Con: Higher storage requirements — events accumulate indefinitely (mitigated by snapshots)
- Con: Read queries require materialised views / projections, adding architectural complexity
- Con: Eventual consistency between event store and read models requires careful handling
- Con: Debugging requires understanding event replay, which is unfamiliar to many finance-oriented developers
- Con: Complex queries across multiple aggregates (e.g., "show me all IC mismatches across all entities") require carefully designed projections
- Con: Snapshot management and projection rebuilds add operational overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IFRS 10 — Consolidated Financial Statements | Ownership changes modelled as OwnershipChanged events; consolidation method derived from replaying ownership event stream |
| IAS 21 — Foreign Exchange Rates | Translation events capture the rate used, source amount, and translated amount as immutable facts |
| ASC 810 — US GAAP Consolidation | VIE/voting interest determination events stored separately from IFRS control events, enabling parallel GAAP replay |
| IFRS 3 — Business Combinations | Acquisition events capture fair value allocations, goodwill, and NCI measurement as immutable records |
| SOX Section 404 | The event store IS the audit trail — every state change is an immutable, timestamped, user-attributed event |
| BCBS 239 | Full data lineage from source ERP event to consolidated output event, with every transformation step recorded |
| ISO 4217 | Currency codes in all monetary event payloads |
| ISO 3166-1 | Jurisdiction codes in entity lifecycle events |
| ISO 8601 | All event timestamps use ISO 8601 with timezone |

---

## Event Store Foundation

```sql
-- The single source of truth: immutable, append-only event store
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    aggregate_type  VARCHAR(100) NOT NULL,   -- 'LegalEntity', 'TrialBalance', 'JournalEntry', 'Ownership', 'ConsolidationRun', 'CloseProcess', 'IntercompanyMatch'
    aggregate_id    UUID NOT NULL,           -- the entity/aggregate this event belongs to
    event_type      VARCHAR(200) NOT NULL,   -- 'EntityCreated', 'TrialBalanceLoaded', 'JournalPosted', 'ICMatchConfirmed', etc.
    event_version   INTEGER NOT NULL,        -- monotonically increasing per aggregate
    event_data      JSONB NOT NULL,          -- the event payload
    metadata        JSONB NOT NULL DEFAULT '{}', -- correlation_id, causation_id, user_agent, ip_address
    user_id         UUID,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when the event happened in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when the event was stored (wall clock)
    UNIQUE (tenant_id, aggregate_type, aggregate_id, event_version)
);

-- Partitioned by month for storage management
-- In production: CREATE TABLE event_store (...) PARTITION BY RANGE (recorded_at);

-- Primary query pattern: replay events for a single aggregate
CREATE INDEX idx_event_aggregate ON event_store (tenant_id, aggregate_type, aggregate_id, event_version);

-- Secondary: query by event type (for projections that subscribe to specific event types)
CREATE INDEX idx_event_type ON event_store (tenant_id, event_type, recorded_at);

-- Tertiary: query by time range (for temporal queries and analytics)
CREATE INDEX idx_event_time ON event_store (tenant_id, recorded_at);

-- Snapshots to avoid replaying thousands of events for long-lived aggregates
CREATE TABLE event_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    UUID NOT NULL,
    snapshot_version INTEGER NOT NULL,       -- the event_version this snapshot is current through
    snapshot_data   JSONB NOT NULL,          -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, aggregate_type, aggregate_id, snapshot_version)
);

-- IMPORTANT: No UPDATE or DELETE permissions on event_store
-- REVOKE UPDATE, DELETE ON event_store FROM app_role;
-- REVOKE UPDATE, DELETE ON event_snapshot FROM app_role;
```

---

## Event Type Catalogue

The following event types define the vocabulary of the system. Each event type has a defined JSON schema for its `event_data` payload.

### Entity Lifecycle Events

```jsonc
// EntityCreated
{
    "code": "US-SUB-001",
    "name": "Acme US Operations Inc.",
    "entity_type": "operating",
    "jurisdiction": "US",
    "functional_currency": "USD",
    "local_gaap": "US_GAAP",
    "lei": "549300EXAMPLE000001"
}

// EntityDeactivated
{
    "reason": "disposed",
    "disposal_date": "2026-06-30",
    "disposal_method": "sale_to_third_party"
}

// EntityHierarchyChanged
{
    "hierarchy_type": "statutory",
    "new_parent_entity_id": "...",
    "previous_parent_entity_id": "...",
    "effective_from": "2026-01-01"
}
```

### Ownership Events

```jsonc
// OwnershipAcquired
{
    "parent_entity_id": "...",
    "child_entity_id": "...",
    "ownership_pct": 75.0000,
    "voting_pct": 75.0000,
    "consolidation_method": "full",
    "ifrs_control_basis": "voting_majority",
    "asc810_model": "voting_interest",
    "acquisition_date": "2026-01-15",
    "acquisition_cost": 5000000.00,
    "acquisition_currency": "USD",
    "goodwill_amount": 1200000.00,
    "nci_measurement": "proportionate_share",
    "fair_value_allocations": {
        "intangible_assets": 800000.00,
        "property_plant_equipment": 1500000.00,
        "deferred_tax_liability": -300000.00
    }
}

// OwnershipPercentageChanged (step acquisition)
{
    "parent_entity_id": "...",
    "child_entity_id": "...",
    "previous_pct": 75.0000,
    "new_pct": 90.0000,
    "effective_date": "2026-07-01",
    "additional_cost": 2000000.00,
    "equity_adjustment": -150000.00
}

// OwnershipDisposed
{
    "parent_entity_id": "...",
    "child_entity_id": "...",
    "disposal_pct": 90.0000,
    "disposal_date": "2026-12-31",
    "proceeds": 8000000.00,
    "gain_or_loss": 1500000.00
}
```

### Financial Data Events

```jsonc
// TrialBalanceLoaded
{
    "entity_id": "...",
    "period_id": "...",
    "scenario": "actual",
    "source": "netsuite_sync",
    "import_batch_id": "...",
    "currency": "USD",
    "line_count": 247,
    "total_debits": 15234567.89,
    "total_credits": 15234567.89,
    "lines": [
        {
            "account_code": "1100",
            "opening_balance": 500000.00,
            "debit_activity": 150000.00,
            "credit_activity": 75000.00,
            "closing_balance": 575000.00
        }
        // ... additional lines
    ]
}

// JournalCreated
{
    "journal_number": "JE-2026-001234",
    "journal_type": "manual",
    "entity_id": "...",
    "period_id": "...",
    "scenario": "actual",
    "description": "Accrue Q1 bonus provision",
    "lines": [
        {"account_code": "6200", "debit": 150000.00, "credit": 0, "description": "Bonus expense"},
        {"account_code": "2300", "debit": 0, "credit": 150000.00, "description": "Bonus accrual"}
    ]
}

// JournalApproved
{
    "journal_number": "JE-2026-001234",
    "approved_by": "...",
    "approval_notes": "Reviewed against HR bonus schedule"
}

// JournalPosted
{
    "journal_number": "JE-2026-001234",
    "posted_by": "...",
    "affected_accounts": ["6200", "2300"]
}

// JournalReversed
{
    "original_journal_number": "JE-2026-001234",
    "reversal_journal_number": "JE-2026-001235",
    "reason": "Duplicate entry identified in reconciliation"
}
```

### Intercompany Events

```jsonc
// ICTransactionReported
{
    "sending_entity_id": "...",
    "receiving_entity_id": "...",
    "transaction_type": "management_fee",
    "sending_account": "4100",
    "receiving_account": "6500",
    "sending_amount": 100000.00,
    "sending_currency": "USD",
    "receiving_amount": 92500.00,
    "receiving_currency": "EUR",
    "reference": "MF-2026-Q1-001"
}

// ICMatchProposed (by AI or rule engine)
{
    "sending_txn_id": "...",
    "receiving_txn_id": "...",
    "match_method": "ai_suggested",
    "confidence_score": 0.94,
    "difference_amount": 125.50,
    "difference_reason": "fx_timing"
}

// ICMatchConfirmed
{
    "match_id": "...",
    "confirmed_by": "...",
    "elimination_journal_id": "..."
}

// ICMatchDisputed
{
    "match_id": "...",
    "disputed_by": "...",
    "dispute_reason": "pricing_disagreement",
    "notes": "Transfer price does not match latest intercompany agreement"
}
```

### Consolidation Events

```jsonc
// ConsolidationRunStarted
{
    "period_id": "...",
    "scenario": "actual",
    "hierarchy_type": "statutory",
    "top_entity_id": "...",
    "reporting_currency": "USD",
    "gaap_framework": "IFRS",
    "entity_count": 45
}

// CurrencyTranslationCompleted
{
    "entity_id": "...",
    "source_currency": "EUR",
    "target_currency": "USD",
    "closing_rate": 1.0850,
    "average_rate": 1.0725,
    "cta_amount": -34567.89,
    "translated_accounts": 180
}

// EliminationsPosted
{
    "consolidating_entity_id": "...",
    "elimination_journal_ids": ["...", "..."],
    "eliminated_ic_pairs": 23,
    "total_eliminated_amount": 5678901.23
}

// NCIAllocated
{
    "entity_id": "...",
    "nci_pct": 25.0000,
    "nci_profit_allocation": 125000.00,
    "nci_equity_allocation": 2500000.00
}

// ConsolidationRunCompleted
{
    "run_id": "...",
    "duration_seconds": 47,
    "entities_processed": 45,
    "total_assets": 123456789.00,
    "total_liabilities": 78901234.00,
    "total_equity": 44555555.00,
    "net_income": 12345678.00
}
```

### Close Process Events

```jsonc
// CloseProcessStarted
{
    "period_id": "...",
    "target_close_date": "2026-02-15",
    "task_count": 127,
    "entity_count": 45
}

// CloseTaskAssigned
{
    "task_id": "...",
    "task_name": "Post accruals",
    "entity_id": "...",
    "assigned_to": "...",
    "due_at": "2026-02-10T17:00:00Z"
}

// CloseTaskCompleted
{
    "task_id": "...",
    "completed_by": "...",
    "duration_hours": 2.5,
    "notes": "All accruals posted and reconciled"
}

// PeriodClosed
{
    "period_id": "...",
    "closed_by": "...",
    "final_consolidation_run_id": "...",
    "close_cycle_days": 12
}
```

---

## Read Model Projections (Materialised Views)

These tables are derived from the event store and rebuilt by projection handlers. They are the query layer of the CQRS pattern. They can be dropped and rebuilt from events at any time.

### Current State Projections

```sql
-- Projection: current state of all legal entities
CREATE TABLE proj_legal_entity (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    jurisdiction    CHAR(2) NOT NULL,
    functional_currency CHAR(3) NOT NULL,
    local_gaap      VARCHAR(50),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    lei             VARCHAR(20),
    last_event_version INTEGER NOT NULL,
    last_updated_at TIMESTAMPTZ NOT NULL,
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_proj_entity_tenant ON proj_legal_entity (tenant_id, is_active);

-- Projection: current entity hierarchy
CREATE TABLE proj_entity_hierarchy (
    tenant_id       UUID NOT NULL,
    hierarchy_type  VARCHAR(50) NOT NULL,
    child_entity_id UUID NOT NULL,
    parent_entity_id UUID,
    depth           INTEGER NOT NULL,
    path            TEXT NOT NULL,          -- materialised path: 'ROOT/HOLDCO/SUB1/SUB1A'
    effective_from  DATE NOT NULL,
    PRIMARY KEY (tenant_id, hierarchy_type, child_entity_id)
);
CREATE INDEX idx_proj_hier_parent ON proj_entity_hierarchy (tenant_id, hierarchy_type, parent_entity_id);
CREATE INDEX idx_proj_hier_path ON proj_entity_hierarchy (tenant_id, hierarchy_type, path);

-- Projection: current ownership state
CREATE TABLE proj_ownership (
    tenant_id       UUID NOT NULL,
    parent_entity_id UUID NOT NULL,
    child_entity_id UUID NOT NULL,
    ownership_pct   NUMERIC(7, 4) NOT NULL,
    voting_pct      NUMERIC(7, 4),
    consolidation_method VARCHAR(30) NOT NULL,
    effective_from  DATE NOT NULL,
    PRIMARY KEY (tenant_id, parent_entity_id, child_entity_id)
);

-- Projection: current trial balance state (materialised from TB load + journal events)
CREATE TABLE proj_trial_balance (
    tenant_id       UUID NOT NULL,
    entity_id       UUID NOT NULL,
    period_id       UUID NOT NULL,
    scenario        VARCHAR(30) NOT NULL,
    account_code    VARCHAR(30) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    opening_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    debit_activity  NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_activity NUMERIC(20, 4) NOT NULL DEFAULT 0,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    last_event_id   UUID NOT NULL,
    last_updated_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, entity_id, period_id, scenario, account_code, currency_code)
);
CREATE INDEX idx_proj_tb_period ON proj_trial_balance (tenant_id, period_id, scenario);

-- Projection: consolidated balances (latest run)
CREATE TABLE proj_consolidated_balance (
    tenant_id       UUID NOT NULL,
    consolidation_run_id UUID NOT NULL,
    entity_id       UUID NOT NULL,
    account_code    VARCHAR(30) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    component       VARCHAR(30) NOT NULL,
    closing_balance NUMERIC(20, 4) NOT NULL DEFAULT 0,
    PRIMARY KEY (tenant_id, consolidation_run_id, entity_id, account_code, currency_code, component)
);

-- Projection: intercompany match status
CREATE TABLE proj_ic_match_status (
    tenant_id       UUID NOT NULL,
    period_id       UUID NOT NULL,
    sending_entity_id UUID NOT NULL,
    receiving_entity_id UUID NOT NULL,
    match_status    VARCHAR(20) NOT NULL,
    total_amount    NUMERIC(20, 4) NOT NULL,
    difference_amount NUMERIC(20, 4),
    match_count     INTEGER NOT NULL DEFAULT 0,
    last_updated_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, period_id, sending_entity_id, receiving_entity_id)
);

-- Projection: close process dashboard
CREATE TABLE proj_close_dashboard (
    tenant_id       UUID NOT NULL,
    period_id       UUID NOT NULL,
    total_tasks     INTEGER NOT NULL DEFAULT 0,
    completed_tasks INTEGER NOT NULL DEFAULT 0,
    overdue_tasks   INTEGER NOT NULL DEFAULT 0,
    blocked_tasks   INTEGER NOT NULL DEFAULT 0,
    pct_complete    NUMERIC(5, 2) NOT NULL DEFAULT 0,
    status          VARCHAR(20) NOT NULL DEFAULT 'not_started',
    target_close_date DATE,
    last_updated_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, period_id)
);
```

---

## Reference Data (Non-Event-Sourced)

Some data is truly static reference data and does not benefit from event sourcing.

```sql
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE currency (
    code            CHAR(3) PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    decimal_places  SMALLINT NOT NULL DEFAULT 2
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

CREATE TABLE xbrl_taxonomy_element (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    taxonomy        VARCHAR(30) NOT NULL,
    element_name    VARCHAR(500) NOT NULL,
    element_label   VARCHAR(500) NOT NULL,
    period_type     VARCHAR(20),
    balance_type    VARCHAR(10),
    UNIQUE (taxonomy, element_name)
);

-- User management (referenced by events but not event-sourced itself)
CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);
```

---

## Event Processing Infrastructure

```sql
-- Subscription tracking: which projections have processed which events
CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) NOT NULL,
    tenant_id       UUID NOT NULL,
    last_event_id   UUID NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    events_processed BIGINT NOT NULL DEFAULT 0,
    last_checkpoint_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (projection_name, tenant_id)
);

-- Dead letter queue for failed event processing
CREATE TABLE event_dead_letter (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL,
    projection_name VARCHAR(100) NOT NULL,
    error_message   TEXT NOT NULL,
    error_detail    TEXT,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    max_retries     INTEGER NOT NULL DEFAULT 3,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_retry_at   TIMESTAMPTZ
);
```

---

## Example Queries

### Temporal query: reconstruct state at a point in time

```sql
-- What was the ownership structure on 31 December 2025?
-- Replay all Ownership* events up to that date
SELECT
    event_data->>'parent_entity_id' AS parent,
    event_data->>'child_entity_id' AS child,
    event_data->>'ownership_pct' AS pct,
    event_data->>'consolidation_method' AS method
FROM event_store
WHERE tenant_id = :tenant_id
  AND aggregate_type = 'Ownership'
  AND event_type IN ('OwnershipAcquired', 'OwnershipPercentageChanged')
  AND occurred_at <= '2025-12-31T23:59:59Z'
  -- Take the latest event per parent-child pair
  AND event_version = (
      SELECT MAX(es2.event_version)
      FROM event_store es2
      WHERE es2.tenant_id = event_store.tenant_id
        AND es2.aggregate_type = event_store.aggregate_type
        AND es2.aggregate_id = event_store.aggregate_id
        AND es2.occurred_at <= '2025-12-31T23:59:59Z'
  )
ORDER BY parent, child;
```

### Anomaly detection: find unusual journal posting patterns

```sql
-- Find entities with unusually high journal activity in a period
-- (feeds into AI anomaly detection model)
SELECT
    event_data->>'entity_id' AS entity_id,
    COUNT(*) AS journal_count,
    SUM((event_data->>'total_debits')::NUMERIC) AS total_debits,
    DATE_TRUNC('day', occurred_at) AS posting_day
FROM event_store
WHERE tenant_id = :tenant_id
  AND event_type = 'JournalPosted'
  AND occurred_at BETWEEN :period_start AND :period_end
GROUP BY event_data->>'entity_id', DATE_TRUNC('day', occurred_at)
HAVING COUNT(*) > (
    -- More than 2 standard deviations above the mean for this entity
    SELECT AVG(cnt) + 2 * STDDEV(cnt)
    FROM (
        SELECT COUNT(*) AS cnt
        FROM event_store
        WHERE tenant_id = :tenant_id
          AND event_type = 'JournalPosted'
          AND occurred_at BETWEEN :period_start - INTERVAL '12 months' AND :period_end
        GROUP BY event_data->>'entity_id', DATE_TRUNC('day', occurred_at)
    ) historical
)
ORDER BY journal_count DESC;
```

### Full event audit trail for a specific journal

```sql
-- Complete lifecycle of a journal entry
SELECT
    event_type,
    event_version,
    user_id,
    occurred_at,
    event_data
FROM event_store
WHERE tenant_id = :tenant_id
  AND aggregate_type = 'JournalEntry'
  AND aggregate_id = :journal_aggregate_id
ORDER BY event_version;
-- Returns: JournalCreated -> JournalApproved -> JournalPosted (or JournalReversed)
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (write side) | 2 | event_store (partitioned), event_snapshot |
| Event Infrastructure | 2 | projection_checkpoint, event_dead_letter |
| Reference Data | 5 | tenant, currency, exchange_rate, xbrl_taxonomy_element, app_user |
| Projections — Entity | 3 | proj_legal_entity, proj_entity_hierarchy, proj_ownership |
| Projections — Financial | 2 | proj_trial_balance, proj_consolidated_balance |
| Projections — IC & Close | 2 | proj_ic_match_status, proj_close_dashboard |
| **Total** | **16** | Plus additional projections as query needs evolve |

---

## Key Design Decisions

1. **Single event_store table** — all domain events across all aggregate types live in one table, partitioned by `recorded_at`. This simplifies infrastructure (one table to back up, replicate, and monitor) and enables cross-aggregate temporal queries. The `aggregate_type` + `aggregate_id` composite provides per-aggregate event streams.

2. **JSONB event payloads** — event data is stored as JSONB rather than typed columns. This allows new event types to be added without schema migrations. JSONB GIN indexes enable efficient queries on event payload fields when needed for analytics.

3. **Bi-temporal timestamps** — `occurred_at` (when it happened in the real world) vs. `recorded_at` (when the system stored it). This distinction is critical for financial systems where backdated corrections are common: "we learned on 15 January that a December transaction was incorrect."

4. **Snapshots for performance** — long-lived aggregates (an entity that has been in the group for 10 years accumulates thousands of events) use periodic snapshots. Replay starts from the latest snapshot rather than from the beginning.

5. **Projections are disposable** — every `proj_*` table can be dropped and rebuilt by replaying events from the event store. This means schema changes to read models are zero-risk: drop the old projection, deploy the new one, rebuild from events. No data migration needed.

6. **Reference data is NOT event-sourced** — currencies, exchange rates, and XBRL taxonomy elements are static reference data that changes infrequently and doesn't benefit from event sourcing. Keeping them in traditional relational tables avoids unnecessary complexity.

7. **Event versioning per aggregate** — `event_version` is monotonically increasing per `(aggregate_type, aggregate_id)`, providing optimistic concurrency control. If two concurrent commands try to append an event with the same version, the UNIQUE constraint rejects the second, forcing a retry.

8. **Dead letter queue for projection failures** — if a projection handler fails to process an event (e.g., due to a bug in the handler code), the event is routed to `event_dead_letter` with retry tracking. This prevents a single bad event from blocking the entire projection pipeline.

9. **Materialised path in hierarchy projection** — the `path` column in `proj_entity_hierarchy` (e.g., `ROOT/HOLDCO/SUB1/SUB1A`) enables efficient LIKE-based subtree queries without recursive CTEs, optimising the most common consolidation query pattern.

10. **AI/ML-ready event stream** — the immutable event stream is a natural fit for ML feature engineering. Close-cycle prediction models can be trained on CloseTaskCompleted event timing. Anomaly detection models can analyse JournalPosted event patterns. IC matching models can learn from ICMatchConfirmed/ICMatchDisputed event pairs. No separate ETL pipeline needed — the event store IS the feature store.
