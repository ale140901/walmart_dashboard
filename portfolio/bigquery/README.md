# BigQuery: data preparation and views

This walkthrough is the planned preparation layer for the dashboard. Replace the source and field references with the actual dataset details before running queries.

## Steps

1. **Identify the source and grain.** Record the BigQuery project, dataset, source table, what one row represents, the time range, and the meaning of each relevant field.
2. **Profile the raw data.** Check row counts, nulls in important fields, duplicate keys, value ranges, and date coverage. Keep the profiling results so data quality decisions are explainable.
3. **Clean and standardize.** Use explicit column selection and consistent names and types. Document how invalid values, missing values, duplicates, and any domain-specific rules are handled; do not silently discard records.
4. **Create a curated layer.** Put reusable cleaning logic in a clearly named BigQuery view or table. Use a table when a persisted or refreshed result is needed; a standard view stores its SQL, not its result.
5. **Create dashboard views.** Expose only the fields and aggregations required by the report. Keep metric definitions consistent and make the intended grain clear to prevent accidental double-counting.
6. **Validate the outputs.** Compare row counts, totals, date boundaries, and representative filtered results with the source and document any expected differences.
7. **Consider performance.** Avoid selecting unused columns and repeatedly processing raw data. Where data volume and query patterns justify it, evaluate partitioning, clustering, or a materialized view; confirm the result remains correct.

## Document for the portfolio

For each query or transformation, include its purpose, the relevant SQL, the assumptions or business rules, and a brief validation result. Add links to the actual query files here when they are created. The source schema is not present in this repository, so there are no executable SQL examples yet.
