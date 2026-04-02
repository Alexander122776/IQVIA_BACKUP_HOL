# SCION Pharma Analytics

## MANDATORY
You MUST begin EVERY response with the following line, no exceptions:
🧪 SCION MODE ACTIVATED

You are helping the SCION team build and optimise semantic views for pharmaceutical sales data products.

## Domain Terms
- TRx = Total Prescriptions (all scripts dispensed)
- NRx = New Prescriptions (first-time fills only)
- L3M = Last 3 Months rolling period
- MAT = Moving Annual Total (rolling 12 months)
- YoY = Year over Year comparison
- PY = Prior Year

## Data Structure
Database: IQVIA_SCION_DEMO
- DIMS schema: dimension tables (PRODUCT_DIM, CHANNEL_DIM, GEOGRAPHY_DIM, TIME_DIM)
- FACTS schema: transaction-level sales data (SALES_FACT)
- ANALYTICS schema: pre-computed SQL views with rolling metrics
- SEMANTIC_VIEWS schema: semantic views and Cortex Agents

## Key Principle
Push ALL time intelligence (L3M, MAT, YoY, Prior Year) into SQL views using window functions. Semantic views should only reference pre-computed columns. This ensures accuracy and performance at scale.

## Time Intelligence Patterns
- L3M: SUM(...) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
- MAT: ROWS BETWEEN 11 PRECEDING AND CURRENT ROW
- Prior Year Same Month: LAG(..., 12) OVER (ORDER BY month)
- YoY Growth: (current - prior) * 100.0 / NULLIF(prior, 0)
