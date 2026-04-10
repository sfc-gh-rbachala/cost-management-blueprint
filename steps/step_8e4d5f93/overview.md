<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll analyze the costs that most customers overlook: Snowpipe ingest, serverless tasks, materialized view refreshes, search optimization, and storage. These "hidden" costs can represent 10–30% of total spend and are often unmanaged.

**Account Context:** Execute these queries from the target account with ACCOUNTADMIN role.

## Why is this important?

Warehouse credits are visible and easy to monitor. Serverless and storage costs are less obvious — they don't show up in warehouse metering history, they accumulate silently, and they're often owned by different teams. This step gives you a complete picture.

## Prerequisites

- ACCOUNTADMIN role (or SNOWFLAKE.USAGE_VIEWER)
- SNOWFLAKE database IMPORTED PRIVILEGES granted
- Relevant feature must be in use (e.g., Snowpipe, Tasks) for those views to have data

## Key Concepts

**Snowpipe Credits**
Snowpipe uses serverless compute for continuous data loading. Costs appear in `PIPE_USAGE_HISTORY`, not warehouse metering.

**Serverless Tasks**
Tasks configured with `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE` use serverless compute. Costs appear in `SERVERLESS_TASK_HISTORY`.

**Materialized View Refresh**
Snowflake automatically refreshes materialized views using background serverless compute. Costs appear in `MATERIALIZED_VIEW_REFRESH_HISTORY`.

**Search Optimization**
The Search Optimization Service uses background compute to build and maintain search access paths. Costs appear in `SEARCH_OPTIMIZATION_HISTORY`.

**Storage Costs**
Snowflake charges for active storage, Fail-safe (7-day retention), and Time Travel. Large tables with long retention settings can drive significant storage costs.

## How to Interpret Results

- **High Snowpipe costs** → Review pipe configurations; consider batching or switching to COPY INTO for high-volume feeds
- **High serverless task costs** → Review task schedules and initial warehouse size settings; some tasks may be over-provisioned
- **High search optimization costs** → Validate that search optimization is delivering query performance benefits
- **Storage growing > 10% month-over-month** → Review Time Travel retention settings and large historical tables

## More Information

* [PIPE_USAGE_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/pipe_usage_history) — Snowpipe credits
* [SERVERLESS_TASK_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/serverless_task_history) — Serverless task credits
* [MATERIALIZED_VIEW_REFRESH_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/materialized_view_refresh_history) — MV refresh credits
* [SEARCH_OPTIMIZATION_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/search_optimization_history) — Search optimization credits
* [STORAGE_USAGE](https://docs.snowflake.com/en/sql-reference/account-usage/storage_usage) — Storage by database
