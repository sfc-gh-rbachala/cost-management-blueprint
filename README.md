# Cost Management & Optimization Blueprint

> **Disclaimer:** This is a community contribution, not an official Snowflake product. It is provided as-is with no warranty or official support. Use at your own discretion and review all generated SQL before executing in your environment.

A [Blueprint Manager](https://github.com/Snowflake-Labs/blueprint-manager) blueprint that analyzes, optimizes, and governs Snowflake credit consumption across warehouses, serverless compute, and storage.

## What It Does

This blueprint walks you through reducing and governing Snowflake spend in four phases:

1. **Cost Visibility & Attribution** — Break down credit consumption by warehouse, user, and service type. Build persistent attribution views that map costs to teams or data products for chargeback and showback reporting.

2. **Warehouse Optimization** — Identify idle and over-provisioned warehouses, generate right-sizing recommendations, and configure AUTO_SUSPEND and query timeout controls. The largest cost reduction lever for most Snowflake accounts.

3. **Budget & Governance Controls** — Configure account-level Snowflake Budgets with threshold alerts at 50%, 75%, 90%, and 100% of your monthly credit limit. Covers all compute types including serverless tasks, Snowpipe, and Cortex AI.

4. **Ongoing Cost Monitoring** — Create persistent monitoring views, configure cost anomaly alerts for credit spikes, and schedule a recurring cost review report delivered to your notification endpoint.

## Key Features

- **Non-destructive by default** — Tasks 1 and 4 are read-only diagnostics. Task 2 generates ALTER WAREHOUSE statements for review only — nothing is auto-applied.
- **Conditional tasks** — Warehouse optimization, budget governance, and alerts are gated by your answers. Only the work you need is shown.
- **Works at any scale** — From single-warehouse accounts to large multi-team deployments.
- **Complements existing blueprints** — Data Product Setup handles per-product resource monitors; this blueprint operates at the account/org level.

## Blueprint Structure

```
blueprints/
  blueprint_2c8f4b9e.yaml       # Blueprint definition
tasks/
  task_a1f37d82.yaml            # Task 1: Cost Visibility & Attribution (always runs)
  task_b5c29e34.yaml            # Task 2: Warehouse Optimization (gated)
  task_c8d14f76.yaml            # Task 3: Budget & Governance Controls (gated)
  task_d7e25a91.yaml            # Task 4: Ongoing Cost Monitoring (always runs)
steps/
  step_3b7f1c2a/                # 1.1 Analyze Warehouse Credit Consumption
  step_8e4d5f93/                # 1.2 Analyze Serverless & Storage Costs
  step_6a2c9b7d/                # 1.3 Build Cost Attribution Views
  step_f1b8e3c4/                # 2.1 Identify Idle & Underutilized Warehouses
  step_9d5a7f26/                # 2.2 Right-Size Warehouses
  step_2e6c8d14/                # 2.3 Optimize Auto-Suspend & Auto-Resume
  step_7b3f9e5a/                # 2.4 Configure Query Timeout Controls
  step_4c1e8d2b/                # 3.1 Create Account-Level Budgets
  step_5f9a3c67/                # 3.2 Configure Budget Alerts & Actions
  step_1d7e4b38/                # 4.1 Create Cost Monitoring Views
  step_e8b2f5c9/                # 4.2 Configure Cost Anomaly Alerts
  step_9c6d1e3f/                # 4.3 Generate Cost Review Report
definitions/
  questions.yaml                # All questions prompted during the blueprint
samples/
  answers_cost_management.yaml  # Example answers for reference
```

## Prerequisites

- ACCOUNTADMIN or SNOWFLAKE.USAGE_VIEWER for reading Account Usage views
- SYSADMIN for creating views, tasks, and alerts in the governance database
- SNOWFLAKE.BUDGET_ADMIN or ACCOUNTADMIN for Task 3 (Budgets)
- A notification integration must exist before running Tasks 3 and 4
- At least 30 days of warehouse usage history recommended for Task 2

## Usage

Load this blueprint into [Blueprint Manager](https://github.com/Snowflake-Labs/blueprint-manager) and run the workflow. The blueprint will prompt you for configuration values and generate all SQL for review before execution.

Run quarterly to identify new optimization opportunities as your account usage evolves.

## Author

Richie Bachala — [richie.bachala@snowflake.com](mailto:richie.bachala@snowflake.com)
