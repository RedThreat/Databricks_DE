# Modern Gold-Layer Use Cases — Lecture Notes

*Notes written 15 Dec 2026*

Module 2.1 of the Analytics Engineer learning path (10 min): three pillars — ML features, business metrics and data sharing.

## Overview

Module 1 covered the classical modeling approaches that organize Bronze and Silver. This lecture covers what happens after modeling: how Gold tables serve three pillars of the Lakehouse, each with its own consumption pattern, governance model and Databricks primitives.

**Learning objectives** — by the end of this lecture you should be able to:

1. Explain how Feature Store tables serve the ML pillar and prevent training/serving skew.
2. Describe how Metric Views provide governed, reusable business metrics for the Analytics/BI pillar.
3. Identify how OpenSharing enables cross-organization data collaboration without copying data.
4. Place each use case on the medallion architecture and in Unity Catalog.

## The Gold layer: where modeling meets consumption

Silver organizes and integrates data (3NF, Kimball dims/facts, Data Vault); Gold is where it becomes **consumable** — not one layer but three specialized consumption paths from the same upstream data, for three different audiences.

![One Silver layer, three Gold consumption pillars](../assets/2-1-gold-pillars.png)

- **Feature Store** (ML): cares about entity keys, feature freshness, and training and serving computing identical values.
- **Metric Views** (Analytics/BI): cares about governed metric definitions that give the same numbers whichever team or tool queries them.
- **OpenSharing** (Collaboration): cares about controlled, auditable, always-current access beyond the organization, without stale copies.
- **Unity Catalog** permissions, lineage, tags and audit logs work identically for a Feature Table, a Metric View and a Share.

## Pillar 1: Feature Store (ML)

The same feature values must be available at training and inference time. If features are computed separately for each stage, small differences cause **training/serving skew** and models degrade silently. A feature store defines each feature once and serves it to both paths.

| Without a Feature Store | With a Feature Store |
| --- | --- |
| Feature logic (e.g. `avg_order_value`) re-implemented in notebooks, training jobs and serving endpoints | One definition feeds training, batch and real-time via the same `FeatureLookup` call |
| Subtle drift in null handling or edge cases between paths | Training = serving by construction |
| Silent model degradation — predictions drift before anyone notices | Features governed as first-class UC assets: lineage to Silver, tags |
| No shared discovery across teams | Discoverable and reusable across teams (Catalog Explorer, Features UI) |

Feature Engineering **reduces** skew risk, but feature pipelines and online sync still need validation and monitoring.

### How it works

1. **Silver** dims/facts (e.g. `refined_customer`, `refined_orders`) go through **feature engineering**, which aggregates per-entity metrics.
2. The result is a **Feature Table**: a UC managed Delta table in Gold with declared primary keys — wide and denormalized, one row per entity.
3. The same table serves **training**, **batch inference** and, through the **Online Store** (a separate Lakebase-backed key-value store synced from the offline table), **real-time** serving. `FeatureLookup` routes to the right backend at runtime.

| customer\_id (PK) | total\_orders | avg\_order\_value | total\_spending | market\_segment |
| --- | --- | --- | --- | --- |
| 42 | 7 | 28,410.50 | 198,873.50 | AUTOMOBILE |
| 87 | 12 | 15,220.00 | 182,640.00 | BUILDING |
| 153 | 3 | 42,100.33 | 126,301.00 | MACHINERY |

### The API

- `FeatureEngineeringClient.create_table()` registers a table with a `primary_keys` list; `timestamp_keys` enables **point-in-time correct joins** for training.
- `write_table(mode='overwrite')` populates it; `mode='merge'` supports incremental updates.
- `register_table()` declares an **existing** UC managed table as a feature table without rewriting data — low-friction migration.
- `log_model()` through the Feature Engineering client records the feature lookups as model metadata, so a serving endpoint fetches fresh values by key automatically.
- The legacy `FeatureStoreClient` is **deprecated**; `FeatureEngineeringClient` requires a Unity Catalog-enabled workspace.

### When to reach for it

| Good fit | A plain Gold table may suffice |
| --- | --- |
| Multiple models reuse the same derived data (feature code copied between notebooks is the signal) | Single daily batch model |
| Real-time inference at low latency (a plain Gold table can't serve a REST endpoint at that speed) | No real-time serving requirement |
| Training/serving parity must be auditable | No cross-team reuse yet |
| Cross-team feature discovery is a priority |  |

Start with a Gold table; migrate with `register_table()` when a second consumer appears or real-time serving is needed.

## Pillar 2: Metric Views (Analytics/BI)

Analysts and dashboard authors face **metric drift**: teams compute the same metric from the same Gold tables slightly differently ("revenue" includes returns in one report, not in another). A Metric View defines the metric once in Unity Catalog, and every dashboard, notebook and Genie Agent consumes that governed definition.

### The problem: two dashboards, two numbers

Both say "Revenue by Nation" over `gold.fact_orders`, but disagree:

```sql
-- Finance: excludes fulfilled orders
SELECT nation_name, SUM(total_price) AS revenue
FROM gold.fact_orders
WHERE order_status != 'F'
GROUP BY nation_name;

-- Sales: no filter, includes all statuses
SELECT nation_name, SUM(total_price) AS revenue
FROM gold.fact_orders
GROUP BY nation_name;
```

Drift is hard to detect because each dashboard looks right in isolation; it surfaces when two reports land side by side in front of the CFO.

### The fix: define once, query with `MEASURE()`

```sql
CREATE OR REPLACE VIEW gold.total_revenue
WITH METRICS LANGUAGE YAML AS $$
version: 1.1
source: gold.fact_orders
filter: order_status = 'O'
dimensions:
  - name: nation_name
  - name: order_date
  - name: market_segment
measures:
  - name: revenue
    expr: SUM(total_price)
$$;

-- Both dashboards now run the same query
SELECT nation_name, MEASURE(revenue) AS revenue
FROM gold.total_revenue
GROUP BY nation_name;
```

If the business changes the definition (e.g. include all statuses), the data team updates the Metric View once and every consumer reflects it immediately.

### How Metric Views work

**Gold tables** (facts, dims) → **Metric View** (YAML in UC) → AI/BI Dashboards, Genie Agents, SQL notebooks (also SQL editors and alerts).

| YAML key | Role |
| --- | --- |
| `version` | Must be `1.1` |
| `source` | Source table; sets the lineage pointer |
| `filter` | Permanent row filter that applies to every consumer and **cannot be overridden** |
| `dimensions` | Valid slices, including derived expressions like `DATE_TRUNC('MONTH', o_orderdate)` |
| `measures` | Named aggregate expressions, queried with `MEASURE()` |

- **Composability:** a measure can reference measures from another Metric View ("revenue per customer" from "total revenue" and "customer count").
- **Materialization:** frequently queried metrics can be pre-computed and incrementally refreshed; the engine rewrites queries to use them automatically.
- **Requirements:** a SQL warehouse or **DBR 17.3+**, `SELECT` on the source table, plus `CREATE TABLE` and `USE SCHEMA` on the destination schema.
- As UC objects, Metric Views inherit access control, lineage and discoverability; adding `synonyms` per dimension and measure improves Genie's natural-language matching.

### When to reach for it

| Good fit | A Gold view or table may suffice |
| --- | --- |
| Multiple dashboards report the same KPI | Single dashboard, single author |
| Business users query metrics via Genie | Ad-hoc analysis, not a recurring KPI |
| Metric definitions need versioning and governance | Metric not shared across teams |
| Finance or compliance requires consistent calculation (an auditable record, not a SQL snippet in a dashboard) |  |

Start with a Gold view; introduce a Metric View when a second team asks "what does this number mean?" or two reports disagree.

## Pillar 3: OpenSharing (Collaboration)

When data must leave the organization — a partner needs the product catalog, a subsidiary needs aggregated financials, a regulator needs audit data — the traditional answer is CSV exports, SFTP or replicated databases. OpenSharing replaces that with a governed, **open protocol for sharing live UC managed tables without copying data**.

| Without OpenSharing | With OpenSharing |
| --- | --- |
| Export to CSV/Parquet, email or SFTP | Recipients read live data via an open protocol |
| Stale the moment it's sent | Always current, no stale exports |
| No access control after export: it can be forwarded or kept forever | Provider controls access and can revoke at any time |
| No lineage or audit trail | Full audit trail in Unity Catalog |

### How the protocol works

- Short-lived **pre-signed URLs** to the underlying Parquet files are issued at query time; data reaches the recipient's compute only transiently, with **no persistent copy**.
- OpenSharing is an open protocol governed by the **Linux Foundation**. Recipients don't need Databricks: open-source clients for Python, Spark, pandas, Power BI, Tableau, Snowflake and Trino (Iceberg REST Catalog clients secured with OIDC federation).
- Same-cloud-region sharing has **no egress cost**; cross-region or cross-cloud may incur standard cloud fees.

### Setting it up

```sql
-- 1. Create a share
CREATE SHARE partner_share;

-- 2. Add a Gold table to it
ALTER SHARE partner_share ADD TABLE gold.mart_revenue_by_nation;

-- 3. Create a recipient and grant access
CREATE RECIPIENT acme_corp;
GRANT SELECT ON SHARE partner_share TO RECIPIENT acme_corp;
```

| Concept | What it is | Notes |
| --- | --- | --- |
| **Share** | Named UC container holding references to tables or views | Needs `CREATE SHARE` on the metastore; the owner must keep `SELECT` on every included table |
| **Recipient** | Team, org or partner granted access — internal or external | Properties (`databricks.accountId`, `databricks.metastoreId`, `databricks.name`) usable with `CURRENT_RECIPIENT()` in partition filters, to scope rows per recipient without a share each |
| **Provider** | Data owner; controls what is shared and with whom | Revokes by deleting the recipient or removing the grant; all queries are logged in UC |

### Key `ALTER SHARE` options

- `WITH HISTORY` shares the full Delta log, so recipients can use time travel and streaming reads — the **default for new table additions since DBR 16.2**.
- `PARTITION (col = value)` with `AS alias` shares a subset of rows under another name (e.g. `revenue_2024` exposes only the 2024 partition).
- `ADD SCHEMA gold.public_metrics` includes all **current and future** tables, views and volumes in the schema.
- Databricks-to-Databricks: the recipient mounts the share as a **read-only UC catalog** using their metastore ID (`cloud:region:uuid`); no credential files change hands.

**Modeling implication:** a share exposes the Gold table **as-is**, and external recipients don't get workspace notifications about breaking changes. Design shared tables with a stable schema, clean column names, consistent grain and the right aggregation level. UC lineage shows which recipients query which tables, so unused shares can be retired.

### When to reach for it

| Good fit | Direct table access may suffice |
| --- | --- |
| External partners need curated data (no credentials to your storage) | All consumers in the same UC metastore |
| Internal teams across **different metastores** | Standard grants and views give enough access control |
| Regulatory reporting needs controlled, auditable access (plus row/column filtering via dynamic views) | No cross-organization sharing requirement |
| Data products published for broad consumption |  |

## The three pillars side by side

The pillars aren't mutually exclusive: one Gold table (e.g. `gold.mart_revenue_by_nation`) can be registered as a feature table via `register_table()`, wrapped in a Metric View and added to a share at the same time, all over the same Delta files and UC permissions. The pillar is chosen by **consumption pattern**, not by storage.

| Dimension | Feature Store | Metric Views | OpenSharing |
| --- | --- | --- | --- |
| Pillar | Data Science / ML | Analytics / BI | Collaboration |
| Primary consumer | ML models, serving endpoints | Dashboards, Genie, analysts | Partners, external teams, regulators |
| Problem solved | Training/serving skew | Metric drift across reports | Stale exports, ungoverned access |
| Gold artifact | Feature table (Delta + SDK metadata) | Metric view (YAML in UC) | Share + recipient (UC objects) |
| Modeling impact | Wide, denormalized, entity keys (normalization hurts `FeatureLookup`) | Star schema with well-named measures and dims; resolve complex joins in Gold, not in the YAML | Stable schema, clean column names, appropriate aggregation |

## Conclusion

**Key takeaways (from the lecture)**

- The Gold layer serves three pillars: ML (Feature Store), Analytics/BI (Metric Views) and Collaboration (OpenSharing).
- Each pillar has its own Databricks primitives, all governed by Unity Catalog.
- Feature Store prevents training/serving skew by defining features once.
- Metric Views prevent metric drift by defining business metrics once in YAML.
- OpenSharing enables governed, live data access without copying or exporting.
- A single Gold table can feed all three pillars at once.

Next: lecture 2.2 combines Inmon, Kimball and Data Vault on one Lakehouse, and Demo 2.3 builds both paths live.

**Exam tips** (my own addition, not lecture content)

- Match problem to pillar: *skew* → Feature Store, *drift* → Metric Views, *stale exports / partner access* → OpenSharing.
- Use `FeatureEngineeringClient`, not the deprecated `FeatureStoreClient`. `register_table()` = existing table, no rewrite; `timestamp_keys` = point-in-time joins; `log_model()` = lookups stored with the model.
- Metric Views: `WITH METRICS LANGUAGE YAML`, `version: 1.1`, queried with `MEASURE()`; the `filter` can't be overridden; DBR 17.3+ or a SQL warehouse.
- OpenSharing: no data copy (pre-signed URLs), recipients don't need Databricks, revoke by dropping the recipient or the grant. `WITH HISTORY` is the default since DBR 16.2. Same metastore → just use `GRANT`.
