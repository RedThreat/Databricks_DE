# Data Warehouse Overview — Lecture Notes

*Notes written 15 Dec 2026*

Module 1.2 of the Analytics Engineer learning path (10 min): why data warehouses still matter in a Lakehouse world.

## Overview

This lecture grounds the course in classical warehouse thinking: why analytical workloads need a dedicated system, the properties that define a warehouse, the three modeling traditions to choose between, and the abstraction tiers that turn a chosen approach into physical tables.

**Learning objectives** — by the end of this lecture you should be able to:

1. Distinguish OLTP from OLAP at a glance.
2. List the four Inmon properties that define a data warehouse.
3. Recognize the three classical modeling approaches and their trade-offs.
4. Apply a decision framework to choose between approaches.
5. Follow the CDM → LDM → PDM progression from business intent to physical tables.

## OLTP vs OLAP

The system that records a transaction and the system that reports on it have different query patterns, storage layouts and consistency models — which is why a separate analytical system exists.

| Dimension | OLTP — Transactional | OLAP — Analytical |
| --- | --- | --- |
| Purpose | Record business events | Analyze patterns + trends |
| Queries | Few rows, indexed point lookups | Wide scans, aggregations |
| Schema | Normalized (3NF) | Dimensional, wide, or vault |
| Storage | Row-store | Column-store (Parquet / Delta) |
| Consistency | Row-level, real-time | Eventually consistent |
| Users | Applications | Analysts, BI, ML pipelines |

### Why the two systems have different shapes

- **OLTP** uses a row-store and 3NF because it must write and update individual rows quickly; normalization minimizes the data touched per write.
- **OLAP** uses a column-store and dimensional or vault schemas because queries scan many rows across a few columns and aggregate — column storage reads only the columns referenced.
- **Consistency trade-off:** OLTP enforces row-level real-time consistency to prevent double-booking or lost updates; OLAP tolerates eventual consistency because results are computed over historical snapshots, not live records.

### Why Delta Lake is an OLAP platform

- Delta stores data in **Parquet** (columnar), so a query like `SUM(revenue)` over millions of rows reads only the bytes it needs.
- Delta adds **ACID transactions** on top of Parquet, closing the gap between OLTP and OLAP: write safety of a transactional system with the read performance of a columnar store.
- The OLAP users (Analysts, BI, ML pipelines) map directly to the three Gold consumers from the medallion: BI tools, ML pipelines and data products all read from Gold.

Documentation: Data Warehousing Concepts (AWS · Azure · GCP, linked in the lecture)

## The four properties of a data warehouse

Bill Inmon's 1992 definition still holds: four properties separate a **data warehouse** from any other database, and Delta Lake delivers all four natively — ACID transactions, `MERGE INTO`, time travel and schema evolution map one-to-one to them.

| Property | Meaning | How Delta / Unity Catalog delivers it |
| --- | --- | --- |
| **Subject-oriented** | Organized by business subject (Customer, Order, Product), not by source application | UC three-level namespace `catalog.schema.table`: schemas group tables by business domain, not by ingestion pipeline |
| **Integrated** | One set of names, formats and keys across all sources | Delta PK/FK constraints, consistent column naming enforced in Silver, UC lineage — a "Customer ID" in one source resolves to the same entity as in another |
| **Time-variant** | History preserved, not overwritten | Delta time travel over retention-bounded versions. Defaults: **30 days** table history, **7 days** for deleted data files — not a long-term backup or regulatory archive |
| **Non-volatile** | Append + version, no in-place silent overwrites | Delta's ACID transaction log appends every change as a new version — default behavior of every UC managed table |

Documentation: Data Warehousing Concepts (AWS · Azure · GCP, linked in the lecture)

## The three classical approaches

Three modeling traditions trade off integration effort, time to value and audit fidelity — and they are **not mutually exclusive**: most Lakehouse warehouses blend them, typically a 3NF or Raw Vault Silver feeding a Kimball Gold.

| Approach | Direction | Core idea | Strength | Trade-off |
| --- | --- | --- | --- | --- |
| **Inmon** — Corporate Information Factory (CIF) | Top-down | Integrated 3NF enterprise model feeds dependent marts | Single source of truth: all marts derive from one model, so two versions of an entity never conflict | Long lead time to value: the whole enterprise warehouse must be modeled and loaded before any mart is served |
| **Kimball** — Dimensional | Bottom-up | Star schemas built mart by mart, linked via conformed dimensions | Fast to deliver: each mart is built around one business process, so BI teams see results quickly | Cross-mart integration depends on shared conformed dimensions, which must be defined and maintained across every mart |
| **Data Vault 2.0** | Hub / Link / Satellite | Hashed business keys, insert-only history, parallel loads | Full audit trail: every change appends a new Satellite row with a load timestamp instead of updating in place | Needs a Business Vault on top: raw Vault tables aren't consumer-ready; a Business Vault or Information Mart must interpret them for analysts |

Choosing Data Vault for Silver integration does not prevent Kimball star schemas in Gold for BI. A Raw Vault or 3NF Silver feeding a Kimball Gold combines the auditability and source flexibility of integration modeling with the query simplicity of dimensional modeling.

## Picking an approach

In practice the choice is rarely doctrinal: it falls out of three factors — **audit load**, **source volatility** and **consumer expectations** — each one a question in the decision tree.

![Three questions pick the starting modeling approach](../assets/1-2-decision-tree.png)

- **Audit / regulatory load comes first** because it is the hardest constraint to retrofit: if full history and load lineage must be preserved at the raw layer, no Gold-layer work can recover data overwritten in Silver, so the architecture must commit to Data Vault early.
- **Source volatility** comes second because Data Vault's insert-only, parallel-load design suits sources whose schemas change often, or many independent source teams loading without coordination.
- **Blend** (Silver 3NF + Gold star) is the most common Lakehouse outcome: an Inmon-style Silver as the stable, integrated foundation and a Kimball Gold serving BI without exposing the normalized model.
- **Team structure** is a fourth signal not in the tree: a small BI-focused team benefits from Kimball's faster delivery; a larger enterprise platform team can absorb the build-out of Inmon or Data Vault.

## Modeling tiers: CDM → LDM → PDM

Every data model — Inmon, Kimball or Data Vault — is described at three levels of abstraction. They are not separate projects but views of the same model at increasing detail, and none can be skipped.

| Tier | View | Contains | Owner | Artifact |
| --- | --- | --- | --- | --- |
| **Conceptual (CDM)** | Business view | Core entities (Customer, Order, Product) and how they relate — no column names, types or keys | Business stakeholders, who confirm scope | Whiteboard diagram reviewable by an analyst with no SQL |
| **Logical (LDM)** | Attribute view | Attributes per entity, primary keys, data types, cardinality (1:N vs N:M), normalization rules (3NF or intentionally denormalized) | Data architects | Platform-independent model: describes *what*, not *where* |
| **Physical (PDM)** | Implementation view | UC managed tables with column types and constraints | Data engineers | `CREATE TABLE` DDL with `GENERATED ALWAYS AS IDENTITY` surrogate keys, `PRIMARY KEY` / `FOREIGN KEY` constraints (rendered as ER diagram in UC), **liquid clustering** for new tables |

- Ownership per tier prevents a common failure: engineers committing to a physical schema before the business has agreed on which entities and relationships matter.
- Partitioning and Z-ORDER are kept **only for legacy designs**; new tables use liquid clustering.

Documentation: Delta Lake Constraints (AWS · Azure · GCP, linked in the lecture)

## Conclusion

**Key takeaways (from the lecture)**

- OLTP is *record*, OLAP is *analyze* — Delta is built for OLAP.
- Inmon's four properties (subject-oriented, integrated, time-variant, non-volatile) define what makes a warehouse.
- Inmon, Kimball and Data Vault are complementary, not competing — most Lakehouses blend.
- Audit load, source volatility and consumer expectations drive the choice.
- Every model travels CDM → LDM → PDM: business intent to physical tables.

**Exam tips** (my own addition, not lecture content)

- Memorize the four Inmon properties by name — a distractor like "normalized" or "real-time" is not one of them.
- Top-down = Inmon, bottom-up = Kimball. "Conformed dimensions" always points to Kimball; "Hub / Link / Satellite" and "insert-only" always point to Data Vault.
- Regulatory / full-history requirement → Data Vault, and it must be decided early: history overwritten in Silver cannot be recovered in Gold.
- Know the time travel defaults: 30 days of table history, 7 days for deleted data files.
- Who owns what: CDM = business stakeholders, LDM = data architects, PDM = data engineers. The LDM is platform-independent; only the PDM mentions UC tables, DDL and clustering.
- For new tables the answer is **liquid clustering**, not partitioning or Z-ORDER.
