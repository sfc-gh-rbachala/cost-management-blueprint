<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll generate ALTER WAREHOUSE statements to set optimal AUTO_SUSPEND and AUTO_RESUME settings for each warehouse based on its usage pattern. This is the single highest-ROI optimization for most Snowflake accounts.

**Account Context:** Generated ALTER statements require SYSADMIN or warehouse ownership.

## Why is this important?

The default AUTO_SUSPEND in Snowflake is 10 minutes (600 seconds). A warehouse that suspends in 60 seconds instead of 10 minutes saves 9 minutes of idle credits every time it goes idle. For a warehouse that goes idle 20 times per day at XL size (8 credits/hour), that's 24 credits saved per day — over 700 credits per month from one setting change.

## Prerequisites

- SYSADMIN role (for applying ALTER WAREHOUSE statements)
- Warehouse utilization data from Steps 2.1 and 2.2

## Key Concepts

**AUTO_SUSPEND**
Number of seconds of inactivity before the warehouse automatically suspends. Set per-warehouse. Lower = more savings; higher = faster response for bursty workloads.

**AUTO_RESUME**
Whether the warehouse automatically resumes when a query is submitted. Should always be `TRUE` for user-facing warehouses. Set to `FALSE` only for scheduled batch warehouses where cold starts should not happen automatically.

**INITIALLY_SUSPENDED**
Creating a warehouse with `INITIALLY_SUSPENDED = TRUE` prevents it from starting until explicitly needed. Useful for dev/test warehouses.

## Recommended Settings by Workload Type

| Workload | AUTO_SUSPEND | Rationale |
|----------|-------------|-----------|
| Interactive BI (Tableau, Sigma) | 60s | Users tolerate brief resume wait; saves idle credits |
| Notebooks / ad-hoc SQL | 60s | Session-based; natural pause between queries |
| ETL / batch pipelines | 300s | Jobs often chain; need buffer between steps |
| Scheduled tasks (once per hour) | 60s | Suspends between runs; resumes automatically |
| Dev / test warehouses | 60s | Minimal usage; suspend aggressively |

## Best Practices

- Set AUTO_RESUME = TRUE for all user-facing warehouses
- Test AUTO_SUSPEND = 60s for 1 week before reducing further
- Do not set AUTO_SUSPEND < 60s in most cases — brief queries leave the warehouse in a partially-warm state that benefits subsequent queries

## More Information

* [Warehouse AUTO_SUSPEND](https://docs.snowflake.com/en/user-guide/warehouses-considerations) — Settings guide
* [ALTER WAREHOUSE](https://docs.snowflake.com/en/sql-reference/sql/alter-warehouse) — Syntax reference
