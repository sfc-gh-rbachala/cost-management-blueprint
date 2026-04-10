<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll create persistent views in your governance database that power ongoing cost monitoring — credit trends by week, top queries by cost, anomaly detection baselines, and storage growth tracking. These views are queried by the scheduled review report in Step 4.3.

**Account Context:** Execute DDL from the target account with SYSADMIN role. Views are created in your governance/infrastructure database.

## Why is this important?

Point-in-time queries answer "what happened?" Monitoring views answer "is something changing?" By creating persistent views that encode your baseline and anomaly thresholds, you make monitoring repeatable and auditable without re-running complex SQL each time.

## Prerequisites

- SYSADMIN role (for creating views in the governance database)
- Governance/infrastructure database must exist
- Task 1 attribution views recommended (for enriched cost data)

## Views Created

| View | Purpose |
|------|---------|
| `V_COST_WEEKLY_TREND` | 13-week rolling credit consumption by warehouse with week-over-week change |
| `V_COST_TOP_QUERIES` | Top 20 queries by credits consumed in the last 30 days |
| `V_COST_SERVERLESS_SUMMARY` | Serverless credits by service type and week |
| `V_COST_STORAGE_GROWTH` | Monthly storage growth by database |
| `V_COST_ANOMALY_BASELINE` | 7-day rolling average and 2x spike threshold per warehouse |

## How to Use the Views

Grant SELECT to FinOps and team lead roles:
```sql
GRANT SELECT ON ALL VIEWS IN SCHEMA <platform_db>.COST TO ROLE FINOPS_ANALYST;
```

Schedule the review report task to query these views weekly or monthly (Step 4.3).

## Key Concepts

**Rolling Averages**
The anomaly baseline view uses a 7-day rolling average. Spikes are defined as credit consumption > 2x the rolling average for a given warehouse. This approach adapts to seasonal patterns better than a fixed threshold.

**Week-Over-Week Change**
The trend view calculates `(this_week - last_week) / last_week * 100` as `pct_change`. Values > 20% are flagged for review.

## More Information

* [CREATE VIEW](https://docs.snowflake.com/en/sql-reference/sql/create-view) — View creation
* [WAREHOUSE_METERING_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/warehouse_metering_history) — Source data
* [QUERY_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_history) — Top query source
