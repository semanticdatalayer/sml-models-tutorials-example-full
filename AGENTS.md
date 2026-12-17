# Guide for agents

This repo is a reference SML model covering the full SML feature surface (~36k tokens). Do not load it whole.

1. Writing SML from scratch? Load [sml-models-tutorials-example-small](https://github.com/semanticdatalayer/sml-models-tutorials-example-small) first.
2. Find the feature in the `README.md` feature index, then open only that file.
3. Check property names and allowed values in the spec: [sml-reference](https://github.com/semanticdatalayer/SML/tree/main/sml-reference). If this model and the spec disagree, follow the spec.
4. Run `sml-cli validate <folder>` on your model. A clean result does not prove that it deploys or returns correct numbers.

## Engine rules

Mistakes `sml-cli validate` does not catch. Follow them when you write SML from this model.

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

## Not in SML

Do not invent constructs for these.

- Parent-child hierarchies: not in the spec.
- Native SCD2: SML has no construct for it. Product, Store and Web Site model it as data only; the engine does not use start/end dates as an as-of range.
