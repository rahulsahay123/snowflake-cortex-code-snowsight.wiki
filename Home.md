<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏠 Snowflake Cortex Code Demo — Wiki</h1>
<p>Welcome to the official wiki for the <strong>snowflake-cortex-code-snowsight</strong> demo repository.</p>
<hr>
<h2>📌 Quick Navigation</h2>

Section | Description
-- | --
What is Cortex Code? | Overview of the tool
Demo Architecture | How the demo is structured
Prompt Guide | How to write effective Cortex Code prompts
Block by Block Walkthrough | Detailed steps with prompts and outputs
dbt Pipeline | Full dbt setup guide
Key Learnings | Insights and best practices
FAQ | Common questions
Known Limitations | Honest limitations of Cortex Code


<hr>
<p><em>Last updated: February 2026</em>
<em>Author: Rahul Sahay</em></p></body></html><!--EndFragment-->
</body>
</html># 🏠 Snowflake Cortex Code Demo — Wiki

Welcome to the official wiki for the **snowflake-cortex-code-snowsight** demo repository.

---

## 📌 Quick Navigation

| Section | Description |
|---|---|
| [[What is Cortex Code?](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#what-is-cortex-code)](#what-is-cortex-code) | Overview of the tool |
| [[Demo Architecture](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#demo-architecture)](#demo-architecture) | How the demo is structured |
| [[Prompt Guide](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#prompt-guide)](#prompt-guide) | How to write effective Cortex Code prompts |
| [[Block by Block Walkthrough](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#block-by-block-walkthrough)](#block-by-block-walkthrough) | Detailed steps with prompts and outputs |
| [[dbt Pipeline](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#dbt-pipeline)](#dbt-pipeline) | Full dbt setup guide |
| [[Key Learnings](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#key-learnings)](#key-learnings) | Insights and best practices |
| [[FAQ](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#faq)](#faq) | Common questions |
| [[Known Limitations](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#known-limitations)](#known-limitations) | Honest limitations of Cortex Code |

---

## What is Cortex Code?

Snowflake Cortex Code is an AI-driven intelligent agent built natively into Snowflake. It is accessible directly from Snowsight — no external tools, no context switching.

**Key capabilities used in this demo:**
- Natural language to SQL generation
- Schema and catalog awareness — knows your tables, columns and relationships
- dbt model generation
- YAML config file generation
- Context-aware suggestions based on active worksheet

**Powered by:** Claude 4.5 / 4.6 (Anthropic) via Snowflake Cortex Cross-region inference.

---

## Demo Architecture

```
SNOWFLAKE_SAMPLE_DATA.TPCH_SF1 (Source)
            │
            ▼
   Cortex Code in Snowsight
            │
    ┌───────┴────────┐
    │                │
    ▼                ▼
  SQL Queries    dbt Pipeline
    │                │
    ▼                ▼
Business         DBT_TPCH_ANALYTICS
Analysis              │
                 ┌────┴─────┐
                 ▼          ▼
           stg_orders   int_orders_enriched
                              │
                              ▼
                  mart_revenue_by_segment
```

---

## Prompt Guide

### Best Practices for Writing Cortex Code Prompts

**1. Set context first — always**
Before any query, set role, warehouse, database and schema explicitly. This avoids ambiguity and reduces token usage.

**2. Use business language, not technical language**
Describe what you want, not how to get it. Let Cortex figure out the columns and joins.

✅ Good: *"Find suppliers with the most delayed shipments and their country"*
❌ Bad: *"SELECT S_NAME, N_NAME FROM SUPPLIER JOIN NATION..."*

**3. Specify output format**
Tell Cortex how you want results ordered, limited and formatted.

**4. Use INFORMATION_SCHEMA instruction for metadata queries**
Always add *"Use INFORMATION_SCHEMA to avoid full table scans"* for discovery queries.

**5. One prompt, one task**
Keep prompts focused. Don't ask Cortex to do 5 things in one prompt — results are better when tasks are scoped.

**6. For dbt — reference your config files explicitly**
Tell Cortex which files to refer to: *"Refer to sources.yml in models/staging/ folder"*

---

## Block by Block Walkthrough

### Block 0 — Context Setting
**Prompt:**
> *"Before I begin, set my working context: role = ACCOUNTADMIN, warehouse = COMPUTE_WH, database = SNOWFLAKE_SAMPLE_DATA, schema = TPCH_SF1. Confirm each step."*

**SQL Generated:**
```sql
USE ROLE ACCOUNTADMIN;
USE WAREHOUSE COMPUTE_WH;
USE DATABASE SNOWFLAKE_SAMPLE_DATA;
USE SCHEMA TPCH_SF1;
```

---

### Block 1 — Table Discovery
**Prompt:**
> *"How many tables are in the TPCH_SF1 schema? Show me the record count for each table in a single query, ordered by row count descending."*

**Key Insight:** Cortex used INFORMATION_SCHEMA.TABLES — pre-computed row counts, zero table scans, near zero cost.

---

### Block 2 — Object Inventory
**Prompt:**
> *"In the current schema TPCH_SF1, show me the count of user defined views, functions and stored procedures grouped by object type in a single query."*

**Output:** All 3 object types = 0. Clean slate.

---

### Block 3 — Documentation Check
**Prompt:**
> *"Check if any tables or columns in TPCH_SF1 have comments or descriptions defined. Show table name, column name and the comment in a single query."*

**Output:** Zero rows. No documentation exists.

---

### Block 4 — Data Dictionary
**Prompt:**
> *"Generate a complete data dictionary for all tables in TPCH_SF1 schema showing table name, column name, data type, nullable flag, ordinal position and a business description for each column. Use INFORMATION_SCHEMA for structure and your knowledge of the TPCH data model to generate meaningful business descriptions. Cover all 8 tables. Order by table name and ordinal position."*

**Key Insight:** Cortex used column naming conventions (C_, O_, L_ prefixes) to generate accurate business descriptions. Naming convention = AI readiness.

---

### Block 5 — Data Profiling
**Prompt:**
> *"Profile the ORDERS table in TPCH_SF1 schema using a single query. For each column show: column name, data type, total row count, null count, null percentage, distinct value count. For numeric columns additionally show min, max and average. For date columns show earliest and latest date. Use INFORMATION_SCHEMA to dynamically pick up column metadata — do not hardcode column names. Round all decimals to 2 places."*

---

### Block 6 — Business Analysis

**Query 1 — Revenue by Market Segment and Region:**
> *"From the TPCH_SF1 schema, calculate net revenue after discounts by customer market segment and geographical region. Use the most relevant tables and columns automatically. Show total revenue and order count per segment and region. Order by revenue descending."*

**Query 2 — Delayed Shipments:**
> *"From the TPCH_SF1 schema, find suppliers with the most delayed shipments — where actual receipt was later than the committed delivery date. Show supplier name, their country, number of delayed shipments and average delay in days. Use the most relevant tables and columns automatically. Limit to top 10."*

**Query 3 — Margin Analysis:**
> *"From the TPCH_SF1 schema, compare supply cost against retail price for parts grouped by part type and brand. Calculate the margin percentage between retail and supply cost. Use the most relevant tables and columns automatically. Show top 10 by margin percentage."*

---

## dbt Pipeline

### Project Structure
```
testdbt/
├── models/
│   ├── staging/
│   │   ├── sources.yml
│   │   └── stg_orders.sql
│   ├── intermediate/
│   │   └── int_orders_enriched.sql
│   └── mart/
│       └── mart_revenue_by_segment.sql
├── dbt_project.yml
├── profiles.yml
└── packages.yml
```

### Config Files

**profiles.yml** — Snowflake connection using oauth (inherits active Snowsight session)
**dbt_project.yml** — Project config with 3 layer materialization strategy
**sources.yml** — Source definitions pointing to SNOWFLAKE_SAMPLE_DATA.TPCH_SF1

### Model DAG
```
stg_orders → int_orders_enriched → mart_revenue_by_segment
```

### Run Command
```
dbt run
```
**Result:** PASS=3 WARN=0 ERROR=0 SKIP=0 TOTAL=3

---

## Key Learnings

**1. Naming Convention is AI Readiness**
Column prefixes like `C_`, `O_`, `L_` helped Cortex generate accurate business descriptions without any manual input. In real environments, poor naming conventions will limit Cortex's ability to understand context.

**2. INFORMATION_SCHEMA is Your Friend**
Always prefer INFORMATION_SCHEMA for metadata queries. No warehouse compute needed, instant results, works at any scale.

**3. Business Language Unlocks Catalog Awareness**
Describing requirements in business terms (not SQL terms) forces Cortex to use its catalog knowledge — picking the right tables, the right columns, the right joins automatically.

**4. Data Dictionary Approach has Scale Limitations**
The CASE WHEN approach for business descriptions works for small schemas (under 100 tables). For larger schemas, use `SNOWFLAKE.CORTEX.COMPLETE()` to generate descriptions row by row from a metadata table.

**5. dbt in Snowsight — profiles.yml needs account**
Even with oauth authentication, Snowflake requires the `account` field in profiles.yml. Use `SELECT CURRENT_ACCOUNT()` to get your account identifier.

**6. Human in the Loop Always**
Cortex Code accelerates — it does not replace. Always review generated SQL before running, especially for complex joins and aggregations.

---

## FAQ

**Q: Is Cortex Code free?**
A: Cortex Code in Snowsight is currently free of charge. CLI version is billed on token consumption.

**Q: Does Cortex Code work with my own tables?**
A: Yes — Cortex reads your schema metadata from Snowflake Horizon Catalog. The richer your metadata (comments, tags, descriptions), the better the output.

**Q: Can I use Cortex Code without ACCOUNTADMIN?**
A: Yes — ACCOUNTADMIN is used here for demo simplicity. Any role with appropriate schema access will work.

**Q: Why did Cortex generate wrong SQL sometimes?**
A: Cortex is an AI agent — it can make mistakes, especially with Snowflake-specific syntax. Always review output and use the Fix feature when errors occur.

**Q: Can Cortex Code create actual dbt project folder structures?**
A: Not in Snowsight — it can only generate SQL and YAML content. Use Cortex Code CLI for local file system operations.

---

## Known Limitations

| Limitation | Workaround |
|---|---|
| Cannot create local file structures in Snowsight | Use CLI for folder/file creation |
| CASE WHEN data dictionary not scalable for large schemas | Use CORTEX.COMPLETE() for large schemas |
| dbt source() macro requires sources.yml in correct location | Place sources.yml inside models/ folder |
| Snowflake shared databases (like SNOWFLAKE_SAMPLE_DATA) don't allow view creation | Use a separate target database |
| Cortex may generate MySQL/PostgreSQL syntax occasionally | Review and fix — use Cortex Fix feature |

---

*Last updated: February 2026*
*Author: Rahul Sahay*<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏠 Snowflake Cortex Code Demo — Wiki</h1>
<p>Welcome to the official wiki for the <strong>snowflake-cortex-code-snowsight</strong> demo repository.</p>
<hr>
<h2>📌 Quick Navigation</h2>

Section | Description
-- | --
What is Cortex Code? | Overview of the tool
Demo Architecture | How the demo is structured
Prompt Guide | How to write effective Cortex Code prompts
Block by Block Walkthrough | Detailed steps with prompts and outputs
dbt Pipeline | Full dbt setup guide
Key Learnings | Insights and best practices
FAQ | Common questions
Known Limitations | Honest limitations of Cortex Code


<hr>
<p><em>Last updated: February 2026</em>
<em>Author: Rahul Sahay</em></p></body></html><!--EndFragment-->
</body>
</html># 🏠 Snowflake Cortex Code Demo — Wiki

Welcome to the official wiki for the **snowflake-cortex-code-snowsight** demo repository.

---

## 📌 Quick Navigation

| Section | Description |
|---|---|
| [[What is Cortex Code?](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#what-is-cortex-code)](#what-is-cortex-code) | Overview of the tool |
| [[Demo Architecture](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#demo-architecture)](#demo-architecture) | How the demo is structured |
| [[Prompt Guide](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#prompt-guide)](#prompt-guide) | How to write effective Cortex Code prompts |
| [[Block by Block Walkthrough](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#block-by-block-walkthrough)](#block-by-block-walkthrough) | Detailed steps with prompts and outputs |
| [[dbt Pipeline](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#dbt-pipeline)](#dbt-pipeline) | Full dbt setup guide |
| [[Key Learnings](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#key-learnings)](#key-learnings) | Insights and best practices |
| [[FAQ](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#faq)](#faq) | Common questions |
| [[Known Limitations](https://claude.ai/chat/0b7e529e-6f7d-40cb-82ab-b387753789c9#known-limitations)](#known-limitations) | Honest limitations of Cortex Code |

---

## What is Cortex Code?

Snowflake Cortex Code is an AI-driven intelligent agent built natively into Snowflake. It is accessible directly from Snowsight — no external tools, no context switching.

**Key capabilities used in this demo:**
- Natural language to SQL generation
- Schema and catalog awareness — knows your tables, columns and relationships
- dbt model generation
- YAML config file generation
- Context-aware suggestions based on active worksheet

**Powered by:** Claude 4.5 / 4.6 (Anthropic) via Snowflake Cortex Cross-region inference.

---

## Demo Architecture

```
SNOWFLAKE_SAMPLE_DATA.TPCH_SF1 (Source)
            │
            ▼
   Cortex Code in Snowsight
            │
    ┌───────┴────────┐
    │                │
    ▼                ▼
  SQL Queries    dbt Pipeline
    │                │
    ▼                ▼
Business         DBT_TPCH_ANALYTICS
Analysis              │
                 ┌────┴─────┐
                 ▼          ▼
           stg_orders   int_orders_enriched
                              │
                              ▼
                  mart_revenue_by_segment
```

---

## Prompt Guide

### Best Practices for Writing Cortex Code Prompts

**1. Set context first — always**
Before any query, set role, warehouse, database and schema explicitly. This avoids ambiguity and reduces token usage.

**2. Use business language, not technical language**
Describe what you want, not how to get it. Let Cortex figure out the columns and joins.

✅ Good: *"Find suppliers with the most delayed shipments and their country"*
❌ Bad: *"SELECT S_NAME, N_NAME FROM SUPPLIER JOIN NATION..."*

**3. Specify output format**
Tell Cortex how you want results ordered, limited and formatted.

**4. Use INFORMATION_SCHEMA instruction for metadata queries**
Always add *"Use INFORMATION_SCHEMA to avoid full table scans"* for discovery queries.

**5. One prompt, one task**
Keep prompts focused. Don't ask Cortex to do 5 things in one prompt — results are better when tasks are scoped.

**6. For dbt — reference your config files explicitly**
Tell Cortex which files to refer to: *"Refer to sources.yml in models/staging/ folder"*

---

## Block by Block Walkthrough

### Block 0 — Context Setting
**Prompt:**
> *"Before I begin, set my working context: role = ACCOUNTADMIN, warehouse = COMPUTE_WH, database = SNOWFLAKE_SAMPLE_DATA, schema = TPCH_SF1. Confirm each step."*

**SQL Generated:**
```sql
USE ROLE ACCOUNTADMIN;
USE WAREHOUSE COMPUTE_WH;
USE DATABASE SNOWFLAKE_SAMPLE_DATA;
USE SCHEMA TPCH_SF1;
```

---

### Block 1 — Table Discovery
**Prompt:**
> *"How many tables are in the TPCH_SF1 schema? Show me the record count for each table in a single query, ordered by row count descending."*

**Key Insight:** Cortex used INFORMATION_SCHEMA.TABLES — pre-computed row counts, zero table scans, near zero cost.

---

### Block 2 — Object Inventory
**Prompt:**
> *"In the current schema TPCH_SF1, show me the count of user defined views, functions and stored procedures grouped by object type in a single query."*

**Output:** All 3 object types = 0. Clean slate.

---

### Block 3 — Documentation Check
**Prompt:**
> *"Check if any tables or columns in TPCH_SF1 have comments or descriptions defined. Show table name, column name and the comment in a single query."*

**Output:** Zero rows. No documentation exists.

---

### Block 4 — Data Dictionary
**Prompt:**
> *"Generate a complete data dictionary for all tables in TPCH_SF1 schema showing table name, column name, data type, nullable flag, ordinal position and a business description for each column. Use INFORMATION_SCHEMA for structure and your knowledge of the TPCH data model to generate meaningful business descriptions. Cover all 8 tables. Order by table name and ordinal position."*

**Key Insight:** Cortex used column naming conventions (C_, O_, L_ prefixes) to generate accurate business descriptions. Naming convention = AI readiness.

---

### Block 5 — Data Profiling
**Prompt:**
> *"Profile the ORDERS table in TPCH_SF1 schema using a single query. For each column show: column name, data type, total row count, null count, null percentage, distinct value count. For numeric columns additionally show min, max and average. For date columns show earliest and latest date. Use INFORMATION_SCHEMA to dynamically pick up column metadata — do not hardcode column names. Round all decimals to 2 places."*

---

### Block 6 — Business Analysis

**Query 1 — Revenue by Market Segment and Region:**
> *"From the TPCH_SF1 schema, calculate net revenue after discounts by customer market segment and geographical region. Use the most relevant tables and columns automatically. Show total revenue and order count per segment and region. Order by revenue descending."*

**Query 2 — Delayed Shipments:**
> *"From the TPCH_SF1 schema, find suppliers with the most delayed shipments — where actual receipt was later than the committed delivery date. Show supplier name, their country, number of delayed shipments and average delay in days. Use the most relevant tables and columns automatically. Limit to top 10."*

**Query 3 — Margin Analysis:**
> *"From the TPCH_SF1 schema, compare supply cost against retail price for parts grouped by part type and brand. Calculate the margin percentage between retail and supply cost. Use the most relevant tables and columns automatically. Show top 10 by margin percentage."*

---

## dbt Pipeline

### Project Structure
```
testdbt/
├── models/
│   ├── staging/
│   │   ├── sources.yml
│   │   └── stg_orders.sql
│   ├── intermediate/
│   │   └── int_orders_enriched.sql
│   └── mart/
│       └── mart_revenue_by_segment.sql
├── dbt_project.yml
├── profiles.yml
└── packages.yml
```

### Config Files

**profiles.yml** — Snowflake connection using oauth (inherits active Snowsight session)
**dbt_project.yml** — Project config with 3 layer materialization strategy
**sources.yml** — Source definitions pointing to SNOWFLAKE_SAMPLE_DATA.TPCH_SF1

### Model DAG
```
stg_orders → int_orders_enriched → mart_revenue_by_segment
```

### Run Command
```
dbt run
```
**Result:** PASS=3 WARN=0 ERROR=0 SKIP=0 TOTAL=3

---

## Key Learnings

**1. Naming Convention is AI Readiness**
Column prefixes like `C_`, `O_`, `L_` helped Cortex generate accurate business descriptions without any manual input. In real environments, poor naming conventions will limit Cortex's ability to understand context.

**2. INFORMATION_SCHEMA is Your Friend**
Always prefer INFORMATION_SCHEMA for metadata queries. No warehouse compute needed, instant results, works at any scale.

**3. Business Language Unlocks Catalog Awareness**
Describing requirements in business terms (not SQL terms) forces Cortex to use its catalog knowledge — picking the right tables, the right columns, the right joins automatically.

**4. Data Dictionary Approach has Scale Limitations**
The CASE WHEN approach for business descriptions works for small schemas (under 100 tables). For larger schemas, use `SNOWFLAKE.CORTEX.COMPLETE()` to generate descriptions row by row from a metadata table.

**5. dbt in Snowsight — profiles.yml needs account**
Even with oauth authentication, Snowflake requires the `account` field in profiles.yml. Use `SELECT CURRENT_ACCOUNT()` to get your account identifier.

**6. Human in the Loop Always**
Cortex Code accelerates — it does not replace. Always review generated SQL before running, especially for complex joins and aggregations.

---

## FAQ

**Q: Is Cortex Code free?**
A: Cortex Code in Snowsight is currently free of charge. CLI version is billed on token consumption.

**Q: Does Cortex Code work with my own tables?**
A: Yes — Cortex reads your schema metadata from Snowflake Horizon Catalog. The richer your metadata (comments, tags, descriptions), the better the output.

**Q: Can I use Cortex Code without ACCOUNTADMIN?**
A: Yes — ACCOUNTADMIN is used here for demo simplicity. Any role with appropriate schema access will work.

**Q: Why did Cortex generate wrong SQL sometimes?**
A: Cortex is an AI agent — it can make mistakes, especially with Snowflake-specific syntax. Always review output and use the Fix feature when errors occur.

**Q: Can Cortex Code create actual dbt project folder structures?**
A: Not in Snowsight — it can only generate SQL and YAML content. Use Cortex Code CLI for local file system operations.

---

## Known Limitations

| Limitation | Workaround |
|---|---|
| Cannot create local file structures in Snowsight | Use CLI for folder/file creation |
| CASE WHEN data dictionary not scalable for large schemas | Use CORTEX.COMPLETE() for large schemas |
| dbt source() macro requires sources.yml in correct location | Place sources.yml inside models/ folder |
| Snowflake shared databases (like SNOWFLAKE_SAMPLE_DATA) don't allow view creation | Use a separate target database |
| Cortex may generate MySQL/PostgreSQL syntax occasionally | Review and fix — use Cortex Fix feature |

---

*Last updated: February 2026*
*Author: Rahul Sahay*