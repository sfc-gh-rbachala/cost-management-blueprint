<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll query `SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` to break down credit consumption by warehouse, time period, and user. The output identifies your top cost drivers and establishes a baseline for the optimization work in Task 2.

**Account Context:** Execute these queries from the target account with ACCOUNTADMIN role (or SNOWFLAKE.USAGE_VIEWER system role).

## Why is this important?

Warehouse compute is typically the #1 cost driver in a Snowflake account — often 70–90% of total credits. Before you can optimize, you need to understand where credits are being consumed, by whom, and when.

## Prerequisites

- ACCOUNTADMIN role (or SNOWFLAKE.USAGE_VIEWER)
- SNOWFLAKE database IMPORTED PRIVILEGES granted
- `WAREHOUSE_METERING_HISTORY` has a 365-day retention window

## Key Concepts

**Credit Hours**
Snowflake charges by the credit-second. Warehouses accrue credits when running (including while idle before auto-suspend fires). Each warehouse size has a fixed credit rate — XL costs 8x more per second than XS.

**Metering History**
`WAREHOUSE_METERING_HISTORY` records credits at the hour level. `QUERY_HISTORY` provides query-level attribution. This step uses both to provide warehouse-level and user-level breakdowns.

**Top Spenders vs. Frequent Users**
A warehouse that runs 1,000 small queries may cost less than one running 10 large joins. This step surfaces both dimensions so you can prioritize optimization correctly.

## How to Interpret Results

- **High credits + low query count** → Warehouse likely idle too long before auto-suspend
- **High credits + high query count** → May need right-sizing (too large for query profiles)
- **Consistent daily spend** → ETL/batch workload; predictable, easier to optimize
- **Spiky spend** → Interactive workload or scheduled job with variable data volume

## Best Practices

- Run the 90-day analysis first for trend visibility, then drill into the last 7 days for recent anomalies
- Filter by `HOUR_OF_DAY` to identify off-hours usage that may be unintentional
- Cross-reference high-cost warehouses with their AUTO_SUSPEND settings (Step 2.3)

## More Information

* [WAREHOUSE_METERING_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/warehouse_metering_history) — Credit consumption records
* [Understanding Compute Costs](https://docs.snowflake.com/en/user-guide/cost-understanding-compute) — How warehouse credits are calculated
* [QUERY_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_history) — Query-level attribution
