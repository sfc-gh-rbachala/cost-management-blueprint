<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll create Snowflake ALERT objects that proactively notify your team when unusual cost patterns are detected — a warehouse spending 2x its normal amount, new serverless cost categories appearing unexpectedly, or total daily spend exceeding a threshold.

**Account Context:** Requires SYSADMIN role and EXECUTE ALERT privilege on the monitoring warehouse.

## Why is this important?

The cost monitoring views in Step 4.1 show you what happened. Alerts tell you in real time when something unusual is happening. Catching a cost spike on Day 1 costs far less than discovering it at month-end billing review.

## Prerequisites

- Monitoring views from Step 4.1 must exist
- SYSADMIN role (for creating alerts)
- Notification integration must exist
- Monitoring warehouse must have `EXECUTE ALERT` privilege granted

> **Important:** After this step creates the alert objects, they will be in `SUSPENDED` state.
> You must run `ALTER ALERT ... RESUME` for each alert before they will fire.
> The generated SQL in this step includes the RESUME statements — review them before executing.

## Alerts Created

| Alert | Trigger | Frequency |
|-------|---------|-----------|
| `COST_ALERT_WAREHOUSE_SPIKE` | Warehouse credits > 2x 7-day rolling average | Every 1 hour |
| `COST_ALERT_NEW_SERVERLESS` | New service type appears in serverless costs | Every 6 hours |
| `COST_ALERT_DAILY_THRESHOLD` | Total daily credits exceed account-level threshold | Every 6 hours |

## Key Concepts

**Snowflake Alerts**
Snowflake ALERT objects run a condition query on a schedule. If the condition returns one or more rows, the alert fires and sends a notification. Alerts use serverless compute — they don't require a running warehouse.

**Alert Schedule**
Alerts run on a fixed schedule using CRON syntax or interval notation. 1-hour intervals are suitable for warehouse spike detection. 6-hour intervals are sufficient for daily threshold checks.

**Alert State**
Alerts have three states: `STARTED`, `SUSPENDED`, `FAILED`. After creation they are in `SUSPENDED` state — you must explicitly start them with `ALTER ALERT ... RESUME`.

## Best Practices

- Start with the warehouse spike alert — it fires most frequently and covers the highest-cost scenario
- Tune the spike threshold after 2 weeks of observation; 2x is conservative for accounts with variable workloads
- Monitor `SNOWFLAKE.ACCOUNT_USAGE.ALERT_HISTORY` to verify alerts are executing

## More Information

* [Snowflake Alerts](https://docs.snowflake.com/en/user-guide/alerts) — Alert feature overview
* [CREATE ALERT](https://docs.snowflake.com/en/sql-reference/sql/create-alert) — Syntax reference
* [ALERT_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/alert_history) — Alert execution history
