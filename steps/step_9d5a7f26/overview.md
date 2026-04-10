<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll analyze query execution profiles to identify warehouses that are over-provisioned (too large for the queries they run) or under-provisioned (causing disk spill or long queue times). The output is a set of ALTER WAREHOUSE statements for review and approval.

**Account Context:** Execute analysis queries from the target account with ACCOUNTADMIN role. Generated ALTER statements require SYSADMIN or warehouse ownership.

## Why is this important?

Warehouse size is a binary cost multiplier — an XL warehouse costs exactly 8x an XS warehouse per second. Many customers over-provision "just in case" and never right-size. A single warehouse right-sizing from L to S saves 75% on that warehouse's credits with no impact on query results (only on execution time for large queries).

## Prerequisites

- ACCOUNTADMIN role (or SNOWFLAKE.USAGE_VIEWER)
- At least 30 days of query history for statistical reliability
- Review with warehouse owners before applying any changes

## Key Concepts

**Local Disk Spill**
When a query cannot fit its intermediate results in the warehouse's local memory, it spills to local disk. Spill indicates the warehouse may be undersized for that query pattern. Visible in `QUERY_HISTORY.BYTES_SPILLED_TO_LOCAL_STORAGE`.

**Remote Disk Spill**
Spill to remote (S3/Azure/GCS) storage is more severe than local spill — it indicates significant memory pressure. Remote spill dramatically increases query latency. Visible in `QUERY_HISTORY.BYTES_SPILLED_TO_REMOTE_STORAGE`.

**Avg Execution Time**
For warehouses running primarily small, fast queries (< 1 second), a large warehouse size provides no benefit and wastes credits. Right-size to XS or S.

**Multi-Cluster Warehouses**
Warehouses with long queue times may benefit from multi-cluster auto-scaling rather than a size increase. Multi-cluster adds parallel capacity without increasing per-query cost.

## How to Use the Generated SQL

The generated ALTER WAREHOUSE statements are **for review only**. Do not apply without:
1. Reviewing with the warehouse owner/team
2. Testing in a dev environment first
3. Scheduling changes during low-traffic periods
4. Monitoring query performance for 1 week after changes

## More Information

* [QUERY_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_history) — Spill and execution metrics
* [Warehouse Considerations](https://docs.snowflake.com/en/user-guide/warehouses-considerations) — Sizing guidance
* [Multi-Cluster Warehouses](https://docs.snowflake.com/en/user-guide/warehouses-multicluster) — Auto-scaling options
