<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll identify warehouses that are consuming credits but delivering little value — warehouses that are idle for long periods, running infrequently, or have been dormant entirely. These are your first and easiest optimization targets.

**Account Context:** Execute these queries from the target account with ACCOUNTADMIN role.

## Why is this important?

Idle warehouse time is pure waste. A warehouse that auto-suspends in 60 seconds saves credits the moment it goes idle. Finding warehouses with 10-minute or longer suspend times, or warehouses that ran 3 queries last month, gives you quick wins.

## Prerequisites

- ACCOUNTADMIN role (or SNOWFLAKE.USAGE_VIEWER)
- SNOWFLAKE database IMPORTED PRIVILEGES granted
- At least 30 days of metering history for meaningful analysis

## Key Concepts

**Utilization Rate**
The ratio of credits consumed while actively processing queries vs. total credits consumed (including idle time). A 10% utilization rate means the warehouse was actively computing for only 6 minutes of every hour it was running.

**Idle Credits**
Credits consumed while the warehouse is started but not processing any query. These credits are spent waiting for a query to arrive and are the primary target for AUTO_SUSPEND tuning.

**Dormant Warehouses**
Warehouses with zero queries in the last 30+ days. These should be dropped or suspended indefinitely until needed.

## Thresholds Used in This Analysis

| Metric | Threshold | Action |
|--------|-----------|--------|
| Days since last query | > 30 days | Candidate for decommission |
| Total queries last 30 days | < 10 | Review necessity |
| Estimated idle credits | > 100 credits/month | HIGH priority for AUTO_SUSPEND tuning |
| Avg queue time | > 30 seconds | Consider scaling up or adding cluster |

## Best Practices

- Do not drop warehouses without checking with the warehouse owner — they may be used seasonally
- Disable (`ALTER WAREHOUSE SUSPEND`) rather than drop warehouses that are likely seasonal
- Check `WAREHOUSE_EVENTS_HISTORY` for the last start time before decommissioning

## More Information

* [WAREHOUSE_METERING_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/warehouse_metering_history) — Credit records
* [WAREHOUSE_LOAD_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/warehouse_load_history) — Utilization over time
* [ALTER WAREHOUSE](https://docs.snowflake.com/en/sql-reference/sql/alter-warehouse) — Suspending warehouses
