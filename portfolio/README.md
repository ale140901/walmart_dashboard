# Walmart Dashboard Portfolio

This portfolio documents the process for preparing dashboard data in BigQuery and building the visualization in Looker Studio (formerly Google Data Studio). It is intended to show the reasoning and validation behind each step, not just the finished charts.

## Workflow

1. Inspect and profile the source data in BigQuery.
2. Clean and standardize the data, documenting any assumptions and business rules.
3. Build and validate dashboard-ready views in BigQuery.
4. Connect Looker Studio to those views and build the report.
5. Validate the report against BigQuery results and document design decisions.

## Project notes

The source dataset, table names, field definitions, and business rules have not yet been specified. They should be added here once selected; no schema or metric assumptions are made in this portfolio.

## Project walkthroughs

- [BigQuery: data preparation and views](bigquery/README.md)
- [Looker Studio: report and visualization](looker-studio/README.md)
