<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll create an account-level Snowflake Budget that tracks total monthly credit consumption across all compute types — warehouses, serverless tasks, Snowpipe, and Cortex AI. The budget generates automated alerts as spending approaches your defined limit.

**Account Context:** Requires SNOWFLAKE.BUDGET_ADMIN system role or ACCOUNTADMIN.

## Why is this important?

Resource monitors protect individual warehouses from overage. Budgets protect the entire account. They're complementary: a resource monitor catches a single warehouse gone wild; a budget catches total account spend creeping up across many small consumers.

## Prerequisites

- SNOWFLAKE.BUDGET_ADMIN or ACCOUNTADMIN role
- Notification integration must exist (created in Platform Foundation Setup or Step 3.2)
- SNOWFLAKE.CORE schema access

## Key Concepts

**Account Budget**
A native Snowflake object that tracks the total credit consumption for an entire account over a rolling 28-day period. Alerts fire when spending reaches configured thresholds (50%, 75%, 90%, 100%).

**28-Day Rolling Window**
Snowflake Budgets operate on a rolling 28-day window, not a calendar month. Budget thresholds are compared against spending in the last 28 days.

**Budget vs. Resource Monitor**
- **Resource Monitor**: Per-warehouse; suspends/notifies when that warehouse hits its credit quota
- **Budget**: Account-wide; notification only (does not suspend resources); covers ALL credit consumers including serverless

## What Happens at 100%?

When a budget reaches 100%, it sends a notification. **It does not automatically suspend resources.** This is by design — automated suspension of production workloads at midnight is often more disruptive than the overage. The alert gives you time to investigate and respond.

## Budget Thresholds Created

This step creates alerts at 50%, 75%, 90%, and 100% of your monthly budget. Each threshold sends a notification to your configured integration.

## More Information

* [Snowflake Budgets](https://docs.snowflake.com/en/user-guide/budgets) — Budget feature overview
* [SNOWFLAKE.CORE.ACCOUNT_BUDGET](https://docs.snowflake.com/en/sql-reference/functions/account_budget) — Budget management functions
* [System Roles](https://docs.snowflake.com/en/user-guide/security-access-control-considerations#system-roles) — BUDGET_ADMIN role
