---
name: guide-data-bi
description: Operating manual for data analysis and business intelligence — cleaning and exploring datasets, SQL, statistics, charts, dashboards, metrics reviews and product analytics tracking plans. Use for CSV/Excel/Sheets data, Postgres/Neon databases, survey results, project metrics and app analytics.
---

# Data Analysis and Business Intelligence Guide

Builds on `guide-core`.

## 1. Purpose and scope

Turn raw data into **checked numbers, honest charts and decisions**. Covers: understanding the data, cleaning, SQL, statistics, visualisation, dashboards, metric definitions and product tracking. Not covered: market data and trading (`guide-stock-research`), ML model training (`guide-ai-engineering`).

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Understand the data and context | `data-context-extractor`, `explore-data` | Google Sheets, Google Drive, Neon |
| Quality | `validate-data`, `data-readiness-check` | — |
| Querying | `write-query`, `sql-queries`, `postgres-patterns`, `clickhouse-io` | Neon (`run_sql`, schema tools) |
| Analysis and statistics | `analyze`, `statistical-analysis` | Python in the workspace; desktop-commander for large local files |
| Visualisation | `create-viz`, `data-visualization` | — |
| Dashboards | `build-dashboard`, `dashboard-builder` | Sheets, Vercel (hosting, gated) |
| Metrics and tracking | `metrics-review`, `product-tracking-audit-current-tracking`, `product-tracking-design-tracking-plan`, `product-tracking-implement-tracking`, `product-tracking-instrument-new-feature` | PostHog (needs sign-in), Vercel analytics |
| Reporting | `status-report`, `xlsx`, `docs` | Google Sheets, Claude Docs |

## 3. What each contributes

- **data-context-extractor** — documents what each table/column means, units, grain and caveats before analysis.
- **explore-data** — shape, types, distributions, missing values, outliers.
- **validate-data** — rules and checks (ranges, uniqueness, referential integrity, totals that tie out).
- **write-query / sql-queries** — correct, readable SQL; **Neon MCP** runs it against my Postgres (read-only by default).
- **statistical-analysis** — the right test, assumptions checked, effect sizes and intervals, not just p-values.
- **data-visualization / create-viz** — chart choice by question; accessible colours; honest axes.
- **build-dashboard** — layout, KPIs with definitions, filters, refresh.
- **product-tracking-*** — event plans that answer specific product questions.

## 4. When to activate them

| Situation | Activate |
|---|---|
| New dataset | `data-context-extractor`, `explore-data`, `validate-data` |
| Question needs a database | `write-query` + Neon |
| Comparing groups or testing a change | `statistical-analysis` |
| Showing results | `data-visualization`; `build-dashboard` if it will be watched over time |
| Instrumenting an app | `product-tracking-design-tracking-plan` → `product-tracking-implement-tracking` |

**Connection check first:** confirm Sheets/Drive/Neon access for the specific file or project. Never run write, delete or migration SQL without approval; Neon exposes destructive tools — use read queries by default. If a data source needs sign-in (PostHog, Hex, Snowflake), stop and ask me.

## 5. How they work together

**Data to dashboard:** source (Sheets/Neon/CSV) → `data-context-extractor` → `explore-data` → `validate-data` → `write-query` or Python transforms (saved as files) → `analyze` + `statistical-analysis` → `data-visualization` → `build-dashboard` → `status-report`.

**Product analytics:** `product-tracking-model-product` (entities, journeys) → `product-tracking-design-tracking-plan` (events, properties, owners) → `product-tracking-implement-tracking` (code) → verify events arrive → `metrics-review` after real usage.

## 6. End-to-end workflow

1. **Question first:** what decision will this analysis inform? Define each metric precisely (numerator, denominator, time window, filters).
2. **Get the data into files** or a queryable store; never estimate numbers in prose.
3. **Profile and validate**; log every cleaning step and rows removed.
4. **Analyse in code** (SQL or Python) so it is reproducible.
5. **Check:** totals tie out to source; spot-check rows by hand; sensitivity to choices.
6. **Visualise** one finding per chart, title states the finding with its number.
7. **Report** answer first, then evidence, caveats and next questions.

## 7. Quality checks and validation

- Row counts and totals reconcile with the source at each step.
- Units, currencies and time zones explicit.
- Statistical claims include method, sample size, effect size and uncertainty.
- Charts: bars start at zero, labelled axes, no misleading dual axes, colour-blind-safe.
- Correlation is not reported as causation.
- Personal data minimised; no sharing of raw personal data in outputs.

## 8. Common mistakes and limits

- Analysing before understanding grain and definitions.
- Silent row drops during joins.
- Averages hiding skew; report medians and distributions.
- Dashboards with undefined KPIs.
- Large files loaded into chat instead of processed in code.
- Hex, PostHog, Snowflake, Databricks are not connected; ask before assuming.

## 9. Reports and deliverables

- **Analysis files:** SQL/Python scripts and cleaned data, reproducible.
- **Findings report** (Doc): answer, charts, method, caveats.
- **Dashboard** (Dashboard artifact or hosted page) with KPI definitions.
- **Tracking plan** (Sheet): event, properties, trigger, owner, question it answers.
- **Data quality log:** checks run, issues found, fixes applied.
