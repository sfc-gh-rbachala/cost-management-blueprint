<!-- Author: Richie Bachala (richie.bachala@snowflake.com) -->
In this step, you'll create persistent views in your governance database that attribute credit costs to teams or data products. These views are the foundation for chargeback (billing teams for usage) or showback (reporting usage without billing) workflows.

**Account Context:** Execute DDL from the target account with SYSADMIN role. Views are created in your governance/infrastructure database.

## Why is this important?

Raw `ACCOUNT_USAGE` data doesn't know which team owns which warehouse. Cost attribution requires a mapping layer. Once this view exists, finance and product teams can self-serve cost reports without ACCOUNTADMIN access.

## Prerequisites

- SYSADMIN role (for creating views)
- Governance/infrastructure database must exist (created in Platform Foundation Setup)
- Warehouse naming conventions and/or object tags must be defined

## Key Concepts

**Warehouse Naming Attribution**
Uses warehouse name prefixes to map costs to teams. Example: all warehouses starting with `ANALYTICS_` are attributed to the Analytics team. Simple and requires no schema changes.

**Object Tag Attribution**
Uses Snowflake's `TAG_REFERENCES` view to look up the cost center tag value on each warehouse. More flexible — supports warehouses shared across teams with tag-based splits.

**Chargeback vs. Showback**
- **Showback**: Report usage per team for visibility; no financial impact.
- **Chargeback**: Allocate actual credit costs to team budgets; requires credit price.

## How to Use the Views

After creation, grant SELECT on the views to team leads and FinOps roles:
```sql
GRANT SELECT ON VIEW <platform_db>.COST.V_COST_ATTRIBUTION_DAILY TO ROLE FINOPS_ANALYST;
```

Query the view to generate team-level cost reports:
```sql
SELECT team, SUM(credits_used), SUM(credits_used * 3.00) AS estimated_cost_usd
FROM <platform_db>.COST.V_COST_ATTRIBUTION_DAILY
WHERE usage_date >= DATEADD('month', -1, CURRENT_DATE())
GROUP BY team ORDER BY credits_used DESC;
```

## More Information

* [Object Tagging](https://docs.snowflake.com/en/user-guide/object-tagging) — Tag-based attribution
* [TAG_REFERENCES](https://docs.snowflake.com/en/sql-reference/account-usage/tag_references) — Querying tag assignments
* [CREATE VIEW](https://docs.snowflake.com/en/sql-reference/sql/create-view) — View creation
