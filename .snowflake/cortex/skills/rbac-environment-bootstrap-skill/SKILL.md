---
name: rbac-environment-bootstrap
description: "Design and generate RBAC hierarchies, databases, schemas, and warehouses for new Snowflake environments. Use when: creating RBAC for new projects/teams, scaffolding analytics environments, generating role DDL, adding roles to existing environments. Triggers: RBAC design, create roles, environment setup, DDL for roles, role hierarchy, bootstrap environment."
---

# RBAC Environment Bootstrap

**⚠️ MANDATORY REQUIREMENT: Every invocation of this skill MUST end with generating an Excalidraw diagram file. NO EXCEPTIONS.**

## Setup

**Load** `system_instructions` with `access-privilege-control-framework` for RBAC best practices.

## Architecture Guidance

### Schema-per-Layer (Default)
Use **one database with schemas for each layer** when:
- Single team owns the domain
- Simpler RBAC is preferred
- Cross-layer joins are common

```
[PROJECT]_DB
├── RAW        -- landed data
├── STAGING    -- cleansed/conformed
├── ANALYTICS  -- business-ready
```

### Database-per-Layer (Scale-Up)
Use **separate databases per layer** when:
- Different teams own different layers
- Layer-specific SLAs or cost attribution needed
- Data sharing requirements differ by layer

```
[PROJECT]_RAW_DB       -- ingestion team
[PROJECT]_INT_DB       -- data engineering
[PROJECT]_ANALYTICS_DB -- analytics team
```

### Shared Analytics Database (Cross-Domain)
For multi-domain orgs, create a **shared consumption layer**:

```
[DOMAIN]_DB            -- domain-specific (ION_DB, FINANCE_DB)
├── RAW
├── STAGING
├── ANALYTICS

SHARED_ANALYTICS_DB    -- curated cross-domain data
├── ION                -- schema per domain
├── FINANCE
├── MARKETING
```

**Benefits:**
- Consumers query one database for all curated data
- Domain teams control what gets published
- Simplifies cross-domain access control

### Workspace / Scratch Database (Experimentation)
Provide users a **sandbox for ad-hoc experimentation**:

```
WORKSPACE_DB               -- or [PROJECT]_SCRATCH_DB
├── SHARED               -- team-wide scratch area
├── USER_JSMITH           -- per-user sandbox (auto-created)
├── USER_AJONES
├── TEMP                  -- ephemeral, auto-purged
```

**Design Options:**

| Pattern | Use Case | Isolation |
|---------|----------|-----------|
| **Per-user schemas** | Data scientists, analysts with notebooks | Full isolation |
| **Team schema** | Collaborative experimentation | Shared within team |
| **Ephemeral schema** | Temp tables, auto-cleanup via task | Time-limited |

**Key Principles:**
- Users can **read production** (`ANALYTICS_RO`) but **write only to workspace**
- Workspace data is **not backed up** and **not promoted** directly
- Optional: Resource quotas, smaller warehouse, auto-cleanup tasks
- Users own objects they create (self-service)

## Workflow

**⚠️ CRITICAL: Complete ALL steps in order. Use the checklist at the end to verify nothing was missed.**

### Step 1: Gather Requirements

**Goal:** Understand the business context and access needs.

**Use `ask_user_question` tool to collect requirements in batches:**

**Batch 1 - Basic Info (ask first):**
```json
{
  "questions": [
    {
      "header": "Project",
      "question": "What is the Business Unit or Project Name?",
      "type": "text",
      "defaultValue": "ANALYTICS"
    },
    {
      "header": "Access Tiers",
      "question": "Which access tier structure do you need?",
      "options": [
        {"label": "Standard (3-tier)", "description": "Admin + Developer + Analyst roles"},
        {"label": "With Data Science (4-tier)", "description": "Admin + Developer + Data Scientist + Analyst roles"},
        {"label": "Minimal (2-tier)", "description": "Admin + Analyst roles only"}
      ],
      "multiSelect": false
    },
    {
      "header": "Architecture",
      "question": "Which architecture pattern should we use?",
      "options": [
        {"label": "Schema-per-layer", "description": "[PROJECT]_DB with RAW/STAGING/ANALYTICS schemas"},
        {"label": "Schema + Shared Analytics", "description": "Above + SHARED_ANALYTICS_DB for cross-domain"},
        {"label": "Database-per-layer", "description": "Separate DBs per layer (RAW_DB, STAGING_DB, etc.)"}
      ],
      "multiSelect": false
    }
  ]
}
```

**Batch 2 - Additional Features (ask after Batch 1):**
```json
{
  "questions": [
    {
      "header": "Workspace",
      "question": "Do you need a Workspace/Scratch database for experimentation?",
      "options": [
        {"label": "Yes", "description": "Add [PROJECT]_WORKSPACE_DB with SHARED + per-user schemas"},
        {"label": "No", "description": "Skip workspace database"}
      ],
      "multiSelect": false
    },
    {
      "header": "Compute Pools",
      "question": "Which compute pools do you need? (Warehouse is always created)",
      "options": [
        {"label": "CPU Pool", "description": "CPU_X64_S, up to 8 nodes - for notebooks/Python/ML"},
        {"label": "GPU Pool", "description": "GPU_NV_S, up to 4 nodes - for ML training/inference"}
      ],
      "multiSelect": true
    },
    {
      "header": "External Access",
      "question": "Enable outbound internet access for pip packages and APIs?",
      "options": [
        {"label": "Yes", "description": "Create external access integration (0.0.0.0:443/80)"},
        {"label": "No", "description": "No external network access needed"}
      ],
      "multiSelect": false
    },
    {
      "header": "Granularity",
      "question": "What level of role granularity do you need?",
      "options": [
        {"label": "Per-schema roles", "description": "RAW_RO, RAW_RW, STAGING_RO, STAGING_RW, etc."},
        {"label": "Aggregate only", "description": "DB_READ, DB_WRITE, DB_ADMIN only"}
      ],
      "multiSelect": false
    }
  ]
}
```

**Collect from responses:**
- Project/team identifier (used for naming conventions)
- Access tiers needed (determines which account roles to create)
- Architecture pattern (determines database/schema structure)
- Additional features (workspace, compute pools, external access)

### Step 2: Design RBAC Hierarchy

**Goal:** Propose role structure following Snowflake best practices.

**Design Principles:**
- Use **database roles** for data access (scoped to database, portable, easier to manage)
- Use **account roles** only for warehouse access and user assignment
- Account role grants database role to users; database role holds object privileges
- Use future grants for automatic permission inheritance
- Separate object ownership from usage

**Generate hierarchy diagram:**
```
      ACCOUNT ROLES                      DATABASE ROLES ([PROJECT]_DB)
      (user-facing)                      
                                         Aggregate        Per-Schema (granular)
         SYSADMIN                        ─────────        ────────────────────
            │                            DB_ADMIN    ──►  (inherits all below)
            ▼                               │
  [PROJECT]_ADMIN_ROLE ◄─────────────── DB_WRITE    ──►  RAW_RW, STAGING_RW, ANALYTICS_RW
            │                               │
  [PROJECT]_DEVELOPER_ROLE ◄─────────── (varies)   ──►  STAGING_RW, ANALYTICS_RW + WORKSPACE
            │                               │            + CPU/GPU POOLS + EXT ACCESS
  [PROJECT]_DATA_SCIENTIST_ROLE ◄────── (varies)   ──►  STAGING_RO, ANALYTICS_RO + WORKSPACE
            │                               │            + CPU/GPU POOLS + EXT ACCESS
  [PROJECT]_ANALYST_ROLE ◄───────────── DB_READ    ──►  ANALYTICS_RO + WORKSPACE
            │                                            + CPU/GPU POOLS + EXT ACCESS
  [PROJECT]_ETL_ROLE ◄───────────────── (custom)   ──►  RAW_RW, STAGING_RW, ANALYTICS_RO
```

**Per-schema roles enable granular access:**
- ETL service: `RAW_RW` + `STAGING_RW` + `ANALYTICS_RO` (can't write to analytics)
- Analysts: `ANALYTICS_RO` + `WORKSPACE_USER` + compute pools + external access
- Data Scientists: `STAGING_RO` + `ANALYTICS_RO` + `WORKSPACE_USER` + compute pools + external access
- Developers: `STAGING_RW` + `ANALYTICS_RW` + `WORKSPACE_USER` + compute pools + external access

**⚠️ MANDATORY STOPPING POINT**: Present proposed hierarchy to user for approval before generating DDL.

### Step 3: Generate Environment DDL

**Goal:** Create SQL script for roles, databases, schemas, and warehouses.

**Generate sections in order:**

1. **Roles** - Create role hierarchy with proper grants
2. **Warehouses** - Sized appropriately for access tier
3. **Databases/Schemas** - With ownership assigned to admin role
4. **Future Grants** - Ensure new objects inherit permissions
5. **Compute Pools** - CPU and/or GPU pools for notebooks/ML (optional)
6. **External Access** - Network rules and integrations for outbound access (optional)
7. **Validation Queries** - SHOW GRANTS to verify setup

**DDL Template (with per-schema granular roles):**
```sql
-- =============================================
-- RBAC Environment Bootstrap: [PROJECT_NAME]
-- Generated: [TIMESTAMP]
-- =============================================

-- Section 1: Database & Schemas (must exist before database roles)
USE ROLE SYSADMIN;

CREATE DATABASE IF NOT EXISTS [PROJECT]_DB
  COMMENT = '[Project] database';

USE DATABASE [PROJECT]_DB;

CREATE SCHEMA IF NOT EXISTS RAW COMMENT = 'Raw ingested data';
CREATE SCHEMA IF NOT EXISTS STAGING COMMENT = 'Transformed staging data';
CREATE SCHEMA IF NOT EXISTS ANALYTICS COMMENT = 'Business-ready analytics';

-- Section 2: Per-Schema Database Roles (granular access)
-- RAW schema roles
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.RAW_RO
  COMMENT = 'Read-only access to RAW schema';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.RAW_RW
  COMMENT = 'Read-write access to RAW schema';

-- STAGING schema roles
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.STAGING_RO
  COMMENT = 'Read-only access to STAGING schema';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.STAGING_RW
  COMMENT = 'Read-write access to STAGING schema';

-- ANALYTICS schema roles
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.ANALYTICS_RO
  COMMENT = 'Read-only access to ANALYTICS schema';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.ANALYTICS_RW
  COMMENT = 'Read-write access to ANALYTICS schema';

-- Per-schema role hierarchy (RW inherits RO)
GRANT DATABASE ROLE [PROJECT]_DB.RAW_RO TO DATABASE ROLE [PROJECT]_DB.RAW_RW;
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RO TO DATABASE ROLE [PROJECT]_DB.STAGING_RW;
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW;

-- Section 3: Aggregate Database Roles (convenience)
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.DB_ADMIN
  COMMENT = 'Full database control';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.DB_WRITE
  COMMENT = 'Read-write all schemas';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_DB.DB_READ
  COMMENT = 'Read-only all schemas';

-- Aggregate roles inherit per-schema roles
GRANT DATABASE ROLE [PROJECT]_DB.RAW_RO TO DATABASE ROLE [PROJECT]_DB.DB_READ;
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RO TO DATABASE ROLE [PROJECT]_DB.DB_READ;
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO TO DATABASE ROLE [PROJECT]_DB.DB_READ;

GRANT DATABASE ROLE [PROJECT]_DB.RAW_RW TO DATABASE ROLE [PROJECT]_DB.DB_WRITE;
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RW TO DATABASE ROLE [PROJECT]_DB.DB_WRITE;
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW TO DATABASE ROLE [PROJECT]_DB.DB_WRITE;

GRANT DATABASE ROLE [PROJECT]_DB.DB_WRITE TO DATABASE ROLE [PROJECT]_DB.DB_ADMIN;

-- Section 4: Per-Schema Privileges
-- RAW schema
GRANT USAGE ON SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RO;
GRANT SELECT ON ALL TABLES IN SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RO;
GRANT SELECT ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RO;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RW;
GRANT INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RW;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA [PROJECT]_DB.RAW TO DATABASE ROLE [PROJECT]_DB.RAW_RW;

-- STAGING schema
GRANT USAGE ON SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RO;
GRANT SELECT ON ALL TABLES IN SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RO;
GRANT SELECT ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RO;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RW;
GRANT INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RW;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA [PROJECT]_DB.STAGING TO DATABASE ROLE [PROJECT]_DB.STAGING_RW;

-- ANALYTICS schema
GRANT USAGE ON SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO;
GRANT SELECT ON ALL TABLES IN SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO;
GRANT SELECT ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW;
GRANT INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA [PROJECT]_DB.ANALYTICS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW;

-- DB_ADMIN: DDL privileges
GRANT CREATE SCHEMA ON DATABASE [PROJECT]_DB TO DATABASE ROLE [PROJECT]_DB.DB_ADMIN;
GRANT MODIFY ON DATABASE [PROJECT]_DB TO DATABASE ROLE [PROJECT]_DB.DB_ADMIN;

-- Section 5: Account Roles (for user assignment & warehouse access)
USE ROLE SECURITYADMIN;

CREATE ROLE IF NOT EXISTS [PROJECT]_ADMIN_ROLE
  COMMENT = '[Project] admin - full access';
CREATE ROLE IF NOT EXISTS [PROJECT]_DEVELOPER_ROLE
  COMMENT = '[Project] developer - staging/analytics write + workspace';
CREATE ROLE IF NOT EXISTS [PROJECT]_DATA_SCIENTIST_ROLE
  COMMENT = '[Project] data scientist - analytics read + workspace + compute pools';
CREATE ROLE IF NOT EXISTS [PROJECT]_ANALYST_ROLE
  COMMENT = '[Project] analyst - analytics read-only + workspace';
CREATE ROLE IF NOT EXISTS [PROJECT]_ETL_ROLE
  COMMENT = '[Project] ETL service - raw/staging write, analytics read';

-- Account role hierarchy
GRANT ROLE [PROJECT]_ANALYST_ROLE TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;
GRANT ROLE [PROJECT]_DATA_SCIENTIST_ROLE TO ROLE [PROJECT]_DEVELOPER_ROLE;
GRANT ROLE [PROJECT]_DEVELOPER_ROLE TO ROLE [PROJECT]_ADMIN_ROLE;
GRANT ROLE [PROJECT]_ADMIN_ROLE TO ROLE SYSADMIN;
GRANT ROLE [PROJECT]_ETL_ROLE TO ROLE SYSADMIN;

-- Section 6: Link Database Roles to Account Roles
-- Admin: full access via aggregate role
GRANT DATABASE ROLE [PROJECT]_DB.DB_ADMIN TO ROLE [PROJECT]_ADMIN_ROLE;

-- Developer: staging + analytics write (no raw)
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RW TO ROLE [PROJECT]_DEVELOPER_ROLE;
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RW TO ROLE [PROJECT]_DEVELOPER_ROLE;

-- Analyst: analytics read-only
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO TO ROLE [PROJECT]_ANALYST_ROLE;

-- Data Scientist: analytics read + staging read (inherits analyst)
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RO TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;

-- ETL: raw/staging write, analytics read (can't corrupt analytics)
GRANT DATABASE ROLE [PROJECT]_DB.RAW_RW TO ROLE [PROJECT]_ETL_ROLE;
GRANT DATABASE ROLE [PROJECT]_DB.STAGING_RW TO ROLE [PROJECT]_ETL_ROLE;
GRANT DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO TO ROLE [PROJECT]_ETL_ROLE;

-- Section 7: Warehouse
USE ROLE SYSADMIN;

CREATE WAREHOUSE IF NOT EXISTS [PROJECT]_WH
  WAREHOUSE_SIZE = 'X-SMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  COMMENT = '[Project] compute warehouse';

GRANT USAGE ON WAREHOUSE [PROJECT]_WH TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT USAGE ON WAREHOUSE [PROJECT]_WH TO ROLE [PROJECT]_ETL_ROLE;
GRANT OPERATE ON WAREHOUSE [PROJECT]_WH TO ROLE [PROJECT]_ADMIN_ROLE;

-- Section 8: Compute Pools (optional - for notebooks/Python/ML)
USE ROLE ACCOUNTADMIN;

-- CPU Compute Pool for general Python/ML workloads
CREATE COMPUTE POOL IF NOT EXISTS [PROJECT]_CPU_POOL
  FOR_ENTITY = NOTEBOOK
  MIN_NODES = 1
  MAX_NODES = 8
  INSTANCE_FAMILY = CPU_X64_S
  AUTO_SUSPEND_SECS = 300
  COMMENT = '[Project] CPU compute pool for notebooks and Python';

-- GPU Compute Pool for ML training/inference (optional)
CREATE COMPUTE POOL IF NOT EXISTS [PROJECT]_GPU_POOL
  FOR_ENTITY = NOTEBOOK
  MIN_NODES = 1
  MAX_NODES = 4
  INSTANCE_FAMILY = GPU_NV_S
  AUTO_SUSPEND_SECS = 300
  COMMENT = '[Project] GPU compute pool for ML training';

-- Grant compute pool access to analyst, data scientist, and developer roles
GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_CPU_POOL TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_CPU_POOL TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;
GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_CPU_POOL TO ROLE [PROJECT]_DEVELOPER_ROLE;
GRANT OPERATE ON COMPUTE POOL [PROJECT]_CPU_POOL TO ROLE [PROJECT]_ADMIN_ROLE;

GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_GPU_POOL TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_GPU_POOL TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;
GRANT USAGE, MONITOR ON COMPUTE POOL [PROJECT]_GPU_POOL TO ROLE [PROJECT]_DEVELOPER_ROLE;
GRANT OPERATE ON COMPUTE POOL [PROJECT]_GPU_POOL TO ROLE [PROJECT]_ADMIN_ROLE;

-- Section 9: External Access Integration (optional - for outbound internet)
USE ROLE ACCOUNTADMIN;

-- Network rule allowing all outbound traffic
CREATE OR REPLACE NETWORK RULE [PROJECT]_EGRESS_RULE
  TYPE = HOST_PORT
  MODE = EGRESS
  VALUE_LIST = ('0.0.0.0:443', '0.0.0.0:80')
  COMMENT = '[Project] allow outbound HTTPS/HTTP';

-- External access integration for packages/APIs
CREATE OR REPLACE EXTERNAL ACCESS INTEGRATION [PROJECT]_EXTERNAL_ACCESS
  ALLOWED_NETWORK_RULES = ([PROJECT]_EGRESS_RULE)
  ENABLED = TRUE
  COMMENT = '[Project] external access for pip packages and APIs';

-- Grant external access to analyst, data scientist, and developer roles
GRANT USAGE ON INTEGRATION [PROJECT]_EXTERNAL_ACCESS TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT USAGE ON INTEGRATION [PROJECT]_EXTERNAL_ACCESS TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;
GRANT USAGE ON INTEGRATION [PROJECT]_EXTERNAL_ACCESS TO ROLE [PROJECT]_DEVELOPER_ROLE;

-- Section 10: Validation
SHOW DATABASE ROLES IN DATABASE [PROJECT]_DB;
SHOW GRANTS TO DATABASE ROLE [PROJECT]_DB.RAW_RO;
SHOW GRANTS TO DATABASE ROLE [PROJECT]_DB.STAGING_RW;
SHOW GRANTS TO DATABASE ROLE [PROJECT]_DB.ANALYTICS_RO;
SHOW GRANTS TO DATABASE ROLE [PROJECT]_DB.DB_ADMIN;
SHOW GRANTS TO ROLE [PROJECT]_ANALYST_ROLE;
SHOW GRANTS TO ROLE [PROJECT]_DATA_SCIENTIST_ROLE;
SHOW GRANTS TO ROLE [PROJECT]_ETL_ROLE;
SHOW GRANTS TO ROLE [PROJECT]_ADMIN_ROLE;
SHOW COMPUTE POOLS LIKE '[PROJECT]%';
SHOW INTEGRATIONS LIKE '[PROJECT]%';
```

**DDL Template: Shared Analytics Database (optional add-on):**
```sql
-- =============================================
-- Shared Analytics Database (cross-domain consumption)
-- =============================================
USE ROLE SYSADMIN;

CREATE DATABASE IF NOT EXISTS SHARED_ANALYTICS_DB
  COMMENT = 'Curated cross-domain analytics';

-- Schema per domain
CREATE SCHEMA IF NOT EXISTS SHARED_ANALYTICS_DB.[PROJECT]
  COMMENT = '[Project] curated data';

-- Database roles for shared DB
CREATE DATABASE ROLE IF NOT EXISTS SHARED_ANALYTICS_DB.CONSUMER_RO
  COMMENT = 'Read all curated data';
CREATE DATABASE ROLE IF NOT EXISTS SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER
  COMMENT = '[Project] team can publish to their schema';

-- Consumer: read all schemas
GRANT USAGE ON ALL SCHEMAS IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;
GRANT SELECT ON ALL TABLES IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;
GRANT SELECT ON ALL VIEWS IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;
GRANT USAGE ON FUTURE SCHEMAS IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;
GRANT SELECT ON FUTURE TABLES IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;
GRANT SELECT ON FUTURE VIEWS IN DATABASE SHARED_ANALYTICS_DB TO DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO;

-- Publisher: write only to their domain schema
GRANT USAGE ON SCHEMA SHARED_ANALYTICS_DB.[PROJECT] TO DATABASE ROLE SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA SHARED_ANALYTICS_DB.[PROJECT] TO DATABASE ROLE SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA SHARED_ANALYTICS_DB.[PROJECT] TO DATABASE ROLE SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER;
GRANT INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA SHARED_ANALYTICS_DB.[PROJECT] TO DATABASE ROLE SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER;

-- Link to account roles
GRANT DATABASE ROLE SHARED_ANALYTICS_DB.CONSUMER_RO TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT DATABASE ROLE SHARED_ANALYTICS_DB.[PROJECT]_PUBLISHER TO ROLE [PROJECT]_DEVELOPER_ROLE;
```

**DDL Template: Workspace / Scratch Database (optional add-on):**
```sql
-- =============================================
-- Workspace Database (experimentation sandbox)
-- =============================================
USE ROLE SYSADMIN;

CREATE DATABASE IF NOT EXISTS [PROJECT]_WORKSPACE_DB
  COMMENT = 'Sandbox for experimentation - not backed up';

-- Shared team scratch area
CREATE SCHEMA IF NOT EXISTS [PROJECT]_WORKSPACE_DB.SHARED
  COMMENT = 'Team-wide scratch area';

-- Template for per-user schemas (create as needed)
-- CREATE SCHEMA IF NOT EXISTS [PROJECT]_WORKSPACE_DB.USER_<USERNAME>
--   COMMENT = 'Personal sandbox for <username>';

-- Database roles for workspace
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN
  COMMENT = 'Manage workspace schemas and cleanup';
CREATE DATABASE ROLE IF NOT EXISTS [PROJECT]_WORKSPACE_DB.WORKSPACE_USER
  COMMENT = 'Create objects in SHARED + own schema';

-- Workspace admin: full control
GRANT CREATE SCHEMA ON DATABASE [PROJECT]_WORKSPACE_DB TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN;
GRANT USAGE ON ALL SCHEMAS IN DATABASE [PROJECT]_WORKSPACE_DB TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN;
GRANT ALL ON ALL TABLES IN DATABASE [PROJECT]_WORKSPACE_DB TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN;
GRANT USAGE ON FUTURE SCHEMAS IN DATABASE [PROJECT]_WORKSPACE_DB TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN;
GRANT ALL ON FUTURE TABLES IN DATABASE [PROJECT]_WORKSPACE_DB TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN;

-- Workspace user: SHARED schema access
GRANT USAGE ON SCHEMA [PROJECT]_WORKSPACE_DB.SHARED TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA [PROJECT]_WORKSPACE_DB.SHARED TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA [PROJECT]_WORKSPACE_DB.SHARED TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER;
GRANT SELECT, INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA [PROJECT]_WORKSPACE_DB.SHARED TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER;

-- Link to account roles (both analysts and developers get workspace access)
GRANT DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_ADMIN TO ROLE [PROJECT]_ADMIN_ROLE;
GRANT DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER TO ROLE [PROJECT]_DEVELOPER_ROLE;
GRANT DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER TO ROLE [PROJECT]_ANALYST_ROLE;

-- Analysts/developers can also read production analytics (cross-database)
-- (Already granted via [PROJECT]_DB.ANALYTICS_RO)

-- Optional: Smaller warehouse for workspace to control costs
CREATE WAREHOUSE IF NOT EXISTS [PROJECT]_SCRATCH_WH
  WAREHOUSE_SIZE = 'X-SMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  COMMENT = 'Sandbox compute - cost controlled';

GRANT USAGE ON WAREHOUSE [PROJECT]_SCRATCH_WH TO ROLE [PROJECT]_ANALYST_ROLE;
GRANT USAGE ON WAREHOUSE [PROJECT]_SCRATCH_WH TO ROLE [PROJECT]_DEVELOPER_ROLE;
```

**Stored Procedure: Create Per-User Schema (self-service):**
```sql
-- Users call this to create their own sandbox schema
CREATE OR REPLACE PROCEDURE [PROJECT]_WORKSPACE_DB.SHARED.CREATE_MY_SCHEMA()
RETURNS STRING
LANGUAGE SQL
EXECUTE AS CALLER
AS
$$
DECLARE
  schema_name VARCHAR;
  current_user_name VARCHAR;
BEGIN
  SELECT CURRENT_USER() INTO current_user_name;
  schema_name := 'USER_' || current_user_name;
  
  EXECUTE IMMEDIATE 'CREATE SCHEMA IF NOT EXISTS [PROJECT]_WORKSPACE_DB.' || schema_name || 
    ' COMMENT = ''Personal sandbox for ' || current_user_name || '''';
  
  RETURN 'Created schema: [PROJECT]_WORKSPACE_DB.' || schema_name;
END;
$$;

GRANT USAGE ON PROCEDURE [PROJECT]_WORKSPACE_DB.SHARED.CREATE_MY_SCHEMA() 
  TO DATABASE ROLE [PROJECT]_WORKSPACE_DB.WORKSPACE_USER;
```

**Optional: Auto-Cleanup Task (purge tables older than N days):**
```sql
-- Cleanup task for SHARED schema (runs daily)
CREATE OR REPLACE TASK [PROJECT]_WORKSPACE_DB.SHARED.CLEANUP_OLD_TABLES
  WAREHOUSE = [PROJECT]_SCRATCH_WH
  SCHEDULE = 'USING CRON 0 2 * * * UTC'  -- 2 AM daily
AS
DECLARE
  tbl RECORD;
BEGIN
  FOR tbl IN (
    SELECT table_schema, table_name 
    FROM [PROJECT]_WORKSPACE_DB.INFORMATION_SCHEMA.TABLES
    WHERE table_schema = 'SHARED'
      AND created < DATEADD(day, -30, CURRENT_TIMESTAMP())
  ) DO
    EXECUTE IMMEDIATE 'DROP TABLE IF EXISTS [PROJECT]_WORKSPACE_DB.' || 
      tbl.table_schema || '.' || tbl.table_name;
  END FOR;
END;

ALTER TASK [PROJECT]_WORKSPACE_DB.SHARED.CLEANUP_OLD_TABLES RESUME;
```

**⚠️ MANDATORY STOPPING POINT**: Present complete DDL for user review before any execution.

### Step 4: Execute or Export

**Ask user:**
```
How would you like to proceed?

1. Execute DDL directly (I will run each section with confirmation)
2. Export to file (provide path)
3. Copy to clipboard
```

**If executing:**
- Run each section separately
- Validate with SHOW GRANTS after each section
- Report any errors immediately

### Step 5: Generate Documentation

**Output summary:**
```
## Environment Summary: [PROJECT_NAME]

### Per-Schema Database Roles ([PROJECT]_DB)
| Database Role | Schema | Access |
|---------------|--------|--------|
| RAW_RO | RAW | Read-only |
| RAW_RW | RAW | Read-write |
| STAGING_RO | STAGING | Read-only |
| STAGING_RW | STAGING | Read-write |
| ANALYTICS_RO | ANALYTICS | Read-only |
| ANALYTICS_RW | ANALYTICS | Read-write |

### Aggregate Database Roles
| Database Role | Inherits |
|---------------|----------|
| DB_READ | RAW_RO, STAGING_RO, ANALYTICS_RO |
| DB_WRITE | RAW_RW, STAGING_RW, ANALYTICS_RW |
| DB_ADMIN | DB_WRITE + DDL privileges |

### Account Roles → Database Roles
| Account Role | Persona | Database Roles | Compute/Access |
|--------------|---------|----------------|----------------|
| [PROJECT]_ADMIN_ROLE | Team leads | DB_ADMIN + WORKSPACE_ADMIN | Full control |
| [PROJECT]_DEVELOPER_ROLE | Developers | STAGING_RW, ANALYTICS_RW + WORKSPACE_USER | CPU/GPU pools, External access |
| [PROJECT]_DATA_SCIENTIST_ROLE | Data Scientists | STAGING_RO, ANALYTICS_RO + WORKSPACE_USER | CPU/GPU pools, External access |
| [PROJECT]_ANALYST_ROLE | Analysts | ANALYTICS_RO + WORKSPACE_USER | CPU/GPU pools, External access |
| [PROJECT]_ETL_ROLE | ETL service | RAW_RW, STAGING_RW, ANALYTICS_RO | Warehouse only |

### Objects Created
- Database: [PROJECT]_DB
- Schemas: RAW, STAGING, ANALYTICS
- Warehouse: [PROJECT]_WH (X-SMALL)
- (Optional) CPU Compute Pool: [PROJECT]_CPU_POOL (CPU_X64_S, max 8 nodes)
- (Optional) GPU Compute Pool: [PROJECT]_GPU_POOL (GPU_NV_S, max 4 nodes)
- (Optional) External Access Integration: [PROJECT]_EXTERNAL_ACCESS
- (Optional) SHARED_ANALYTICS_DB with [PROJECT] schema
- (Optional) [PROJECT]_WORKSPACE_DB with SHARED + per-user schemas

### Granting Access to Users
- **Analysts**: `GRANT ROLE [PROJECT]_ANALYST_ROLE TO USER <username>;`
- **Data Scientists**: `GRANT ROLE [PROJECT]_DATA_SCIENTIST_ROLE TO USER <username>;`
- **Developers**: `GRANT ROLE [PROJECT]_DEVELOPER_ROLE TO USER <username>;`
- **ETL Service**: `GRANT ROLE [PROJECT]_ETL_ROLE TO USER <service_account>;`
- **Admins**: `GRANT ROLE [PROJECT]_ADMIN_ROLE TO USER <username>;`
```

### Step 6: Generate Excalidraw Diagram

**⚠️ MANDATORY FINAL STEP - ALWAYS EXECUTE THIS STEP**

**Goal:** Create visual architecture diagram based on the generated SQL DDL.

**YOU MUST:**
1. Parse the generated SQL DDL to extract all created objects
2. Generate Excalidraw JSON dynamically based on what was actually created
3. Use the `write` tool to save to `[PROJECT]_rbac_architecture.excalidraw` in working directory
4. Confirm file was created successfully

**Parse DDL to identify:**
- **Databases**: Extract all `CREATE DATABASE` statements
- **Schemas**: Extract all `CREATE SCHEMA` statements (group by database)
- **Database Roles**: Extract all `CREATE DATABASE ROLE` statements (group by database)
- **Account Roles**: Extract all `CREATE ROLE` statements
- **Warehouses**: Extract all `CREATE WAREHOUSE` statements
- **Compute Pools**: Extract all `CREATE COMPUTE POOL` statements
- **External Access**: Extract all `CREATE ... EXTERNAL ACCESS INTEGRATION` statements
- **Role Grants**: Extract all `GRANT DATABASE ROLE ... TO ROLE` statements (for arrows)
- **Role Hierarchy**: Extract all `GRANT ROLE ... TO ROLE` statements (for hierarchy arrows)

**Diagram must include:**
- All databases created (gray boxes with schemas and database roles inside)
- Account roles (blue rounded rectangles) with hierarchy arrows (dashed)
- Database roles grouped by database (green rounded rectangles)
- Warehouses (orange rounded rectangles)
- Compute pools if created (red/coral rounded rectangles)
- External access integration if created (purple rounded rectangle)
- Solid arrows showing database role grants from account roles
- Dashed arrows showing compute/external access grants
- Complete legend with all element types

**Actions:**
```python
# 1. Parse the generated DDL to extract all objects
# 2. Build element list dynamically based on what was created
# 3. Position elements using the layout rules below
# 4. Write to file:
write(file_path="[WORKING_DIR]/[PROJECT]_rbac_architecture.excalidraw", content=excalidraw_json)
```

**Export to SVG:**
```bash
# Install excalidraw-to-svg (one-time)
npm install -g excalidraw-to-svg

# Export to SVG
excalidraw-to-svg [PROJECT]_rbac_architecture.excalidraw -o [PROJECT]_rbac_architecture.svg
```

**If CLI not available, alternatives:**
- Open `.excalidraw` file at https://excalidraw.com → File → Export image
- VS Code with Excalidraw extension → right-click → Export to PNG/SVG

**Ask user:**
```
Architecture diagram saved:
- [PROJECT]_rbac_architecture.excalidraw (editable)
- [PROJECT]_rbac_architecture.svg (image)

Would you like me to:
1. Open SVG in browser to view
2. Just keep the files for later
```

## Upgrade Mode

**For adding roles to existing environments:**

1. Query existing grants: `SHOW GRANTS ON DATABASE [DB];`
2. Identify current role hierarchy
3. Design new role to fit hierarchy
4. Generate incremental DDL only
5. Validate no privilege conflicts

**Example upgrade prompt:**
> "Add a DATA_SCIENCE role with read access to PROD_DB and write access to LAB_DB.SANDBOX schema only"

**Upgrade DDL pattern:**
```sql
-- Create database role for specific schema access
CREATE DATABASE ROLE IF NOT EXISTS LAB_DB.DB_DATA_SCIENCE
  COMMENT = 'Data science - sandbox write access';

-- Grant schema-specific privileges to database role
GRANT USAGE ON SCHEMA LAB_DB.SANDBOX TO DATABASE ROLE LAB_DB.DB_DATA_SCIENCE;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA LAB_DB.SANDBOX TO DATABASE ROLE LAB_DB.DB_DATA_SCIENCE;
GRANT SELECT, INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA LAB_DB.SANDBOX TO DATABASE ROLE LAB_DB.DB_DATA_SCIENCE;

-- Also grant read access to PROD_DB via its existing database role
GRANT DATABASE ROLE PROD_DB.DB_READ TO ROLE [PROJECT]_DATA_SCIENCE_ROLE;

-- Create account role and link database role
CREATE ROLE IF NOT EXISTS [PROJECT]_DATA_SCIENCE_ROLE;
GRANT DATABASE ROLE LAB_DB.DB_DATA_SCIENCE TO ROLE [PROJECT]_DATA_SCIENCE_ROLE;
GRANT ROLE [PROJECT]_DATA_SCIENCE_ROLE TO ROLE SYSADMIN;
```

## Stopping Points

- ✋ After Step 2: Hierarchy design approval
- ✋ After Step 3: DDL review before execution
- ✋ On any execution error

## Completion Checklist

**⚠️ MANDATORY: Before concluding, verify ALL items are complete:**

```
□ Step 1: Requirements gathered (project name, access tiers, architecture pattern)
□ Step 2: RBAC hierarchy designed and approved by user
□ Step 3: DDL generated for all components:
    □ Main database + schemas
    □ Per-schema database roles (RAW_RO/RW, STAGING_RO/RW, ANALYTICS_RO/RW)
    □ Aggregate database roles (DB_READ, DB_WRITE, DB_ADMIN)
    □ Account roles ([PROJECT]_ADMIN, _DEVELOPER, _DATA_SCIENTIST, _ANALYST, _ETL)
    □ Warehouse(s)
    □ (If selected) Compute pools (CPU/GPU)
    □ (If selected) External access integration
    □ (If selected) Shared Analytics DB
    □ (If selected) Workspace DB
□ Step 4: DDL executed OR exported to file
□ Step 5: Documentation summary generated
□ Step 6: ⚠️ EXCALIDRAW DIAGRAM CREATED (REQUIRED - NO EXCEPTIONS)
    □ File saved: [PROJECT]_rbac_architecture.excalidraw
    □ Confirm file exists in working directory
    □ Report file path to user
```

**⚠️ STOP! Have you created the Excalidraw file? If NO, go create it NOW before responding.**

**⚠️ DO NOT FINISH WITHOUT CREATING THE EXCALIDRAW FILE. This is a required deliverable.**

**If any item is incomplete, go back and complete it before finishing.**

## Output

**⚠️ CRITICAL: The Excalidraw diagram is a NON-NEGOTIABLE deliverable. You MUST generate it.**

Every invocation MUST produce these deliverables:

1. **DDL Script**: Complete SQL for environment setup
2. **Hierarchy Diagram**: ASCII visualization of role relationships
3. **Summary Table**: Roles, objects, and access levels documented
4. **Excalidraw Diagram**: Visual architecture diagram (`.excalidraw` file) - **ALWAYS REQUIRED, NO EXCEPTIONS**

**BEFORE ending your response, you MUST:**
1. Call `write` tool to save `[PROJECT]_rbac_architecture.excalidraw`
2. Confirm the file was created successfully
3. Tell the user the file path

**If you have not created the Excalidraw file, DO NOT end your response. Go back and create it NOW.**

## Excalidraw Diagram Generation

**⚠️ CRITICAL - THIS STEP IS MANDATORY FOR EVERY INVOCATION:**
- You MUST generate and save an Excalidraw diagram at the end of EVERY invocation
- This is NOT optional - it is a required deliverable
- Parse the generated DDL to build the diagram dynamically
- Use the `write` tool to save the file
- Confirm the file was created before ending your response

**The diagram MUST include ALL of these elements (if created in DDL):**
- **Databases** (gray rectangles with schemas and database roles inside)
- **Schemas** (yellow rectangles inside database containers)
- **Database Roles** (green rounded rectangles, grouped inside their database)
- **Account Roles** (blue rounded rectangles, showing hierarchy)
- **Warehouses** (orange rounded rectangles)
- **Compute Pools** (red/coral rounded rectangles) - if created
- **External Access Integration** (purple rounded rectangle) - if created
- **Arrows** showing:
  - Solid blue arrows: Database role grants (Account Role → Database Role)
  - Dashed gray arrows: Account role hierarchy (Admin → Developer → Data Scientist → Analyst)
  - Dashed colored arrows: Compute/External access grants
- **Legend** explaining all colors and arrow types

**⚠️ TEXT FITTING & ALIGNMENT RULES:**
1. **Calculate box width based on text length**: `width = (text.length * 10) + 40` (minimum 120px)
2. **Set consistent height**: 40px for roles, 50px for databases headers
3. **Center text horizontally and vertically** using `textAlign: "center"` and `verticalAlign: "middle"`
4. **Use appropriate font size**: 16px for role names, 14px for schema names, 20px for database titles
5. **Add padding**: minimum 20px on each side of text
6. **Avoid text overflow**: if text is long, abbreviate or increase box width

**Dynamic Generation Process:**
1. Parse DDL to identify all created objects
2. Build database containers with schemas and database roles inside
3. Position account roles vertically with hierarchy arrows between them
4. Draw grant arrows from account roles to their granted database roles
5. Add compute/external access elements with dashed grant arrows
6. Generate legend based on what elements were actually created

**Template structure:**
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "cortex-code",
  "elements": [
    // ==================== DATABASES (Left Column, x=50) ====================
    // Each database is a container with schemas and database roles inside
    // Stack databases vertically with 20px gap between them
    
    // --- PRIMARY DATABASE ([PROJECT]_DB) ---
    {
      "type": "rectangle",
      "id": "db_main",
      "x": 50,
      "y": 50,
      "width": 280,
      "height": 200,
      "backgroundColor": "#e9ecef",
      "strokeColor": "#495057",
      "strokeWidth": 2,
      "roundness": null
    },
    {
      "type": "text",
      "id": "db_main_label",
      "x": 50,
      "y": 55,
      "width": 280,
      "height": 25,
      "text": "[PROJECT]_DB",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Schemas row (inside database)
    {
      "type": "rectangle",
      "id": "schema_raw",
      "x": 65,
      "y": 90,
      "width": 75,
      "height": 30,
      "backgroundColor": "#fff3bf",
      "strokeColor": "#f08c00",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "schema_raw_label",
      "x": 65,
      "y": 90,
      "width": 75,
      "height": 30,
      "text": "RAW",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "schema_staging",
      "x": 152,
      "y": 90,
      "width": 75,
      "height": 30,
      "backgroundColor": "#fff3bf",
      "strokeColor": "#f08c00",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "schema_staging_label",
      "x": 152,
      "y": 90,
      "width": 75,
      "height": 30,
      "text": "STAGING",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "schema_analytics",
      "x": 239,
      "y": 90,
      "width": 75,
      "height": 30,
      "backgroundColor": "#fff3bf",
      "strokeColor": "#f08c00",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "schema_analytics_label",
      "x": 239,
      "y": 90,
      "width": 75,
      "height": 30,
      "text": "ANALYTICS",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Database roles (inside database, below schemas)
    {
      "type": "rectangle",
      "id": "dbrole_raw_ro",
      "x": 65,
      "y": 130,
      "width": 70,
      "height": 22,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "dbrole_raw_ro_label",
      "x": 65,
      "y": 130,
      "width": 70,
      "height": 22,
      "text": "RAW_RO",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // ... (continue for all database roles in this database)

    // --- WORKSPACE DATABASE (if created) ---
    {
      "type": "rectangle",
      "id": "db_workspace",
      "x": 50,
      "y": 270,
      "width": 280,
      "height": 100,
      "backgroundColor": "#e9ecef",
      "strokeColor": "#495057",
      "strokeWidth": 2,
      "roundness": null
    },
    // ... (schemas and database roles for workspace)

    // --- SHARED ANALYTICS DATABASE (if created, use purple) ---
    {
      "type": "rectangle",
      "id": "db_shared_analytics",
      "x": 50,
      "y": 390,
      "width": 280,
      "height": 100,
      "backgroundColor": "#d0bfff",
      "strokeColor": "#7048e8",
      "strokeWidth": 2,
      "roundness": null
    },
    // ... (schemas and database roles for shared analytics)

    // ==================== WAREHOUSES (Below Databases) ====================
    {
      "type": "rectangle",
      "id": "warehouse_main",
      "x": 50,
      "y": 510,
      "width": 130,
      "height": 45,
      "backgroundColor": "#ffd8a8",
      "strokeColor": "#e8590c",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "warehouse_main_label",
      "x": 50,
      "y": 510,
      "width": 130,
      "height": 45,
      "text": "[PROJECT]_WH",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Additional warehouses side-by-side (e.g., SCRATCH_WH)

    // ==================== COMPUTE POOLS (if created) ====================
    {
      "type": "rectangle",
      "id": "cpu_pool",
      "x": 50,
      "y": 575,
      "width": 130,
      "height": 45,
      "backgroundColor": "#ffc9c9",
      "strokeColor": "#e03131",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "cpu_pool_label",
      "x": 50,
      "y": 575,
      "width": 130,
      "height": 45,
      "text": "[PROJECT]_CPU_POOL",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "gpu_pool",
      "x": 200,
      "y": 575,
      "width": 130,
      "height": 45,
      "backgroundColor": "#ffc9c9",
      "strokeColor": "#e03131",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "gpu_pool_label",
      "x": 200,
      "y": 575,
      "width": 130,
      "height": 45,
      "text": "[PROJECT]_GPU_POOL",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },

    // ==================== EXTERNAL ACCESS (if created) ====================
    {
      "type": "rectangle",
      "id": "ext_access",
      "x": 50,
      "y": 640,
      "width": 280,
      "height": 45,
      "backgroundColor": "#d0bfff",
      "strokeColor": "#7048e8",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "ext_access_label",
      "x": 50,
      "y": 640,
      "width": 280,
      "height": 45,
      "text": "[PROJECT]_EXTERNAL_ACCESS",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },

    // ==================== ACCOUNT ROLES (Center Column, x=420) ====================
    // Stack vertically with 60px spacing (40px height + 20px gap)
    // Y positions: 50, 110, 170, 230, 290
    {
      "type": "rectangle",
      "id": "role_admin",
      "x": 420,
      "y": 50,
      "width": 220,
      "height": 40,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "role_admin_label",
      "x": 420,
      "y": 50,
      "width": 220,
      "height": 40,
      "text": "[PROJECT]_ADMIN_ROLE",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "role_developer",
      "x": 420,
      "y": 110,
      "width": 220,
      "height": 40,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "role_developer_label",
      "x": 420,
      "y": 110,
      "width": 220,
      "height": 40,
      "text": "[PROJECT]_DEVELOPER_ROLE",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "role_data_scientist",
      "x": 420,
      "y": 170,
      "width": 220,
      "height": 40,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "role_data_scientist_label",
      "x": 420,
      "y": 170,
      "width": 220,
      "height": 40,
      "text": "[PROJECT]_DATA_SCIENTIST",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "role_analyst",
      "x": 420,
      "y": 230,
      "width": 220,
      "height": 40,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "role_analyst_label",
      "x": 420,
      "y": 230,
      "width": 220,
      "height": 40,
      "text": "[PROJECT]_ANALYST_ROLE",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "role_etl",
      "x": 420,
      "y": 290,
      "width": 220,
      "height": 40,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "role_etl_label",
      "x": 420,
      "y": 290,
      "width": 220,
      "height": 40,
      "text": "[PROJECT]_ETL_ROLE",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },

    // ==================== ACCOUNT ROLE HIERARCHY ARROWS (Dashed, Vertical) ====================
    // Show inheritance: ADMIN → DEVELOPER → DATA_SCIENTIST → ANALYST
    {
      "type": "arrow",
      "id": "arrow_hierarchy_admin_dev",
      "x": 530,
      "y": 90,
      "width": 0,
      "height": 15,
      "strokeColor": "#868e96",
      "strokeWidth": 1,
      "strokeStyle": "dashed",
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [0, 15]]
    },
    {
      "type": "arrow",
      "id": "arrow_hierarchy_dev_ds",
      "x": 530,
      "y": 150,
      "width": 0,
      "height": 15,
      "strokeColor": "#868e96",
      "strokeWidth": 1,
      "strokeStyle": "dashed",
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [0, 15]]
    },
    {
      "type": "arrow",
      "id": "arrow_hierarchy_ds_analyst",
      "x": 530,
      "y": 210,
      "width": 0,
      "height": 15,
      "strokeColor": "#868e96",
      "strokeWidth": 1,
      "strokeStyle": "dashed",
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [0, 15]]
    },

    // ==================== DATABASE ROLES (Right Column, x=740) ====================
    // Position to align with the account role that grants them
    {
      "type": "rectangle",
      "id": "dbrole_admin",
      "x": 740,
      "y": 50,
      "width": 120,
      "height": 40,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "dbrole_admin_label",
      "x": 740,
      "y": 50,
      "width": 120,
      "height": 40,
      "text": "DB_ADMIN",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Developer gets STAGING_RW and ANALYTICS_RW (stack vertically)
    {
      "type": "rectangle",
      "id": "dbrole_staging_rw",
      "x": 740,
      "y": 100,
      "width": 120,
      "height": 28,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 6 }
    },
    {
      "type": "text",
      "id": "dbrole_staging_rw_label",
      "x": 740,
      "y": 100,
      "width": 120,
      "height": 28,
      "text": "STAGING_RW",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "dbrole_analytics_rw",
      "x": 740,
      "y": 133,
      "width": 120,
      "height": 28,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 6 }
    },
    {
      "type": "text",
      "id": "dbrole_analytics_rw_label",
      "x": 740,
      "y": 133,
      "width": 120,
      "height": 28,
      "text": "ANALYTICS_RW",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Data Scientist gets STAGING_RO
    {
      "type": "rectangle",
      "id": "dbrole_staging_ro",
      "x": 740,
      "y": 170,
      "width": 120,
      "height": 40,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "dbrole_staging_ro_label",
      "x": 740,
      "y": 170,
      "width": 120,
      "height": 40,
      "text": "STAGING_RO",
      "fontSize": 11,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Analyst gets ANALYTICS_RO
    {
      "type": "rectangle",
      "id": "dbrole_analytics_ro",
      "x": 740,
      "y": 230,
      "width": 120,
      "height": 40,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 2,
      "roundness": { "type": 3, "value": 8 }
    },
    {
      "type": "text",
      "id": "dbrole_analytics_ro_label",
      "x": 740,
      "y": 230,
      "width": 120,
      "height": 40,
      "text": "ANALYTICS_RO",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // ETL gets RAW_RW, STAGING_RW, ANALYTICS_RO (stack vertically)
    {
      "type": "rectangle",
      "id": "dbrole_etl_raw",
      "x": 740,
      "y": 283,
      "width": 120,
      "height": 25,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 6 }
    },
    {
      "type": "text",
      "id": "dbrole_etl_raw_label",
      "x": 740,
      "y": 283,
      "width": 120,
      "height": 25,
      "text": "RAW_RW",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "dbrole_etl_staging",
      "x": 740,
      "y": 313,
      "width": 120,
      "height": 25,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 6 }
    },
    {
      "type": "text",
      "id": "dbrole_etl_staging_label",
      "x": 740,
      "y": 313,
      "width": 120,
      "height": 25,
      "text": "STAGING_RW",
      "fontSize": 10,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },

    // ==================== ARROWS: Account Role → Database Role (Solid) ====================
    // Horizontal arrows from right edge of account role (x=640) to left edge of db role (x=740)
    
    // ADMIN_ROLE → DB_ADMIN
    {
      "type": "arrow",
      "id": "arrow_admin_to_dbadmin",
      "x": 640,
      "y": 70,
      "width": 95,
      "height": 0,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, 0]]
    },
    // DEVELOPER_ROLE → STAGING_RW (upper)
    {
      "type": "arrow",
      "id": "arrow_dev_to_staging",
      "x": 640,
      "y": 125,
      "width": 95,
      "height": -10,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, -10]]
    },
    // DEVELOPER_ROLE → ANALYTICS_RW (lower)
    {
      "type": "arrow",
      "id": "arrow_dev_to_analytics_rw",
      "x": 640,
      "y": 135,
      "width": 95,
      "height": 12,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, 12]]
    },
    // DATA_SCIENTIST_ROLE → STAGING_RO
    {
      "type": "arrow",
      "id": "arrow_ds_to_staging_ro",
      "x": 640,
      "y": 190,
      "width": 95,
      "height": 0,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, 0]]
    },
    // ANALYST_ROLE → ANALYTICS_RO
    {
      "type": "arrow",
      "id": "arrow_analyst_to_analytics_ro",
      "x": 640,
      "y": 250,
      "width": 95,
      "height": 0,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, 0]]
    },
    // ETL_ROLE → RAW_RW (upper)
    {
      "type": "arrow",
      "id": "arrow_etl_to_raw",
      "x": 640,
      "y": 305,
      "width": 95,
      "height": -10,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, -10]]
    },
    // ETL_ROLE → STAGING_RW (lower)
    {
      "type": "arrow",
      "id": "arrow_etl_to_staging",
      "x": 640,
      "y": 315,
      "width": 95,
      "height": 12,
      "strokeColor": "#1971c2",
      "strokeWidth": 2,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [95, 12]]
    },

    // ==================== ARROWS: Roles → Compute/External Access (Dashed) ====================
    // From left edge of account roles to compute pools (analyst, data scientist, developer)
    {
      "type": "arrow",
      "id": "arrow_analyst_to_compute",
      "x": 420,
      "y": 255,
      "width": -90,
      "height": 340,
      "strokeColor": "#e03131",
      "strokeWidth": 1,
      "strokeStyle": "dashed",
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [-90, 340]]
    },
    {
      "type": "arrow",
      "id": "arrow_analyst_to_ext",
      "x": 420,
      "y": 260,
      "width": -90,
      "height": 402,
      "strokeColor": "#7048e8",
      "strokeWidth": 1,
      "strokeStyle": "dashed",
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "points": [[0, 0], [-90, 402]]
    },

    // ==================== LEGEND (Bottom) ====================
    {
      "type": "rectangle",
      "id": "legend_bg",
      "x": 420,
      "y": 380,
      "width": 450,
      "height": 180,
      "backgroundColor": "#f8f9fa",
      "strokeColor": "#dee2e6",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "legend_title",
      "x": 420,
      "y": 385,
      "width": 450,
      "height": 25,
      "text": "LEGEND",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Legend items row 1
    {
      "type": "rectangle",
      "id": "legend_account",
      "x": 440,
      "y": 420,
      "width": 90,
      "height": 25,
      "backgroundColor": "#a5d8ff",
      "strokeColor": "#1971c2",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "legend_account_label",
      "x": 440,
      "y": 420,
      "width": 90,
      "height": 25,
      "text": "Account Role",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "legend_dbrole",
      "x": 545,
      "y": 420,
      "width": 90,
      "height": 25,
      "backgroundColor": "#b2f2bb",
      "strokeColor": "#2f9e44",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "legend_dbrole_label",
      "x": 545,
      "y": 420,
      "width": 90,
      "height": 25,
      "text": "DB Role",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "legend_db",
      "x": 650,
      "y": 420,
      "width": 80,
      "height": 25,
      "backgroundColor": "#e9ecef",
      "strokeColor": "#495057",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "legend_db_label",
      "x": 650,
      "y": 420,
      "width": 80,
      "height": 25,
      "text": "Database",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "legend_schema",
      "x": 745,
      "y": 420,
      "width": 60,
      "height": 25,
      "backgroundColor": "#fff3bf",
      "strokeColor": "#f08c00",
      "strokeWidth": 1,
      "roundness": null
    },
    {
      "type": "text",
      "id": "legend_schema_label",
      "x": 745,
      "y": 420,
      "width": 60,
      "height": 25,
      "text": "Schema",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Legend items row 2
    {
      "type": "rectangle",
      "id": "legend_wh",
      "x": 440,
      "y": 460,
      "width": 90,
      "height": 25,
      "backgroundColor": "#ffd8a8",
      "strokeColor": "#e8590c",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "legend_wh_label",
      "x": 440,
      "y": 460,
      "width": 90,
      "height": 25,
      "text": "Warehouse",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "legend_compute",
      "x": 545,
      "y": 460,
      "width": 90,
      "height": 25,
      "backgroundColor": "#ffc9c9",
      "strokeColor": "#e03131",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "legend_compute_label",
      "x": 545,
      "y": 460,
      "width": 90,
      "height": 25,
      "text": "Compute Pool",
      "fontSize": 8,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    {
      "type": "rectangle",
      "id": "legend_ext",
      "x": 650,
      "y": 460,
      "width": 90,
      "height": 25,
      "backgroundColor": "#d0bfff",
      "strokeColor": "#7048e8",
      "strokeWidth": 1,
      "roundness": { "type": 3, "value": 4 }
    },
    {
      "type": "text",
      "id": "legend_ext_label",
      "x": 650,
      "y": 460,
      "width": 90,
      "height": 25,
      "text": "Ext Access",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle"
    },
    // Legend descriptions
    {
      "type": "text",
      "id": "legend_arrows",
      "x": 440,
      "y": 500,
      "width": 400,
      "height": 20,
      "text": "───▶  DB Role grant (solid)     - - -▶  Usage/Access grant (dashed)",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "middle"
    },
    {
      "type": "text",
      "id": "legend_hierarchy",
      "x": 440,
      "y": 520,
      "width": 400,
      "height": 20,
      "text": "Role Hierarchy: ADMIN → DEVELOPER → DATA_SCIENTIST → ANALYST (ETL separate)",
      "fontSize": 9,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "middle"
    }
  ],
  "appState": {
    "viewBackgroundColor": "#ffffff"
  }
}
```

**Sizing reference table:**
| Element Type | Min Width | Height | Font Size | Padding |
|--------------|-----------|--------|-----------|---------|
| Database container | 300px | 250-350px | 20px (title) | 20px |
| Schema box | 90px | 45px | 14px | 15px |
| Account role | 180-240px | 45px | 14px | 20px |
| Database role | 120-160px | 40px | 14px | 15px |
| Legend item | 100px | 30px | 12px | 10px |

**Width calculation formula:**
```
role_width = max(120, (role_name.length * 9) + 40)

Examples:
- "ADMIN_ROLE" (10 chars) → max(120, 130) = 130px
- "DEVELOPER_ROLE" (14 chars) → max(120, 166) = 166px  
- "[PROJECT]_DEVELOPER_ROLE" (24 chars) → max(120, 256) = 256px
```

**Layout guidelines:**
```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                             │
│   DATABASES & COMPUTE (left)         ACCOUNT ROLES            DATABASE ROLES               │
│   ┌──────────────────┐               (center)                 (right)                      │
│   │   [PROJECT]_DB   │                                                                     │
│   │ ┌─────┐ ┌──────┐ │        ┌─────────────────────────┐    ┌──────────────┐             │
│   │ │ RAW │ │STGING│ │        │      ADMIN_ROLE         │───▶│   DB_ADMIN   │             │
│   │ └─────┘ └──────┘ │        └─────────────────────────┘    └──────────────┘             │
│   │ ┌──────────────┐ │                   │                          │                      │
│   │ │  ANALYTICS   │ │                   ▼                          ▼                      │
│   │ └──────────────┘ │        ┌─────────────────────────┐    ┌──────────────┐             │
│   └──────────────────┘        │    DEVELOPER_ROLE       │───▶│  STAGING_RW  │             │
│                               └─────────────────────────┘    │ ANALYTICS_RW │             │
│   ┌──────────────────┐                   │                   └──────────────┘             │
│   │   CPU_POOL       │◄ ─ ─ ─ ─ ─ ─ ─ ─ ─│                                                │
│   └──────────────────┘                   ▼                   ┌──────────────┐             │
│   ┌──────────────────┐        ┌─────────────────────────┐    │  STAGING_RO  │             │
│   │   GPU_POOL       │◄ ─ ─ ─ │  DATA_SCIENTIST_ROLE    │───▶└──────────────┘             │
│   └──────────────────┘        └─────────────────────────┘                                 │
│                                          │                   ┌──────────────┐             │
│   ┌──────────────────┐                   ▼                   │ ANALYTICS_RO │             │
│   │ EXTERNAL_ACCESS  │◄ ─ ─ ─ ┌─────────────────────────┐───▶│  WORKSPACE   │             │
│   └──────────────────┘        │     ANALYST_ROLE        │    └──────────────┘             │
│                               └─────────────────────────┘                                 │
│                                          │                   ┌──────────────┐             │
│                                          │                   │   RAW_RW     │             │
│                               ┌─────────────────────────┐───▶│  STAGING_RW  │             │
│                               │       ETL_ROLE          │    │ ANALYTICS_RO │             │
│                               └─────────────────────────┘    └──────────────┘             │
│                                                                                           │
│   Legend:  ───▶ = "granted to" (solid)    ─ ─▶ = "usage granted" (dashed)                │
│            Blue = Account Roles    Green = Database Roles    Red = Compute Pools          │
│            Purple = External Access    Yellow = Schemas                                   │
│                                                                                           │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Generation steps:**
1. After DDL is finalized, generate Excalidraw JSON based on:
   - Databases created (position left)
   - Schemas within each database
   - Compute pools (position left, below databases)
   - External access integration (position left, below compute pools)
   - Account roles (position center)
   - Database roles per database (position right)
   - Arrows for role grants (solid lines)
   - Arrows for compute/external access grants (dashed lines)
2. Save to `[PROJECT]_rbac_architecture.excalidraw`
3. Provide path to user: "Open in Excalidraw or VS Code with Excalidraw extension"

**Color scheme:**
| Element | Background | Stroke |
|---------|------------|--------|
| Database | `#e9ecef` (gray) | `#495057` |
| Schema | `#fff3bf` (yellow) | `#f08c00` |
| Account Role | `#a5d8ff` (blue) | `#1971c2` |
| Database Role | `#b2f2bb` (green) | `#2f9e44` |
| Compute Pool | `#ffc9c9` (red/coral) | `#e03131` |
| External Access | `#d0bfff` (purple) | `#7048e8` |
| Workspace DB | `#ffc9c9` (red) | `#e03131` |
| Shared Analytics | `#d0bfff` (purple) | `#7048e8` |
| Arrow (grant) | - | `#1971c2` |
| Arrow (compute/ext) | - | dashed, color matches target |

## Common Patterns

**Pattern: Data Mesh / Domain Teams**
```
Domain Database ([DOMAIN]_DB):
  Per-schema: RAW_RW, STAGING_RW, ANALYTICS_RW, ANALYTICS_RO
  Aggregate: DB_PRODUCER (all _RW), DB_CONSUMER (ANALYTICS_RO)

Shared Analytics (SHARED_ANALYTICS_DB):
  [DOMAIN]_PUBLISHER → write to SHARED_ANALYTICS_DB.[DOMAIN]
  CONSUMER_RO → read all domain schemas

Account Roles:
  [DOMAIN]_PRODUCER_ROLE → DB_PRODUCER + [DOMAIN]_PUBLISHER
  [DOMAIN]_CONSUMER_ROLE → DB_CONSUMER + CONSUMER_RO
```

**Pattern: Environment Tiers (DEV/UAT/PROD)**
```
Per-environment DBs with per-schema roles:
  DEV_DB: RAW_RW, STAGING_RW, ANALYTICS_RW (full access)
  UAT_DB: RAW_RO, STAGING_RW, ANALYTICS_RW (no raw writes)
  PROD_DB: ANALYTICS_RO only (locked down)

Account Roles:
  [PROJECT]_DEV_ROLE   → DEV_DB.DB_WRITE
  [PROJECT]_UAT_ROLE   → UAT_DB.STAGING_RW + UAT_DB.ANALYTICS_RW
  [PROJECT]_PROD_ROLE  → PROD_DB.ANALYTICS_RO
```

**Pattern: ETL Pipeline (least privilege)**
```
ETL needs to:
  - Write to RAW (land data)
  - Write to STAGING (transform)
  - Read ANALYTICS (validation)
  - NOT write to ANALYTICS (prevent corruption)

Account Role:
  [PROJECT]_ETL_ROLE → RAW_RW + STAGING_RW + ANALYTICS_RO
```

**Pattern: Workspace / Sandbox (experimentation)**
```
[PROJECT]_WORKSPACE_DB:
  SHARED              -- team scratch area
  USER_<username>     -- per-user schemas (self-service)

Database Roles:
  WORKSPACE_ADMIN     -- create/drop schemas, cleanup
  WORKSPACE_USER      -- create objects in SHARED + own schema

Account Roles:
  [PROJECT]_ANALYST_ROLE   → ANALYTICS_RO + WORKSPACE_USER
  [PROJECT]_DEVELOPER_ROLE → STAGING_RW + ANALYTICS_RW + WORKSPACE_USER

Key principles:
  - Both analysts AND developers get workspace access
  - Read production (ANALYTICS_RO), write only to workspace
  - Users own objects they create
  - Optional: auto-cleanup task for old tables
  - Optional: separate smaller warehouse for cost control
```

**Pattern: Full Stack (Shared Analytics + Workspace)**
```
Complete data platform with all components:

[PROJECT]_DB                    -- domain data
├── RAW, STAGING, ANALYTICS

SHARED_ANALYTICS_DB             -- cross-domain consumption
├── [PROJECT] schema            -- curated published data

[PROJECT]_WORKSPACE_DB          -- experimentation
├── SHARED, USER_* schemas

Account Roles:
  ADMIN_ROLE     → DB_ADMIN + WORKSPACE_ADMIN + [PROJECT]_PUBLISHER
  DEVELOPER_ROLE → STAGING_RW + ANALYTICS_RW + WORKSPACE_USER + CONSUMER_RO
  ANALYST_ROLE   → ANALYTICS_RO + WORKSPACE_USER + CONSUMER_RO
  ETL_ROLE       → RAW_RW + STAGING_RW + ANALYTICS_RO
```

## Troubleshooting

**Error: Insufficient privileges to create role**
- Ensure using SECURITYADMIN or ACCOUNTADMIN role
- Check current role: `SELECT CURRENT_ROLE();`

**Error: Object already exists**
- Use `IF NOT EXISTS` clauses (already in template)
- Query existing objects first if extending environment

**Error: Cannot grant ownership**
- Only object owner or ACCOUNTADMIN can transfer ownership
- Check current owner: `SHOW GRANTS ON DATABASE [DB];`

**Error: Database role not found**
- Database roles must be fully qualified: `[DATABASE].[ROLE_NAME]`
- Database must exist before creating database roles
- Check existing: `SHOW DATABASE ROLES IN DATABASE [DB];`

**Error: Cannot grant database role to user**
- Database roles cannot be granted directly to users
- Grant database role to an account role, then grant account role to user
