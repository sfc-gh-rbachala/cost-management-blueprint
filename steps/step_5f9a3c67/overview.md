<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll configure the notification integration for budget alerts and verify that alerts are being sent correctly. You'll also add budget spending to a monitoring view for visibility in dashboards.

**Account Context:** Requires SNOWFLAKE.BUDGET_ADMIN role or ACCOUNTADMIN.

## Why is this important?

A budget with no working notification is just a number. This step validates end-to-end delivery of budget alerts so your team actually knows when thresholds are crossed.

## Prerequisites

- Budget created in Step 3.1
- Notification integration must exist and be accessible
- Access to the notification endpoint (email inbox, Slack channel, etc.) to validate delivery

## Key Concepts

**Notification Integration**
Snowflake's mechanism for sending alerts outside the platform. Supports email, Amazon SNS, Azure Event Grid, and Google Cloud Pub/Sub. Must be created by ACCOUNTADMIN and granted to the budget.

**Budget Alert Recipients**
Budgets route alerts through the notification integration you specify. All recipients on that integration receive every alert. If you need role-based routing (e.g., only DevOps for 50%, both DevOps and Finance for 100%), create separate notification integrations.

**Testing Alerts**
After configuration, you can force a test notification to validate delivery using the budget's built-in trigger mechanism. This step includes a test trigger query.

## How to Validate

1. Apply the budget notification configuration SQL
2. Run the test notification trigger (included in generated SQL)
3. Verify receipt at the target endpoint within 5 minutes
4. Check `SNOWFLAKE.ACCOUNT_USAGE.NOTIFICATION_HISTORY` if delivery is not received

## More Information

* [Snowflake Budgets](https://docs.snowflake.com/en/user-guide/budgets) — Budget notifications
* [NOTIFICATION_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/notification_history) — Alert delivery audit log
* [CREATE NOTIFICATION INTEGRATION](https://docs.snowflake.com/en/sql-reference/sql/create-notification-integration) — Integration setup
