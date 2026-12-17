# SML Example: Full

Reference. Find the feature in the index, open only that file.

TPC-DS retail model (Snowflake `atscale_tutorial_data.tpcds`), SML 1.8. It covers the SML feature surface with realistic metrics and dimensions. Do not load it whole. New to SML? Start with [sml-models-tutorials-example-small](https://github.com/diannewood/sml-models-tutorials-example-small).

Check it with `sml-cli validate .`. A "latest supported version" warning is expected.

## Models

| Model | Type | Facts | Notes |
|---|---|---|---|
| Retail Sales | model | store_sales, store_returns, inventory | primary, most features |
| Web Performance | model | web_sales | second member of the composite |
| Inventory Snapshot | model | inventory | hidden through catalog `hidden_models` |
| Retail Composite | composite_model | none | Retail Sales + Web Performance |

## Feature index

Feature, then the one file to open.

### Catalog and connection

| Feature | File |
|---|---|
| Catalog version, aggregate tuning, `hidden_models`, `dataset_properties` | `catalog.yml` |
| Connection | `connections/Connection - TPCDS.yml` |

### Datasets

| Feature | File |
|---|---|
| Table dataset, derived `sql:` column with `dialects:` override | `datasets/customer.yml` |
| Several dialect overrides (Snowflake, Databricks, BigQuery) | `datasets/date_dim.yml` |
| `incremental` with `grace_period`, `alternate` cube-preview | `datasets/store_sales.yml` |
| Derived boolean column feeding `count_if` | `datasets/store_sales.yml` |
| Derived boolean from a flag, constant-TRUE column | `datasets/promotion.yml` |
| `immutable: true` | `datasets/income_band.yml`, `datasets/reason.yml` |
| `sql:` dataset with `qds_materialization: true` (1.8), aggregating SQL | `datasets/income_tier.yml` |
| `sql:` dataset of inline literals (row-security entitlements) | `datasets/security_users.yml` |
| Code-keyed level labelled by a derived name column | `datasets/customer_address.yml` |

### Dimensions

| Feature | File |
|---|---|
| Time dimension, month and week hierarchies, `time_unit`, `allowed_calcs_for_dma`, `parallel_periods`, `filter_empty` (`yes`, `always`) | `dimensions/Date Dimension.yml` |
| Calculation group: template members, custom MDX member, `precedence`, `use_input_metric_format` | `dimensions/Date Dimension.yml` |
| unique_name versus label (Calendar Day / Date) | `dimensions/Date Dimension.yml` |
| Second time dimension (second-of-day grain) | `dimensions/Time Dimension.yml` |
| Multi-level hierarchy, compound keys, SCD2 as data, level `aliases`, in-dimension metric, `custom_empty_member` | `dimensions/Product Dimension.yml` |
| Secondary attributes: `folder`, `sort_column`, `contains_unique_names`, `exclude_from_dim_agg`, `exclude_from_fact_agg` | `dimensions/Product Dimension.yml` |
| PII flags `is_excel_pivot_table_property`, `is_user_defined_property` | `dimensions/Customer Dimension.yml` |
| `filter_empty: "no"` | `dimensions/Customer Dimension.yml`, `dimensions/Promotions.yml` |
| Embedded relationships (Customer to Address, to Household) | `dimensions/Customer Dimension.yml` |
| Row-security wiring on an attribute (embedded to `row_security`) | `dimensions/Customer Address.yml` |
| Geography compound keys | `dimensions/Customer Address.yml`, `dimensions/Store Dimension.yml` |
| Two hierarchies over one shared leaf | `dimensions/Customer Demographics.yml`, `dimensions/Store Dimension.yml` |
| Snowflake, 1 hop (Household to income_band) and 2 hops (income_band to income_tier) | `dimensions/Household Demographics.yml` |
| Many-to-many bridge (`m2m: true`) | `dimensions/Return Reasons Bridge.yml`, `dimensions/Return Reason.yml` |
| Degenerate dimension, band label with numeric `sort_column` | `dimensions/Net Profit Tier.yml`, `dimensions/Sales Price Tier.yml` |
| Shared degenerate columns across two facts | `dimensions/Sales Ticket.yml` |
| `default_member` with `apply_only_when_in_query`, hidden level | `dimensions/Ship Mode.yml` |
| In-dimension metric (must stay un-role-played) | `dimensions/Fulfilling Warehouse.yml` |
| SCD2 as data (surrogate leaf, durable id, start/end dates) | `dimensions/Store Dimension.yml`, `dimensions/Web Site.yml` |

### Metrics and calculations

| Feature | File |
|---|---|
| `sum`, `format`, `unrelated_dimensions_handling` (`empty`, and why not `repeat`) | `metrics/Store Sales Amount.yml` |
| `unrelated_dimensions_handling`: `error`, `empty` (more) | `metrics/Store Net Profit.yml`, `metrics/Store Coupon Amount.yml` |
| `count_if` (1.8) | `metrics/Loss Making Sale Lines.yml` |
| `average`, `minimum`, `maximum` | `metrics/Average Store Sales Price.yml`, `metrics/Minimum Store Sales Price.yml`, `metrics/Maximum Store Sales Price.yml` |
| `count distinct`, `estimated count distinct`, `count non-null` | `metrics/Store Distinct Customers.yml`, `metrics/Store Distinct Items Estimate.yml`, `metrics/Store Sales With Promotion.yml` |
| Row count (`count non-null` on a key column) | `metrics/Returns Count.yml` |
| `sum distinct` | `metrics/Web Ship Cost Dedup.yml` |
| `stddev_samp`, `stddev_pop`, `var_samp`, `var_pop` | `metrics/Store Sales Price Std Dev.yml`, `metrics/Store Sales Price Std Dev Pop.yml`, `metrics/Store Sales Price Variance.yml`, `metrics/Store Sales Price Variance Pop.yml` |
| `percentile`: `named_quantiles` (median, quartiles), `custom_quantiles`, `compression` | `metrics/Median Store Sales Price.yml`, `metrics/Store Sales Price Quartiles.yml`, `metrics/Store Sales Price P90.yml` |
| Semi-additive over relationships: `first`, `last`, `last_child` | `metrics/Quantity On Hand BOP.yml`, `metrics/Quantity On Hand EOP.yml`, `metrics/Quantity On Hand Last Child.yml` |
| Semi-additive over a degenerate dimension | `metrics/Store Sales Amount First Ticket.yml` |
| Hidden helper metric | `metrics/Store Row Count.yml` |
| Measure over a derived column | `metrics/Purchased Amount in Store.yml` |
| Guarded ratio (ISEMPTY) | `calculations/Return Rate Pct.yml` |
| Unguarded ratio | `calculations/Average Selling Price.yml` |
| Hidden calc | `calculations/Net Margin Pct Helper.yml` |
| Year to date (`PeriodsToDate`), `mdx_aggregation_function` | `calculations/Store Sales YTD.yml` |
| Prior year (`ParallelPeriod`) | `calculations/Store Sales Prior Year.yml` |
| YoY growth percent, `format: percent` | `calculations/Store Sales YoY Growth Pct.yml` |
| Cross-fact calc (composite only) | `calculations/Cross-Channel Sales Amount.yml` |
| Calc over two facts | `calculations/Net Sales After Returns.yml` |

### Row security

| Feature | File |
|---|---|
| User-scoped attribute filter, `scope: all`, `secure_totals` | `row_security/State Security.yml` |
| Group-scoped fact filter, `scope: fact`, wired in the model | `row_security/Store Security.yml` |
| Entitlement rows | `datasets/security_users.yml` |

### Models

| Feature | File |
|---|---|
| Dual date-leaf role-play (`Sold {0}`, `Return {0}`, `Inventory {0}`), role-played address on two facts (`Sale {0}`, `Return {0}`) | `models/Retail Sales.yml` |
| Compound-key join to an m2m bridge | `models/Retail Sales.yml` |
| Fact row-security relationship (`to: row_security`) | `models/Retail Sales.yml` |
| Degenerate dimensions in `dimensions:`, metrics with `folder` | `models/Retail Sales.yml` |
| `perspectives`, `drillthroughs`, `aggregates`, `partitions`, model `dataset_properties` | `models/Retail Sales.yml` |
| Second model, two role-played dates, un-role-played Customer and Warehouse | `models/Web Performance.yml` |
| Hidden model, role-played inventory date | `models/Inventory Snapshot.yml` |
| Composite model, composite `metrics` and `aggregates` | `models/Retail Composite.yml` |

## Engine rules

Mistakes `sml-cli validate` does not catch.

- Do not `role_play` a relationship that targets a dimension with embedded relationships. The prefix also renames the dimensions reached through them (`Bill State`), so the plain dimension stops joining that fact: sales by `State` return NULL with an unrelated-dimensions warning. Customer joins un-role-played for this reason.
- Do not `role_play` a dimension that carries an in-dimension metric. Fact-measure queries sliced by it crash the planner. Fulfilling Warehouse joins un-role-played.
- Row-security `use_filter_key: true` with `scope: all` errors on SQL queries (`Unexpected result type from provider query`). Use `false`.
- Row-security `scope: related` secures dimension-only queries only. Once a measure is selected it is not applied. Use `all` or `fact` to secure measure queries.
- A fact-scoped row-security join filters only the fact it starts from. Join every fact that has the secured key, or ratios across facts compare filtered rows with unfiltered ones.
- An attribute filter with `scope: all` applies once for every path from a fact to the secured dimension. Give every fact the same paths: sales and returns each join Customer Address directly (`Sale {0}`, `Return {0}`) and through Customer. If one fact has fewer paths, ratios across facts compare differently filtered rows.
- Row security applies immediately. The querying login, and the `everyone` group, need rows in `security_users`, or every secured fact query returns NULL.
- MDX uses role-played query names built from each object's `unique_name`, never its label. Calc-group custom `expression` members must be dimension-free when the dimension is only joined role-played.
- A composite aggregate may only use dimensions that are un-role-played in the member models.
- Row security limits which aggregates the engine reads. State Security (`scope: all`, wired in a dimension) keeps the composite aggregate unused; the hinted and system aggregates still serve queries. `agg_store_sales_month` stays unused even without security, cause not found. A UDA may list only row security wired by a model relationship. Design Center also writes `row_security` into a composite aggregate, but `sml-cli validate` rejects it there.
- Do not count rows by summing a constant `sql: "1"` column. Under `scope: all` row security the engine pads the fact with outer joins and counts the padding rows. Use `count non-null` on a key column (`metrics/Returns Count.yml`).
- With State Security on, grouped queries return one extra row whose dimension values and measures are all NULL. It comes from the same outer joins; ignore it.
- A raw `sql:` dataset is sent to the warehouse as written. Quote identifiers yourself, and query it once after deploying; validate and deploy do not run it.

## Deploy

`security_users` ships with the placeholder login `example_user`. Before deploying, replace it with a real engine login in both the `sql:` and the Snowflake `dialects:` copy. Otherwise secured queries return NULL.

```bash
sml-cli validate .
ATSCALE_API_URL=<base-url> ATSCALE_API_TOKEN=<token> sml-cli atscale-deploy .
```

The connection is `Snowflake`, `atscale_tutorial_data.tpcds`. Change `connections/Connection - TPCDS.yml` for another warehouse.

## Data quirks

TPC-DS is generated data. These come from the data, not the model:

- Store and web net profit are negative overall. Sales run from 1998 to early 2003, so 2003 growth figures look like a collapse.
- Some names repeat under different keys: return reason "reason 31", promotion names, web site names, brands. Levels key on the id, so each stays a separate member.
- Some attributes have one value: Company and Division ("Unknown"), Container, Promotion Purpose, Site Class.
- `d_weekend` marks Friday and Saturday. `d_week_seq` weeks run Tuesday to Monday, which is why Calendar Week uses its own Sunday-start column.
- Some customers, items and addresses have NULL names or keys, so NULL members appear.

## Not included

- Parent-child hierarchies: not in the spec.
- `constraint_translation`: in the spec, but no column in this data suits it.
- `packages`: in the spec ([package.md](https://github.com/semanticdatalayer/SML/blob/main/sml-reference/package.md)), left out so this catalog validates alone.
- `overrides`: for migrating existing models, not for new ones.
- Native SCD2: SML has no construct for it. Product, Store and Web Site model it as data only; the engine does not use start/end dates as an as-of range.
