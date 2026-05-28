# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Financial Reporting & Consolidation · Created: 2026-05-12

## Philosophy

This model combines a relational PostgreSQL layer for operational CRUD (trial balances, journal entries, close tasks, audit logs) with a property graph layer for relationship-intensive queries: entity ownership chains, intercompany trading networks, consolidation hierarchy traversals, and conflict-of-interest analysis. The graph layer is implemented using PostgreSQL tables (`graph_node`, `graph_edge`) with recursive CTE traversal, with a clear migration path to a dedicated graph database (Neo4j, Apache AGE) if query complexity or performance demands it.

The core insight is that financial consolidation is fundamentally a graph problem. The consolidation engine must traverse ownership hierarchies, compute effective ownership percentages through multi-level chains, identify the first common parent for intercompany elimination, detect circular ownership structures, and analyse trading partner networks for transfer pricing risk. These operations are graph traversals that become increasingly painful as SQL JOINs but are natural and performant as graph queries.

Neo4j is already used by 20 of the world's 25 largest financial services firms for ownership chain analysis, Ultimate Beneficial Owner (UBO) determination, and anti-money laundering investigation. The same graph patterns apply to corporate consolidation: who owns whom, through what chain, at what effective percentage, and what intercompany flows exist between related parties. By making the graph explicit in the data model, the system can answer questions like "what is the effective ownership of Entity X through all intermediate holdings?" or "what is the total intercompany exposure between the European and Asian segments?" in milliseconds rather than through multi-level recursive CTEs.

The relational layer handles what it does best: storing financial amounts with ACID guarantees, enforcing referential integrity on journal entries, and supporting standard BI/reporting tool connectivity. The graph layer handles what graphs do best: relationship traversal, path analysis, and network-level queries.

**Best for:** Groups with complex, multi-level ownership structures (PE portfolio companies, multinational conglomerates with 100+ entities), where ownership chain analysis, intercompany network visualisation, and transfer pricing risk assessment are as important as the core consolidation calculations.

**Trade-offs:**
- Pro: Ownership chain traversal is O(depth) in a graph vs. O(n^depth) in recursive SQL — dramatically faster for deep hierarchies
- Pro: Intercompany trading network is naturally modelled as a graph — enables transfer pricing risk analysis, circular trading detection, and network visualisation
- Pro: Effective ownership percentage through multi-level chains is a native graph computation
- Pro: First-common-parent identification for IC elimination is a graph shortest-path problem
- Pro: UBO determination and conflict-of-interest analysis are standard graph patterns used by the financial services industry
- Pro: PostgreSQL implementation means no additional infrastructure — graph tables are just PostgreSQL tables
- Con: Two-layer architecture increases conceptual complexity — developers must understand both relational and graph paradigms
- Con: Graph and relational layers must be kept in sync — a consistency challenge
- Con: PostgreSQL-based graph traversal is slower than native graph databases for very large graphs (>10,000 nodes)
- Con: Fewer BI/reporting tools understand graph queries natively compared to standard SQL
- Con: Additional storage for graph edge tables that partially duplicate relational foreign keys

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IFRS 10 — Consolidated Financial Statements | Control determination modelled as graph edge properties. Effective ownership computed via graph traversal through all intermediate nodes |
| IAS 21 — Foreign Exchange Rates | Translation rules in relational layer. Translation chain (entity currency -> intermediate -> reporting currency) modelled as a graph path |
| ASC 810 — US GAAP Consolidation | VIE and voting interest assessments stored as edge properties on ownership relationships, enabling parallel IFRS/US GAAP graph traversal |
| IFRS 3 — Business Combinations | Acquisition events create new graph edges with acquisition-date properties (goodwill, fair value allocations) |
| BCBS 239 | Graph-based data lineage: every data transformation is a graph edge from source to output, enabling full lineage traversal |
| ISO 17442 (LEI) | Legal Entity Identifier stored as a node property, enabling cross-referencing with global LEI registries |
| ISO 4217 | Currency codes as node properties and edge labels |
| ISO 3166-1 | Jurisdiction as a node property, enabling geographic graph partitioning |
| SOX Section 404 | Audit events are graph edges linking users to resources with temporal properties |

---

## Graph Layer

### Core Graph Tables

```sql
-- Graph nodes: every significant domain object is a node
CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,
    -- Node types:
    -- 'entity'         - legal entities (subsidiaries, holdings, SPVs)
    -- 'account'        - chart of accounts entries
    -- 'person'         - directors, officers, controllers
    -- 'jurisdiction'   - countries/regions
    -- 'currency'       - currencies
    -- 'period'         - fiscal periods
    -- 'consolidation_group' - named consolidation groups
    label           VARCHAR(255) NOT NULL,  -- human-readable label
    external_ref    VARCHAR(255),           -- reference to the relational table ID
    properties      JSONB NOT NULL DEFAULT '{}',
    /* properties examples by node_type:
    
    entity: {
        "code": "US-SUB-001",
        "entity_type": "operating",
        "jurisdiction": "US",
        "functional_currency": "USD",
        "local_gaap": "US_GAAP",
        "lei": "549300EXAMPLE000001",
        "is_active": true
    }
    
    person: {
        "name": "Jane Smith",
        "title": "CFO",
        "email": "jane.smith@acme.com"
    }
    
    jurisdiction: {
        "iso_code": "US",
        "name": "United States",
        "region": "North America",
        "gaap_framework": "US_GAAP"
    }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_node_type ON graph_node (tenant_id, node_type);
CREATE INDEX idx_graph_node_ref ON graph_node (tenant_id, external_ref) WHERE external_ref IS NOT NULL;
CREATE INDEX idx_graph_node_props ON graph_node USING GIN (properties);

-- Graph edges: typed, directed relationships between nodes
CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    edge_type       VARCHAR(50) NOT NULL,
    -- Edge types:
    -- 'OWNS'              - parent owns child (with ownership_pct)
    -- 'SUBSIDIARY_OF'     - child is subsidiary of parent
    -- 'TRADES_WITH'       - intercompany trading relationship
    -- 'REPORTS_TO'        - management reporting hierarchy
    -- 'INCORPORATED_IN'   - entity registered in jurisdiction
    -- 'DIRECTED_BY'       - person is director/officer of entity
    -- 'TRANSLATES_TO'     - currency translation path
    -- 'ELIMINATES_AT'     - IC elimination posted at this parent
    -- 'DERIVED_FROM'      - data lineage (consolidated balance derived from entity balances)
    source_node_id  UUID NOT NULL REFERENCES graph_node(id),
    target_node_id  UUID NOT NULL REFERENCES graph_node(id),
    properties      JSONB NOT NULL DEFAULT '{}',
    /* properties examples by edge_type:
    
    OWNS: {
        "ownership_pct": 75.0000,
        "voting_pct": 75.0000,
        "consolidation_method": "full",
        "effective_from": "2026-01-15",
        "effective_to": null,
        "ifrs_control_basis": "voting_majority",
        "asc810_model": "voting_interest",
        "acquisition_cost": 5000000.00,
        "goodwill": 1200000.00
    }
    
    TRADES_WITH: {
        "period": "2026-Q1",
        "transaction_types": ["management_fee", "royalty"],
        "total_amount": 500000.00,
        "currency": "USD",
        "match_status": "matched",
        "elimination_status": "posted"
    }
    
    DIRECTED_BY: {
        "role": "CFO",
        "appointed_date": "2023-06-01",
        "committees": ["audit", "risk"]
    }
    */
    effective_from  DATE,
    effective_to    DATE,
    weight          NUMERIC(10, 4),         -- for weighted graph algorithms (ownership_pct as weight)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_edge_source ON graph_edge (tenant_id, source_node_id, edge_type);
CREATE INDEX idx_graph_edge_target ON graph_edge (tenant_id, target_node_id, edge_type);
CREATE INDEX idx_graph_edge_type ON graph_edge (tenant_id, edge_type) WHERE effective_to IS NULL;
CREATE INDEX idx_graph_edge_props ON graph_edge USING GIN (properties);
-- Composite index for ownership traversal (most common graph query)
CREATE INDEX idx_graph_edge_ownership ON graph_edge (tenant_id, source_node_id, edge_type, effective_from)
    WHERE edge_type = 'OWNS' AND effective_to IS NULL;
```

---

## Relational Layer (Operational CRUD)

### Reference Data

```sql
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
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
CREATE INDEX idx_exchange_rate_lookup ON exchange_rate (tenant_id, from_currency, to_currency, rate_type, effective_date);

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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, fiscal_year, period_number, period_type)
);
```

### Legal Entities (Relational + Graph Node Reference)

```sql
CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    graph_node_id   UUID NOT NULL REFERENCES graph_node(id),  -- link to graph layer
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    jurisdiction    CHAR(2) NOT NULL,
    functional_currency CHAR(3) NOT NULL REFERENCES currency(code),
    local_gaap      VARCHAR(50),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    is_consolidating BOOLEAN NOT NULL DEFAULT false,
    lei             VARCHAR(20),
    entity_details  JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_entity_tenant ON legal_entity (tenant_id, is_active);
CREATE INDEX idx_entity_graph ON legal_entity (graph_node_id);
```

### Chart of Accounts

```sql
CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    graph_node_id   UUID REFERENCES graph_node(id),  -- optional graph node for account-level analytics
    code            VARCHAR(30) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    account_type    VARCHAR(30) NOT NULL,
    normal_balance  CHAR(1) NOT NULL,
    parent_account_code VARCHAR(30),
    is_intercompany BOOLEAN NOT NULL DEFAULT false,
    translation_method VARCHAR(20) NOT NULL DEFAULT 'current',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    account_metadata JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);
CREATE INDEX idx_account_type ON account (tenant_id, account_type, is_active);
```

### Financial Data

```sql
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id, period_id, scenario, account_id, currency_code)
);
CREATE INDEX idx_tb_entity_period ON trial_balance (tenant_id, entity_id, period_id, scenario);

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
    journal_metadata JSONB NOT NULL DEFAULT '{}',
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, journal_id, line_number)
);
```

### Intercompany (Graph-Enhanced)

```sql
-- Intercompany transactions stored relationally, with graph edges for the trading network
CREATE TABLE intercompany_transaction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_id       UUID NOT NULL REFERENCES fiscal_period(id),
    sending_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    receiving_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    graph_edge_id   UUID REFERENCES graph_edge(id),  -- link to TRADES_WITH edge
    transaction_type VARCHAR(50) NOT NULL,
    sending_account_id UUID NOT NULL REFERENCES account(id),
    receiving_account_id UUID NOT NULL REFERENCES account(id),
    sending_amount  NUMERIC(20, 4) NOT NULL,
    sending_currency CHAR(3) NOT NULL REFERENCES currency(code),
    receiving_amount NUMERIC(20, 4) NOT NULL,
    receiving_currency CHAR(3) NOT NULL REFERENCES currency(code),
    match_status    VARCHAR(20) NOT NULL DEFAULT 'unmatched',
    match_method    VARCHAR(30),
    difference_amount NUMERIC(20, 4),
    elimination_journal_id UUID REFERENCES journal_entry(id),
    reference       VARCHAR(200),
    match_details   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ic_txn_entities ON intercompany_transaction (tenant_id, period_id, sending_entity_id, receiving_entity_id);
CREATE INDEX idx_ic_txn_status ON intercompany_transaction (tenant_id, period_id, match_status);
```

### Consolidation Output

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
    run_details     JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    -- Graph lineage: which source nodes contributed to this balance
    lineage_edge_ids UUID[],  -- array of graph_edge IDs for DERIVED_FROM lineage
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, consolidation_run_id, entity_id, account_id, currency_code, component)
);
```

### Close Management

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
    completed_at    TIMESTAMPTZ,
    task_details    JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_close_task_status ON close_task (tenant_id, period_id, status);
```

### Users & Audit

```sql
CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    graph_node_id   UUID REFERENCES graph_node(id),  -- link to person node for governance queries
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
CREATE INDEX idx_audit_log_resource ON audit_log (tenant_id, resource_type, resource_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (tenant_id, user_id, created_at);
```

### ERP Integration

```sql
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

---

## Graph Queries

### Effective ownership through multi-level chain

```sql
-- Calculate effective ownership percentage through all intermediate holdings
-- For example: HoldCo owns 80% of SubHold, SubHold owns 60% of OpCo
-- Effective ownership of OpCo = 80% * 60% = 48%
WITH RECURSIVE ownership_chain AS (
    -- Start from the top-level parent
    SELECT
        ge.source_node_id AS parent_node_id,
        ge.target_node_id AS child_node_id,
        (ge.properties->>'ownership_pct')::NUMERIC AS direct_pct,
        (ge.properties->>'ownership_pct')::NUMERIC AS effective_pct,
        ARRAY[ge.source_node_id] AS path,
        1 AS depth
    FROM graph_edge ge
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.source_node_id = :top_entity_node_id
      AND ge.effective_to IS NULL

    UNION ALL

    SELECT
        oc.parent_node_id,
        ge.target_node_id,
        (ge.properties->>'ownership_pct')::NUMERIC AS direct_pct,
        oc.effective_pct * (ge.properties->>'ownership_pct')::NUMERIC / 100 AS effective_pct,
        oc.path || ge.source_node_id,
        oc.depth + 1
    FROM ownership_chain oc
    JOIN graph_edge ge ON ge.source_node_id = oc.child_node_id
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.effective_to IS NULL
      AND NOT ge.target_node_id = ANY(oc.path)  -- prevent cycles
      AND oc.depth < 20  -- safety limit
)
SELECT
    gn.label AS entity_name,
    gn.properties->>'code' AS entity_code,
    oc.direct_pct,
    oc.effective_pct,
    oc.depth,
    (SELECT string_agg(gn2.label, ' -> ' ORDER BY ordinality)
     FROM unnest(oc.path) WITH ORDINALITY AS p(node_id, ordinality)
     JOIN graph_node gn2 ON gn2.id = p.node_id
    ) AS ownership_path
FROM ownership_chain oc
JOIN graph_node gn ON gn.id = oc.child_node_id
ORDER BY oc.depth, oc.effective_pct DESC;
```

### Find first common parent for IC elimination

```sql
-- Given two entities, find the first (lowest) common ancestor in the statutory hierarchy
-- This is where the intercompany elimination journal should be posted
WITH RECURSIVE
ancestors_a AS (
    SELECT
        ge.source_node_id AS ancestor_id,
        1 AS depth
    FROM graph_edge ge
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.target_node_id = :entity_a_node_id
      AND ge.effective_to IS NULL

    UNION ALL

    SELECT
        ge.source_node_id,
        aa.depth + 1
    FROM ancestors_a aa
    JOIN graph_edge ge ON ge.target_node_id = aa.ancestor_id
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.effective_to IS NULL
),
ancestors_b AS (
    SELECT
        ge.source_node_id AS ancestor_id,
        1 AS depth
    FROM graph_edge ge
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.target_node_id = :entity_b_node_id
      AND ge.effective_to IS NULL

    UNION ALL

    SELECT
        ge.source_node_id,
        ab.depth + 1
    FROM ancestors_b ab
    JOIN graph_edge ge ON ge.target_node_id = ab.ancestor_id
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.effective_to IS NULL
)
SELECT
    gn.label AS common_parent_name,
    gn.properties->>'code' AS common_parent_code,
    aa.depth + ab.depth AS total_distance
FROM ancestors_a aa
JOIN ancestors_b ab ON ab.ancestor_id = aa.ancestor_id
JOIN graph_node gn ON gn.id = aa.ancestor_id
ORDER BY aa.depth + ab.depth ASC
LIMIT 1;
```

### Intercompany trading network analysis

```sql
-- Analyse the intercompany trading network for a period
-- Shows total flow between entity pairs and identifies high-volume corridors
SELECT
    s.label AS sender,
    s.properties->>'jurisdiction' AS sender_jurisdiction,
    r.label AS receiver,
    r.properties->>'jurisdiction' AS receiver_jurisdiction,
    ge.properties->>'transaction_types' AS txn_types,
    (ge.properties->>'total_amount')::NUMERIC AS total_amount,
    ge.properties->>'currency' AS currency,
    ge.properties->>'match_status' AS match_status,
    -- Flag cross-jurisdiction flows for transfer pricing review
    CASE
        WHEN s.properties->>'jurisdiction' != r.properties->>'jurisdiction'
        THEN 'CROSS_BORDER'
        ELSE 'DOMESTIC'
    END AS flow_type
FROM graph_edge ge
JOIN graph_node s ON s.id = ge.source_node_id
JOIN graph_node r ON r.id = ge.target_node_id
WHERE ge.tenant_id = :tenant_id
  AND ge.edge_type = 'TRADES_WITH'
  AND ge.properties->>'period' = '2026-Q1'
ORDER BY (ge.properties->>'total_amount')::NUMERIC DESC;
```

### Circular ownership detection

```sql
-- Detect circular ownership structures (A owns B owns C owns A)
WITH RECURSIVE cycle_check AS (
    SELECT
        ge.source_node_id AS start_node,
        ge.target_node_id AS current_node,
        ARRAY[ge.source_node_id, ge.target_node_id] AS path,
        false AS is_cycle
    FROM graph_edge ge
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.effective_to IS NULL

    UNION ALL

    SELECT
        cc.start_node,
        ge.target_node_id,
        cc.path || ge.target_node_id,
        ge.target_node_id = cc.start_node AS is_cycle
    FROM cycle_check cc
    JOIN graph_edge ge ON ge.source_node_id = cc.current_node
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'OWNS'
      AND ge.effective_to IS NULL
      AND NOT cc.is_cycle
      AND array_length(cc.path, 1) < 20
      AND (ge.target_node_id = cc.start_node OR NOT ge.target_node_id = ANY(cc.path))
)
SELECT DISTINCT
    (SELECT string_agg(gn.label, ' -> ')
     FROM unnest(path) WITH ORDINALITY AS p(node_id, ordinality)
     JOIN graph_node gn ON gn.id = p.node_id
     ORDER BY ordinality
    ) AS cycle_path
FROM cycle_check
WHERE is_cycle = true;
```

### Governance: directors serving on multiple entity boards

```sql
-- Find persons who are directors of multiple entities (conflict of interest screening)
SELECT
    gn_person.label AS person_name,
    gn_person.properties->>'title' AS title,
    COUNT(DISTINCT ge.target_node_id) AS entity_count,
    ARRAY_AGG(gn_entity.label ORDER BY gn_entity.label) AS entities,
    ARRAY_AGG(DISTINCT ge.properties->>'role') AS roles
FROM graph_edge ge
JOIN graph_node gn_person ON gn_person.id = ge.source_node_id AND gn_person.node_type = 'person'
JOIN graph_node gn_entity ON gn_entity.id = ge.target_node_id AND gn_entity.node_type = 'entity'
WHERE ge.tenant_id = :tenant_id
  AND ge.edge_type = 'DIRECTED_BY'
  AND ge.effective_to IS NULL
GROUP BY gn_person.id, gn_person.label, gn_person.properties->>'title'
HAVING COUNT(DISTINCT ge.target_node_id) > 1
ORDER BY entity_count DESC;
```

### Data lineage: trace consolidated balance to source

```sql
-- Trace a consolidated balance back through all transformation steps
-- Uses DERIVED_FROM edges in the graph
WITH RECURSIVE lineage AS (
    -- Start from the consolidated balance's lineage edges
    SELECT
        ge.source_node_id AS source_id,
        ge.target_node_id AS derived_id,
        ge.properties->>'transformation' AS transformation,
        1 AS depth
    FROM graph_edge ge
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'DERIVED_FROM'
      AND ge.target_node_id = :consolidated_balance_node_id

    UNION ALL

    SELECT
        ge.source_node_id,
        ge.target_node_id,
        ge.properties->>'transformation',
        l.depth + 1
    FROM lineage l
    JOIN graph_edge ge ON ge.target_node_id = l.source_id
    WHERE ge.tenant_id = :tenant_id
      AND ge.edge_type = 'DERIVED_FROM'
      AND l.depth < 10
)
SELECT
    gn.label,
    gn.node_type,
    gn.properties,
    l.transformation,
    l.depth
FROM lineage l
JOIN graph_node gn ON gn.id = l.source_id
ORDER BY l.depth DESC;
```

---

## Graph Sync Triggers

The graph layer must stay synchronised with the relational layer. This is achieved via database triggers or application-layer event handlers.

```sql
-- Example trigger: when a legal_entity is created, create a corresponding graph node
CREATE OR REPLACE FUNCTION sync_entity_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    -- Create graph node
    INSERT INTO graph_node (id, tenant_id, node_type, label, external_ref, properties)
    VALUES (
        gen_random_uuid(),
        NEW.tenant_id,
        'entity',
        NEW.name,
        NEW.id::TEXT,
        jsonb_build_object(
            'code', NEW.code,
            'entity_type', NEW.entity_type,
            'jurisdiction', NEW.jurisdiction,
            'functional_currency', NEW.functional_currency,
            'local_gaap', NEW.local_gaap,
            'lei', NEW.lei,
            'is_active', NEW.is_active
        )
    )
    RETURNING id INTO NEW.graph_node_id;

    -- Create INCORPORATED_IN edge to jurisdiction node
    INSERT INTO graph_edge (tenant_id, edge_type, source_node_id, target_node_id, properties)
    SELECT
        NEW.tenant_id,
        'INCORPORATED_IN',
        NEW.graph_node_id,
        gn.id,
        jsonb_build_object('date_of_incorporation', NOW()::DATE)
    FROM graph_node gn
    WHERE gn.tenant_id = NEW.tenant_id
      AND gn.node_type = 'jurisdiction'
      AND gn.properties->>'iso_code' = NEW.jurisdiction;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_entity_graph_sync
    BEFORE INSERT ON legal_entity
    FOR EACH ROW
    EXECUTE FUNCTION sync_entity_to_graph();
```

---

## Row-Level Security

```sql
ALTER TABLE graph_node ENABLE ROW LEVEL SECURITY;
ALTER TABLE graph_edge ENABLE ROW LEVEL SECURITY;
ALTER TABLE legal_entity ENABLE ROW LEVEL SECURITY;
ALTER TABLE trial_balance ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_entry ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON graph_node
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
CREATE POLICY tenant_isolation ON graph_edge
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
CREATE POLICY tenant_isolation ON legal_entity
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
CREATE POLICY tenant_isolation ON trial_balance
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_node, graph_edge |
| Tenant & Reference Data | 3 | tenant, currency, exchange_rate |
| Fiscal Periods | 1 | fiscal_period |
| Entity Management | 1 | legal_entity (hierarchy/ownership in graph) |
| Chart of Accounts | 1 | account |
| Financial Data | 3 | trial_balance, journal_entry, journal_line |
| Intercompany | 1 | intercompany_transaction (network in graph) |
| Consolidation | 2 | consolidation_run, consolidated_balance |
| Close Management | 1 | close_task |
| Users & Audit | 2 | app_user, audit_log |
| ERP Integration | 2 | erp_connection, data_import_batch |
| **Total** | **19** | Plus graph_node/graph_edge which absorb hierarchy, ownership, IC network, governance, and lineage tables |

---

## Key Design Decisions

1. **Graph tables in PostgreSQL, not a separate database** — using `graph_node` and `graph_edge` tables in the same PostgreSQL database as the relational data eliminates the need for a separate Neo4j instance, cross-database synchronisation, and operational complexity. PostgreSQL recursive CTEs can traverse ownership chains with up to ~100 entities per tenant; beyond that, migration to Apache AGE (PostgreSQL graph extension) or Neo4j is straightforward since the data model is already graph-shaped.

2. **Dual-layer with explicit references** — relational tables have `graph_node_id` foreign keys linking them to their graph counterparts. This enables queries that start in the graph (e.g., find all entities in ownership chain) and join to relational data (e.g., get their trial balances). The graph layer is not a replacement for relational data — it is an additional query surface.

3. **Ownership as graph edges, not relational tables** — entity hierarchy and ownership records are modelled entirely as OWNS edges in the graph layer, with ownership percentage, voting rights, consolidation method, and GAAP-specific details stored as edge properties. This eliminates the separate entity_hierarchy and ownership_record tables from the normalized model and makes traversal queries natural.

4. **Intercompany trading as TRADES_WITH edges** — the graph captures the IC trading network: which entities trade with which, at what volumes, in what currencies. This enables network-level queries (find the highest-volume IC corridors, identify cross-border flows for transfer pricing review) that would require complex GROUP BY + JOIN chains in a pure relational model.

5. **DERIVED_FROM edges for data lineage** — consolidation results are linked back to their source data via DERIVED_FROM graph edges. This provides BCBS 239-compliant data lineage: "this consolidated cash balance was derived from translated balances from these 5 entities, which were loaded from these ERP import batches." The lineage is a graph traversal, not a set of JOINs.

6. **Person nodes for governance** — directors, officers, and controllers are modelled as person nodes with DIRECTED_BY edges to entity nodes. This enables governance queries: conflict-of-interest detection (same person on multiple boards), authority chain verification (who has signing authority for this entity?), and audit committee coverage analysis. These queries are trivial in a graph and very complex in a relational model.

7. **Temporal edges for historical analysis** — OWNS edges carry `effective_from` / `effective_to` dates, enabling point-in-time ownership queries. "What did the group structure look like on 31 December 2025?" is answered by filtering edges on their effective dates during traversal.

8. **Weight field for algorithmic queries** — the `weight` field on graph_edge is set to ownership_pct for OWNS edges, enabling weighted graph algorithms: shortest path (first common parent for IC elimination), maximum flow (effective ownership calculation), and clustering (identify natural entity segments).

9. **Graph as the consolidation engine's query interface** — the consolidation engine uses graph traversals to determine: (a) which entities to include, (b) in what order to process them (leaves first, parents last), (c) effective ownership percentages for NCI allocation, (d) where to post IC eliminations. The relational layer provides the financial amounts; the graph provides the structural intelligence.

10. **Migration path to Neo4j** — the graph_node/graph_edge schema is deliberately compatible with Neo4j's property graph model (nodes with labels and properties, edges with types and properties). If the group exceeds ~500 entities and graph query performance degrades in PostgreSQL, the graph layer can be migrated to Neo4j by exporting nodes and edges via Cypher LOAD CSV, with the relational layer remaining in PostgreSQL and cross-referencing Neo4j node IDs via the `graph_node_id` foreign key.
