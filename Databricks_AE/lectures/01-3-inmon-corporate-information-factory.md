# Inmon's Corporate Information Factory — Lecture Notes

*Notes written 15 Dec 2026*

Module 1.3 of the Analytics Engineer learning path (12 min): top-down, integrated 3NF enterprise data modeling.

## Overview

This lecture walks through the Corporate Information Factory (CIF) blueprint: the architecture around the warehouse, how normalization removes redundancy to reach Third Normal Form (3NF), the entity-relationship vocabulary used to describe the result, and how Delta supports the model with PK/FK constraints.

**Learning objectives** — by the end of this lecture you should be able to:

1. Read a CIF architecture diagram and explain how data flows from source to mart.
2. Apply 1NF, 2NF and 3NF to progressively remove redundancy from a flat table.
3. Describe entities, attributes and relationships and map them to tables, columns and foreign keys.
4. Declare constraints on Unity Catalog managed tables and distinguish informational PK/FK from enforced `NOT NULL` and `CHECK`.

## The CIF architecture

The CIF is Inmon's top-down architecture: operational systems land in staging, are integrated into a **single 3NF enterprise warehouse**, then fan out to subject-specific marts — plus an optional ODS for low-latency reads. Change the EDW once and every mart sees it.

![Every mart derives from one integrated 3NF warehouse](../assets/1-3-cif-architecture.png)

| CIF layer | Medallion tier | What happens there |
| --- | --- | --- |
| Staging | **Bronze** | Raw data lands in its original format as UC managed tables; batch and streaming ingestion; no transformation logic |
| Enterprise 3NF Warehouse (EDW) | **Silver** | Disparate sources integrated into a single source of truth. Databricks docs name 3NF and Data Vault as the recommended Silver structures |
| Data marts | **Gold** | Subject-specific dimensional models for Finance, Marketing, Operations; BI tools and SQL Warehouses connect here |

- The EDW is designed **before any mart**, so integration complexity is absorbed once instead of repeated per mart.
- The **Operational Data Store (ODS)** is fed directly from source, bypassing the EDW, to serve near-real-time dashboards that can't wait for the full ETL cycle.
- Because every mart derives from the same EDW, a correction in Silver propagates automatically to every downstream mart and report — this is what makes the warehouse **subject-oriented, integrated, non-volatile and time-variant**.
- On Databricks, Delta Lake provides ACID transactions and schema evolution; Unity Catalog provides governance, lineage and audit trails across all three tiers.

## Normalization: how you get to 3NF

**Third Normal Form** is a design where every non-key column depends only on the primary key, with no redundant data. Normalization reaches it by removing one class of redundancy per step, and each form is a prerequisite for the next.

| Form | Rule | Removes | How |
| --- | --- | --- | --- |
| **UNF** — unnormalized | Starting point | — | Repeating groups, multi-valued attributes and redundant rows coexist; no per-row uniqueness |
| **1NF** — atomic values | One value per cell, each row unique | Repeating groups | Expand each value into its own row |
| **2NF** — no partial dependencies | Meets 1NF + no non-key column depends on only *part* of a composite key | Partial key dependencies | Move that column to its own table keyed on the partial key (only applies to composite keys) |
| **3NF** — no transitive dependencies | Meets 2NF + non-keys depend only on the PK, not on other non-keys | Transitive dependencies | Move the dependent attributes into a separate table |

**Why the order matters:** you can't test for partial dependencies until rows are atomic and unique (1NF), and you can't test for transitive dependencies until partial ones are gone (2NF) — a transitive dependency is a non-key column depending on another non-key column.

### Worked example: an orders spreadsheet

**UNF → 1NF.** The `Items` cell crams several SKUs, quantities and prices into one string — a repeating group.

| OrderID | Customer | Items |
| --- | --- | --- |
| 1001 | Acme Co | SKU-A x2 @ 9.99; SKU-B x1 @ 4.50 |
| 1002 | Globex | SKU-A x1 @ 9.99 |

After 1NF, each line item is its own row. `Customer` now repeats per `OrderID` — acceptable at 1NF, fixed at 3NF.

| OrderID | Customer | SKU | Qty | Price |
| --- | --- | --- | --- | --- |
| 1001 | Acme Co | SKU-A | 2 | 9.99 |
| 1001 | Acme Co | SKU-B | 1 | 4.50 |
| 1002 | Globex | SKU-A | 1 | 9.99 |

**1NF → 2NF.** The composite key is `(OrderID, SKU)`, but `Price` depends only on `SKU` — a **partial dependency**. Move `Price` to a **Product** table keyed on `SKU`; `OrderLine` references it via FK. A price change now updates one row in `Product`.

- `OrderLine(OrderID, Customer, SKU, Qty)`
- `Product(SKU, Price)`

**2NF → 3NF.** `OrderLine` still stores `Customer`. The chain `OrderID → CustID → CustomerName` means `CustomerName` depends on `CustID`, not on `OrderID` — a **transitive dependency**. Split customer into its own table:

| Table | Columns | Example rows |
| --- | --- | --- |
| `Order` | OrderID (PK), CustID (FK) | 1001 → C01, 1002 → C02 |
| `Customer` | CustID (PK), Name | C01 Acme Co, C02 Globex |
| `OrderLine` | OrderID (FK), SKU (FK), Qty | 1001/SKU-A/2, 1001/SKU-B/1, 1002/SKU-A/1 |
| `Product` | SKU (PK), Price | SKU-A 9.99, SKU-B 4.50 |

### Delta Lake considerations

- Delta supports `ARRAY` and `MAP` as first-class types, which can look like a 1NF violation. They're fine for semi-structured **Bronze** data but should not appear in a 3NF **Silver** table modeled for relational integrity.
- In a 3NF Silver table each fact is stored once, so an update changes one row — simplifying `MERGE INTO` deduplication logic.
- Databricks documentation recommends 3NF as one of the primary modeling approaches for the Silver layer.

## ERM: the language of the warehouse

**Entity-Relationship Modeling (ERM)** describes a business domain as the things it tracks, their properties, and how they connect. Every 3NF schema in the course starts from these three constructs.

| Construct | Becomes | Definition | Examples |
| --- | --- | --- | --- |
| **Entity** | Table | A distinct business object to track; must be uniquely identifiable — that identifier is the primary key | Customer, Order, Product |
| **Attribute** | Column | A property or fact about an entity, with a data type (INT, STRING, DECIMAL) and optional constraints like `NOT NULL` | Name, SKU, Price, Qty |
| **Relationship** | Foreign key | A named association between two entities: a column in one table referencing the PK of another. Cardinality (1:1, 1:N, M:N) sets the direction | Customer places Order (CustID FK) |

The ER diagram below applies these to the 3NF orders model from the normalization example (the lecture shows it on a TPC-H slice used in the demos and lab).

![Four 3NF entities linked by foreign keys](../assets/1-3-er-diagram.png)

- **Entity = table:** each entity becomes a UC managed table with a primary key, declared as `CONSTRAINT pk_name PRIMARY KEY (col)`. PK columns must be `NOT NULL`.
- **Attribute = column:** `NOT NULL` is enforced at write time (existing rows are checked when the constraint is added); `CHECK` is also enforced and must be a deterministic boolean expression.
- **Relationship = foreign key:** crow's-foot `Customer ||--o{ Order` means one customer places zero or more orders. On Delta, `FOREIGN KEY` is informational only — it powers ER diagrams in Catalog Explorer and optimizer rewrites with `NOT ENFORCED RELY`, but nothing is checked at write time. The pipeline's `MERGE INTO` with deduplication is the real enforcement point.

## PK / FK constraints on Delta

UC managed tables accept PK/FK declarations, but unlike a traditional RDBMS they are **informational only**; `NOT NULL` and `CHECK` are the constraints actually enforced.

```sql
CREATE TABLE silver.lab_customer (
  c_custkey INT NOT NULL,
  c_name    STRING NOT NULL,
  c_email   STRING,
  CONSTRAINT pk_custkey PRIMARY KEY (c_custkey)
);

CREATE TABLE silver.lab_orders (
  o_orderkey INT NOT NULL,
  o_custkey  INT,
  CONSTRAINT pk_orderkey PRIMARY KEY (o_orderkey),
  CONSTRAINT fk_custkey FOREIGN KEY (o_custkey)
    REFERENCES labuser.silver.lab_customer(c_custkey)
);
```

- `NOT NULL` on `c_name` is enforced; the `PRIMARY KEY` is informational.
- The FK uses the fully qualified three-part name `labuser.silver.lab_customer`, required for cross-schema FK references in Unity Catalog.
- Inserting into `lab_orders` an `o_custkey` that doesn't exist in `lab_customer` **succeeds without error**.

| Constraint | Enforced? | Behavior |
| --- | --- | --- |
| `PRIMARY KEY` | No — informational | Stored in UC metadata; duplicate PKs can be inserted. PK columns must be `NOT NULL` |
| `FOREIGN KEY` | No — informational | Stored in UC metadata; orphaned FKs can be inserted |
| `NOT NULL` | **Yes** | Rejects null inserts; existing rows are verified when the constraint is added |
| `CHECK` | **Yes** | Rejects rows where the deterministic boolean expression is false; existing rows verified when added |

### Why still declare PK/FK

- They document model intent and power **ER diagrams in Catalog Explorer**.
- Declared with `NOT ENFORCED RELY`, they tell the optimizer the pipeline already guarantees integrity, enabling rewrites such as **join elimination**: if a query joins two tables but uses no column from one of them, that join can be dropped.
- Only use `RELY` when the pipeline really enforces the constraint — a false `RELY` on data with FK violations can give **incorrect query results**.
- Enforcement is the pipeline's job, typically `MERGE INTO` with deduplication.

### Requirements

- PK/FK support requires Unity Catalog and Databricks Runtime 13.3 LTS or above; PK is GA from DBR **15.2**.
- `NOT NULL` and `CHECK` have been available since Delta Lake 1.0, with no extra runtime requirement.
- Adding any constraint upgrades the table writer protocol to **version 3 or higher**.

Documentation: UC managed table constraints (AWS · Azure · GCP, linked in the lecture)

## When to use Inmon

Inmon trades delivery speed for integration and audit.

| Fit | Condition | Why |
| --- | --- | --- |
| Good | Large enterprise, many sources | CIF absorbs integration once at the EDW layer; with dozens of systems (ERP, CRM, HR, logistics), integrating once in a 3NF Silver is far cheaper than repeating it per mart |
| Good | Strong governance + audit | Each fact stored once → clear lineage; maps onto regulatory retention in financial services, healthcare, insurance. UC audit trails and column-level lineage extend this |
| Good | Stability > mart agility | If Finance and Marketing must always agree on the numbers, one Silver source of truth gives consistency from day one |
| Poor | Small team, fast delivery | Full enterprise model, agreed integration rules and ETL must exist before the first mart — lead time in months, not weeks |
| Poor | Volatile sources | Frequent source schema changes ripple through the 3NF structure and may cascade to every dependent mart |
| Poor | BI-only use case | One star schema for one team gets integration overhead with no benefit; Kimball (lecture 1.5) delivers faster |

**Coexistence on Databricks:** a common Lakehouse pattern is a **3NF Silver** (Inmon-style integration) feeding **Gold star schema marts** (Kimball-style delivery). Data Vault (lecture 1.4) is the third Silver option: Hubs, Links and Satellites make it easier to add new sources without restructuring existing tables. Databricks documentation lists both 3NF and Data Vault as recommended Silver structures.

## Conclusion

**Key takeaways (from the lecture)**

- CIF = top-down, integrated 3NF warehouse feeding dependent marts.
- Normalization progressively removes redundancy: UNF → 1NF (atomic values) → 2NF (no partial dependencies) → 3NF (no transitive dependencies).
- ERM describes a domain as entities (tables), attributes (columns) and relationships (foreign keys).
- Delta PK/FK are informational (document intent, power ER diagrams); `NOT NULL` and `CHECK` are enforced.
- Inmon fits large enterprises with strong governance needs; less suited to small teams or BI-only use cases.

**Exam tips** (my own addition, not lecture content)

- Partial dependency → 2NF, and only possible with a **composite** key. Transitive dependency (non-key → non-key) → 3NF.
- "Insert a duplicate PK / orphan FK — what happens?" → it **succeeds**. "Insert a null into a `NOT NULL` column / a row failing `CHECK`?" → the transaction **fails**.
- `RELY` enables join elimination, but is only safe if the pipeline guarantees integrity; otherwise results can be wrong.
- The ODS is fed **directly from source**, bypassing the EDW, for near-real-time reads.
- Remember the version numbers: PK GA in DBR 15.2; constraints bump the writer protocol to v3+.
- `ARRAY` / `MAP` columns belong in Bronze, not in a 3NF Silver table.
