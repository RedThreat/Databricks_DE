# Defining Data Products — Lecture Notes

*Notes written 15 Dec 2026*

Module 3.1 of the Analytics Engineer learning path (15 min): from datasets to discoverable, trustworthy products.

## Overview

Modules 1 and 2 built tables: 3NF, star schemas, vault artifacts, feature tables, metric views. But a table sitting in a schema is not a product: a product has an owner, a contract, discoverability and governance. This lecture covers what turns a dataset into something other teams can rely on without asking the person who built it.

**Learning objectives** — by the end of this lecture you should be able to:

1. Explain why treating data as a product improves trust and adoption.
2. Name the DATSIS properties that define a data product.
3. Map each property to a Unity Catalog feature.
4. Identify existing modeling artifacts as candidate data products.

## Why treat data as a product

A well-modeled table that no one can find, trust or attribute to an owner isn't useful. Treating data as a product means the team that builds a dataset also makes it **discoverable, documented, reliable and governed**, so a consumer can use it without a meeting.

- 3NF Silver, a star schema or a Data Vault are correct engineering, but a table can be architecturally right and still deliver no value if no one outside the team can rely on it.
- **The gap is organizational, not technical.** A new analyst asks what modeling can't answer: which tables are canonical, who owns this, when was it last updated, does it include returns, what does this column mean?
- Without answers, analysts **ask the author** (bottleneck), **use the table wrongly** (errors) or **build their own copy** (duplication).
- Unity Catalog supplies the contract's infrastructure: tags for discovery, comments for documentation, lineage for trust, grants for access — in one governance plane.

![Domains publish into Unity Catalog; consumers never need the pipeline](../assets/3-1-domains-publishing.png)

- "Publishing" = the domain team assigns ownership, applies tags and comments, and sets grants before consumers see the table.
- Ownership is expressed through the namespace plus `ALTER ... OWNER TO group_name` — a **group**, not a person, so it survives personnel changes.
- Consumers query through Unity Catalog without knowing which pipeline, cluster or schedule produced the data; Catalog Explorer shows owner, tags, lineage and comments next to the table.
- Unity Catalog is the single enforcement point: one permission model, one audit log, one lineage graph, whether the consumer is a SQL warehouse, a notebook or an OpenSharing recipient.

## Central warehouse vs Data Mesh

The data-as-a-product idea comes from **Data Mesh**, an operating model that shifts ownership from a central platform team to the domain teams that produce the data.

| Central warehouse | Data Mesh |
| --- | --- |
| Central team owns all data; every new dataset is a ticket — a bottleneck at scale | Domain teams own their data end-to-end: pipeline, SLA, incident response |
| One model fits all | Domain-specific models with conformed interfaces |
| Pipelines = plumbing | Pipelines = part of the product |
| Governance applied later | Governance from day one, federated rather than centralized in one team |

**Data Mesh is the org model; data products are the deliverable.** You don't need a full Data Mesh: any team can add ownership, docs and SLAs to an existing table, and Unity Catalog makes it practical without restructuring.

| Data Mesh principle | Unity Catalog mapping |
| --- | --- |
| **Domain ownership** | Three-level namespace + `ALTER ... OWNER TO group_name`; the owner controls grant, revoke and drop in that namespace |
| **Data as a product** | Tags, `COMMENT ON`, automated lineage, AI-generated descriptions |
| **Self-serve platform** | Catalog Explorer, UC REST API, OpenSharing, a namespace that works the same across SQL, Python, BI and Jobs |
| **Federated governance** | Central access control enforced across all workspaces, clusters and engines, with row filters, column masks and audit logs |

## DATSIS: what makes a dataset a data product

Six properties from the Data Mesh literature separate a published product from a raw table. Each one fixes a failure mode and maps to a Unity Catalog feature you can configure today.

| Property | Fixes | What it means | Unity Catalog feature |
| --- | --- | --- | --- |
| **D**iscoverable | "No one can find it" | Registered and searchable; tagged by domain, refresh cadence, owner; "what data exists?" answered in minutes | Tags, Catalog Explorer search, AI-generated descriptions |
| **A**ddressable | "The path keeps changing" | One stable name; storage can move, the name doesn't | `catalog.schema.table` in SQL, notebooks, Lakeflow Jobs and OpenSharing |
| **T**rustworthy | "Is it current or correct?" | Published freshness/availability SLAs, quality checks at write time, full lineage, audit trail | UC lineage, Spark Declarative Pipelines expectations, Delta time travel, system tables |
| **S**elf-describing | "I have to ask what columns mean" | Every column commented; table description has grain, owner, refresh; easy sample preview; reviewed AI comments | `COMMENT ON TABLE`, `COMMENT ON COLUMN`, AI-generated summaries |
| **I**nteroperable | "Keys don't align across domains" | Products join on agreed key conventions; join paths visible to BI | Informational PK/FK, conformed keys, OpenSharing (incl. Iceberg REST clients via OIDC federation) |
| **S**ecure | "Access depends on the tool" | Governed in one place; table, row and column controls; masking; one audit log | UC grants, row filters, column masks, dynamic views, `system.access.audit` |

```sql
-- Discoverable
ALTER TABLE gold.kimball_revenue SET TAGS ('domain' = 'finance', 'refresh' = 'daily');

-- Addressable: same name everywhere
SELECT * FROM prod.gold.kimball_revenue;

-- Trustworthy: who read this table?
SELECT * FROM system.access.audit WHERE action_name = 'getTable';

-- Self-describing
COMMENT ON TABLE gold.kimball_revenue
IS 'Daily revenue by nation. Grain: one row per nation. Owner: finance-data-team.';

-- Interoperable
ALTER TABLE gold.fact_orders ADD CONSTRAINT fk_customer
FOREIGN KEY (customer_id) REFERENCES gold.dim_customer;

-- Secure
GRANT SELECT ON TABLE gold.kimball_revenue TO finance_analysts;
```

### Details worth remembering

- **Tags:** key-value pairs on catalogs, schemas, tables, columns, volumes, views and functions; **up to 50 per object**; keys are case-sensitive and can't contain `. , - = / :`. Query them via `information_schema.table_tags` and `information_schema.column_tags`.
- **Addressable:** OpenSharing recipients choose their own shared-catalog name, so the recipient-side three-part name can differ.
- **Lineage** is captured automatically at **column level** across SQL, Python DataFrames and Spark Declarative Pipelines, downstream too (notebooks, Jobs, dashboards in the Lineage tab).
- **AI comments:** generate from metadata and sample values, review, then override with `COMMENT ON`. Put grain, owner and SLA in the table comment.
- **Row filters** are SQL UDFs returning BOOLEAN; **column masks** are SQL UDFs returning the column's type. Both need **DBR 12.2 LTS+** and **can't be applied to views, don't work with time travel, and aren't supported on OpenSharing provider tables**.

## From table to data product

Every table built in the course is a candidate data product; the transformation is six steps, one per DATSIS property. Applied to `gold.kimball_account_balance_by_nation` from Demo 2.3, which "works, but no one knows it exists, who owns it, how fresh it is, or whether they can use it":

1. **Discoverable** — tag it for Catalog Explorer search. Domain, refresh and owner are enough to answer "right table? fresh? who do I contact?"

   ```sql
   ALTER TABLE gold.kimball_account_balance_by_nation
   SET TAGS ('domain'='finance', 'refresh'='daily', 'owner'='finance-data-team');
   ```
2. **Addressable** — already done: `catalog.gold.kimball_account_balance_by_nation` works in SQL, Python, Jobs and OpenSharing.
3. **Trustworthy** — pipeline expectations at write time, UC lineage to source, Delta time travel and system tables for audit. **Data Profiling** adds a scheduled quality monitor (row counts, null rates, distributions, schema drift) writing to a profile metrics table with a dashboard in Catalog Explorer's Quality tab. Monitor types: **Snapshot** (no timestamp column needed), **Time series** (distributions per time window), **Inference** (ML model performance).
4. **Self-describing** — table and column comments with grain, owner and SLA.

   ```sql
   COMMENT ON TABLE gold.kimball_account_balance_by_nation
   IS 'Revenue by nation. Grain: 1 row/nation. Owner: finance-data-team. SLA: 06:00 UTC.';
   ```
5. **Interoperable** — validate the declared grain; add constraints only when key columns are explicitly non-null (this CTAS aggregate checks uniqueness instead of adding a PK to nullable output).

   ```sql
   SELECT nation_name, COUNT(*) AS row_count
   FROM gold.kimball_account_balance_by_nation
   GROUP BY nation_name
   HAVING COUNT(*) > 1;
   ```
6. **Secure** — grant through UC, dynamic views for masking, one audit log. For external consumers, publish via OpenSharing (optionally with partition filters and `WITH HISTORY`). Shares can bundle tables, streaming tables, views, materialized views, volumes, Python UDFs, notebooks and AI models.

   ```sql
   GRANT SELECT ON TABLE gold.kimball_account_balance_by_nation TO finance_analysts;
   ```

**Ownership is the prerequisite for every step:** use schema ownership for the domain boundary, then transfer each published object explicitly — new tables stay owned by their creator until transferred: `` ALTER SCHEMA gold OWNER TO `finance-data-team`  ``.

The result: a new analyst can find it, understand it, trust it, join it and use it without asking the person who built it. The same six steps apply to 3NF Silver, vault Hubs and Satellites, star schemas, feature tables, Metric Views and shares.

### Start small

1. Pick **one** domain.
2. Publish **one** table as a data product.
3. Add ownership, docs, lineage and SLAs.
4. Expand from there — no full Data Mesh or platform rewrite needed.

## Conclusion

**Key takeaways (from the lecture)**

- Data Mesh shifts ownership to domain teams publishing datasets as products.
- A data product is Discoverable, Addressable, Trustworthy, Self-describing, Interoperable, Secure.
- Unity Catalog supplies the concrete features for each property.
- Inmon, Kimball, Data Vault, Feature Store, Metric View and OpenSharing artifacts are all candidate data products.

**Exam tips** (my own addition, not lecture content)

- Spell out DATSIS and match each letter to its UC feature: tags → D, namespace → A, lineage/expectations/audit → T, comments → S, PK/FK + OpenSharing → I, grants/filters/masks → S.
- Assign ownership to a **group**, not a person, so it survives personnel changes.
- Tag limits: 50 per object, case-sensitive keys, no `. , - = / :`.
- Row filters and column masks: DBR 12.2 LTS+, not on views, not with time travel, not on OpenSharing provider tables.
- Data Profiling monitor types: Snapshot, Time series, Inference.
- Audit queries go to `system.access.audit`.
