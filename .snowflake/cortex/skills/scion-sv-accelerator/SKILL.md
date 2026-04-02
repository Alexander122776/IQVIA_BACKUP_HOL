# SCION Semantic View Accelerator

## Purpose
Accelerate building semantic views for SCION data products with time intelligence. Use this skill to systematically turn raw tables into a working Cortex Agent backed by a semantic view.

## Workflow

### Step 1: INVESTIGATE
Explore the source tables in the target database. Identify:
- Dimension tables (product, channel, geography, time)
- Fact tables (transactions, prescriptions, sales)
- Join keys and grain (what does one row represent?)
- Available metrics (numeric columns in fact tables)
- Time grain (daily, monthly, quarterly)

### Step 2: METRICS DESIGN
Design the rolling metrics based on the data's time pattern:
- Which base metrics need rolling calculations? (units, revenue, prescriptions)
- What time windows are needed? (L3M, MAT, Prior Year)
- Are there non-linear start dates or fiscal calendars?
- What Power BI-equivalent calculations are needed? (market share, % of total)

### Step 3: CREATE SQL VIEW
Create an analytics view in the ANALYTICS schema with pre-computed time intelligence using window functions. This is the critical step - push ALL complexity into SQL.

**Important:** Always include the TIME_DIM boolean period flags (IS_L3M, IS_MAT, IS_YTD, IS_PRIOR_L3M, IS_PRIOR_MAT) in the view. These are needed as filters in the semantic view (Step 4) and allow Cortex Analyst to filter by time period without complex date logic.

Also include all dimension attributes (names, classes, regions) by joining all dimension tables — not just their IDs. The semantic view references columns from this view only, so everything needed must be here.

Example pattern:
```sql
CREATE OR REPLACE VIEW <DB>.ANALYTICS.<VIEW_NAME> AS
WITH base AS (
    SELECT
        f.*,
        p.PRODUCT_NAME, p.MANUFACTURER, p.THERAPEUTIC_CLASS, p.MOLECULE,
        c.CHANNEL_NAME,
        g.REGION, g.STATE,
        t.CAL_YEAR, t.CAL_QTR, t.CAL_MONTH, t.MONTH_NAME,
        t.IS_L3M, t.IS_MAT, t.IS_YTD, t.IS_PRIOR_L3M, t.IS_PRIOR_MAT
    FROM FACTS.SALES_FACT f
    JOIN DIMS.PRODUCT_DIM p ON f.PRODUCT_ID = p.PRODUCT_ID
    JOIN DIMS.CHANNEL_DIM c ON f.CHANNEL_ID = c.CHANNEL_ID
    JOIN DIMS.GEOGRAPHY_DIM g ON f.TERRITORY_ID = g.TERRITORY_ID
    JOIN DIMS.TIME_DIM t ON f.CAL_MTH_NBR = t.CAL_MTH_NBR
)
SELECT *,
    -- L3M (rolling 3-month) for each base metric
    SUM(TOTAL_UNITS) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS TOTAL_UNITS_L3M,
    SUM(TRX) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS TRX_L3M,
    -- MAT (rolling 12-month)
    SUM(TOTAL_UNITS) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR ROWS BETWEEN 11 PRECEDING AND CURRENT ROW) AS TOTAL_UNITS_MAT,
    -- Prior Year Same Month
    LAG(TOTAL_UNITS, 12) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR) AS TOTAL_UNITS_PY_SAME_MONTH,
    -- Prior Year L3M
    SUM(TOTAL_UNITS) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR ROWS BETWEEN 14 PRECEDING AND 12 PRECEDING) AS TOTAL_UNITS_PY_L3M,
    -- Prior Year MAT
    SUM(TOTAL_UNITS) OVER (PARTITION BY PRODUCT_ID, CHANNEL_ID, TERRITORY_ID ORDER BY CAL_MTH_NBR ROWS BETWEEN 23 PRECEDING AND 12 PRECEDING) AS TOTAL_UNITS_PY_MAT
    -- Repeat the above window functions for ALL base metrics (TRX, NRX, TOTAL_DOLLARS, etc.)
FROM base;
```

### Step 4: CREATE SEMANTIC VIEW
Create a semantic view YAML definition on top of the analytics view from Step 3. The semantic view defines dimensions, facts, filters, and custom instructions that Cortex Analyst uses for text-to-SQL.

**How to create:**
1. Write a YAML file with the semantic view definition
2. Upload to a stage and create the semantic view via SQL

**YAML structure:**
```yaml
name: <VIEW_NAME>
tables:
  - name: <ANALYTICS_VIEW>
    base_table:
      database: <DB>
      schema: ANALYTICS
      table: <VIEW_NAME>
    dimensions:
      - name: <dim_name>
        expr: <COLUMN_NAME>
        data_type: TEXT
        description: <what it is>
    facts:
      - name: <fact_name>
        expr: <COLUMN_NAME>
        data_type: NUMBER
        description: <what it measures>
        default_aggregation: sum
    filters:
      - name: <filter_name>
        expr: <COLUMN_NAME>
        data_type: TEXT
        description: <what it filters>
custom_instructions: |
  - When the user asks for L3M, use the pre-computed _L3M columns
  - When the user asks for MAT, use the pre-computed _MAT columns
  - When computing market share, use SUM(x) / SUM(SUM(x)) OVER ()
verified_queries:
  - question: <sample question>
    sql: <expected SQL>
```

**Deploy via SQL:**
```sql
CREATE OR REPLACE SEMANTIC VIEW <DB>.SEMANTIC_VIEWS.<VIEW_NAME>
  FROM @<DB>.SEMANTIC_VIEWS.<STAGE>/<filename>.yaml;
```

### Step 5: CREATE CORTEX AGENT
Create a Cortex Agent backed by the semantic view from Step 4. The agent provides a conversational interface for querying the data.

**Create via SQL:**
```sql
CREATE OR REPLACE CORTEX AGENT <DB>.SEMANTIC_VIEWS.<AGENT_NAME>
  COMMENT = '<description>'
  SYSTEM_PROMPT = '<instructions for the agent, e.g. You are a pharma analytics assistant...>'
  TOOLS = (
    SEMANTIC_VIEW = '<DB>.SEMANTIC_VIEWS.<SV_NAME>'
  );
```

**Test the agent:**
```sql
SELECT CORTEX_AGENT('<DB>.SEMANTIC_VIEWS.<AGENT_NAME>',
  'What are the top 5 products by total units?') AS response;
```

### Step 6: TEST
Validate the agent with sample queries covering:
- Basic aggregations (total units by channel)
- Time intelligence (L3M, MAT queries)
- Year-over-year comparisons
- Market share / percentage calculations

## Time Intelligence Patterns

### Dynamic Time Series (DATEADD, SAMEPERIODLASTYEAR equivalents)
Best practice is pre-computed SQL views with window functions:
- **L3M:** SUM(...) OVER (PARTITION BY dims ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
- **MAT:** ROWS BETWEEN 11 PRECEDING AND CURRENT ROW
- **Prior Year Same Month:** LAG(..., 12) OVER (PARTITION BY dims ORDER BY month)
- **Prior Year L3M:** ROWS BETWEEN 14 PRECEDING AND 12 PRECEDING
- **Prior Year MAT:** ROWS BETWEEN 23 PRECEDING AND 12 PRECEDING

You CAN define these directly in the semantic view for light lifts, but you may find inconsistent results with complex window functions, edge cases, and slower performance at scale.

### Non-Linear Start Dates
When the data starting point is not always the same (different fiscal years, varied reporting periods per customer):
- Add fiscal calendar flags to TIME_DIM (IS_FISCAL_L3M, IS_FISCAL_YTD, FISCAL_YEAR_START)
- Use DATEADD-based logic in the SQL view to handle variable start dates
- Use custom_instructions in the semantic view to tell Cortex Analyst which fiscal period flags to apply by default
- Example: "When the user asks for YTD, use IS_FISCAL_YTD = TRUE which accounts for fiscal year starting in April"

### Calculations Ignoring Filters (CALCULATE with ALL/REMOVEFILTERS equivalents)
Power BI users expect metrics like "% of total" to ignore row-level filters. In Snowflake:
- Add as custom_instructions in the semantic view to mirror Power BI defaults
- Example: "When computing market share, use SUM(x) / SUM(SUM(x)) OVER () to calculate percentage of grand total"
- For complex cases, pre-compute in the SQL view using window functions with empty PARTITION BY

## Key Principle
Push ALL time intelligence into the SQL view. The semantic view should only reference pre-computed columns. Custom instructions handle behavioural defaults (like Power BI CALCULATE equivalents). This ensures Cortex Analyst generates accurate, performant SQL every time.
