<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll set `STATEMENT_TIMEOUT_IN_SECONDS` at the account level to cap the maximum duration of any single query. This is a safety net that prevents runaway queries from consuming large amounts of credits undetected.

**Account Context:** Execute from the target account with ACCOUNTADMIN role.

## Why is this important?

Without a query timeout, a single accidental cross-join or runaway analytical query can run for hours, consuming hundreds or thousands of credits. A 1-hour timeout catches these issues automatically without impacting the vast majority of legitimate workloads.

## Prerequisites

- ACCOUNTADMIN role (for altering account parameters)
- Confirmation from engineering/data teams that no legitimate workloads exceed the planned timeout

## Key Concepts

**STATEMENT_TIMEOUT_IN_SECONDS**
Account-level parameter that sets the maximum number of seconds a query can run before being automatically cancelled. Can be overridden at the warehouse, user, or session level for specific workloads.

**STATEMENT_QUEUED_TIMEOUT_IN_SECONDS**
Sets the maximum time a query will wait in the warehouse queue before being cancelled. Useful for preventing long queue buildups during peak load.

**Override Hierarchy**
Session > User > Warehouse > Account. Long-running ETL jobs can override the account timeout at the warehouse level:
```sql
ALTER WAREHOUSE ETL_WH SET STATEMENT_TIMEOUT_IN_SECONDS = 7200;
```

## Recommended Values

| Scenario | STATEMENT_TIMEOUT | Rationale |
|----------|------------------|-----------|
| Most accounts | 3600 (1 hour) | Catches runaway queries; rarely impacts legitimate workloads |
| Data science / ML | 7200 (2 hours) | Training runs may need longer |
| Batch ETL warehouses | Set at warehouse level | Override for specific needs |
| Dev / test | 1800 (30 min) | Tighter limit to catch expensive dev mistakes early |

## Best Practices

- Announce the change to data teams before applying — queries near the limit will start failing
- Set `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS = 300` to prevent queue pileups during peak load
- Monitor `QUERY_HISTORY` for queries cancelled by timeout in the first week after applying

## More Information

* [STATEMENT_TIMEOUT_IN_SECONDS](https://docs.snowflake.com/en/sql-reference/parameters#statement-timeout-in-seconds) — Parameter reference
* [ALTER ACCOUNT](https://docs.snowflake.com/en/sql-reference/sql/alter-account) — Account parameter changes
* [ALTER WAREHOUSE](https://docs.snowflake.com/en/sql-reference/sql/alter-warehouse) — Warehouse-level overrides
