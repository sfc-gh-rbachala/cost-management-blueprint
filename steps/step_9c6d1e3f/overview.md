<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll create a scheduled Snowflake Task that generates a periodic cost review report summarizing spend trends, top consumers, optimization opportunities, and budget status. The report is delivered to your notification integration on your chosen cadence.

**Account Context:** Requires SYSADMIN role to create the task. The task runs on the monitoring warehouse using `EXECUTE TASK` privilege.

## Why is this important?

Without regular reporting, cost awareness degrades over time. A monthly review creates accountability, surfaces new optimization opportunities as usage patterns evolve, and ensures budget tracking stays current. This step automates what would otherwise require manual SQL analysis each cycle.

## Prerequisites

- Cost monitoring views from Step 4.1 must exist
- Budget configured in Task 3 (for budget status section — optional)
- SYSADMIN role (for creating tasks)
- Notification integration must exist

## Report Sections

| Section | Content |
|---------|---------|
| Executive Summary | Total credits used vs. budget, month-over-month change |
| Top Warehouses | Top 10 warehouses by credits, with WoW trend |
| Serverless Summary | Credits by serverless service type |
| Storage Growth | Month-over-month storage change by database |
| Optimization Opportunities | Warehouses with high idle time or low utilization |
| Budget Status | Spend vs. monthly budget limit (if budgets configured) |

## How It Works

The task runs a series of queries against the monitoring views, formats the results as a structured message, and delivers them via `SYSTEM$SEND_NOTIFICATION()` to your configured notification integration.

**Note:** The report is formatted as a text summary. For rich visual dashboards, use the monitoring views directly with a BI tool (Tableau, Sigma, Streamlit).

## Schedule Behavior

| Selection | CRON | First Run |
|-----------|------|-----------|
| Weekly | `0 8 * * 1` (Monday 8am UTC) | Next Monday |
| Monthly | `0 8 1 * *` (1st of month 8am UTC) | 1st of next month |
| Quarterly | `0 8 1 1,4,7,10 *` (Jan/Apr/Jul/Oct) | Next quarter start |

## More Information

* [CREATE TASK](https://docs.snowflake.com/en/sql-reference/sql/create-task) — Task syntax
* [SYSTEM$SEND_NOTIFICATION](https://docs.snowflake.com/en/sql-reference/functions/system_send_notification) — Notification delivery
* [Snowflake Tasks Overview](https://docs.snowflake.com/en/user-guide/tasks-intro) — Task scheduling
