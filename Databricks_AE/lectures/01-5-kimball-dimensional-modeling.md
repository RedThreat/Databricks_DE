# Kimball's Dimensional Modeling — Lecture Notes

*Notes written 15 Dec 2026*

Module 1.5 of the Analytics Engineer learning path (12 min): bottom-up star schemas for BI-friendly analytics.

## Overview

This lecture covers the building blocks of dimensional modeling: facts that measure business events, dimensions that describe them, surrogate keys that version dimensions over time, and the star-vs-snowflake layout decision on Delta.

**Learning objectives** — by the end of this lecture you should be able to:

1. Read a star schema and identify the fact grain.
2. Distinguish the four fact table types with concrete examples.
3. Explain why dimension tables use surrogate keys.
4. Choose between SCD Types 0, 1, 2 and 3 for a given attribute.
5. Pick star vs snowflake on Delta.

## Anatomy of a star schema

A star schema has two kinds of tables: a central **fact table** with the measurements of business events, and surrounding **dimension tables** with the descriptive context that makes those measurements queryable. They connect via surrogate keys.

![The fact holds four surrogate FKs and four measures](../assets/1-5-star-schema.png)

|  | Fact table | Dimension table |
| --- | --- | --- |
| Holds | Measurements of a business event | Descriptive context for a fact |
| Shape | Many rows, narrow | Fewer rows, wide |
| Keys | Joins via surrogate FKs | Surrogate PK + natural business key |
| Defined by | Grain = what one row represents | Tracks attribute changes (SCD) |

- `FCT_SALES` holds only **four surrogate FKs** and four measures (`quantity`, `net_price`, `tax_amount`, `total_amount`) — no descriptive text.
- Every relationship is **one-to-many** from dimension to fact: a customer appears in many sales rows, but each sale references exactly one customer version.

### Grain, conformed dimensions and additivity

- **Grain:** here, one row per sale line item. Declaring the grain decides which dimensions are valid — `DIM_DATE` at day granularity is correct; at month granularity it would aggregate wrongly. Mixing grains (line items and order headers in one table) causes double-counting.
- **Conformed dimensions:** `DIM_DATE` and `DIM_PRODUCT` are typically shared across fact tables (Sales, Returns, Inventory) with identical surrogate values, column names and business rules, so analysts can drill across facts without join mismatches.
- **Measure additivity:** `quantity` and `net_price` are **fully additive** across all dimensions. An account balance would be **semi-additive** (summable across customers, not across time). **Non-additive** measures like ratios or unit prices must not be SUMmed — document this at table creation.

## The four fact table types

Not every fact is a single transaction: Kimball defines four shapes, each suited to a different analytical question.

| Type | One row per | Grain in the example | Example | Loading on Delta |
| --- | --- | --- | --- | --- |
| **Transaction** | Event — the most common type and the default | One line item per order | order 1001: product 42 × 2 @ 9.99; product 87 × 1 @ 4.50 | Append-only and immutable; easiest to load; liquid clustering on date and customer keys |
| **Periodic snapshot** | Entity per period, even if no event occurred — state at a point in time | One account per month | account 55: 2024-01 balance 12,400, deposits 3,200; 2024-02 balance 14,100, deposits 2,800 | Bulk load per period; liquid clustering on the period key |
| **Accumulating snapshot** | Business process instance, **updated in place** as milestones are reached | One order; dates fill in as stages complete | order 1001: ordered Jan 5, shipped Jan 7, delivered Jan 10; order 1002: delivered `NULL` (not reached yet) | The only type that uses UPDATE: `MERGE INTO` on milestone columns, with source deduplication before each merge |
| **Factless** | Occurrence of an event, **no numeric measure** — the row is the fact | One student per class per day | student 301, class 12, date 20240115 | Counts come from counting rows; answers "did this happen?" rather than "how much?" |

**Semi-additive measures:** a periodic-snapshot balance can be summed across accounts but not across months — summing January and February balances for the same account is meaningless.

## Dimension tables

Facts measure events; dimensions describe them — the who, what, where and when that give a measure meaning. A dimension is **wide** (many descriptive columns), has **relatively few rows**, is **keyed by a surrogate** the fact references via FK, and is **version-aware** through SCD columns.

| dim\_customer\_key | customer\_id | name | address | segment | start\_date | end\_date | is\_current |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 7 | 42 | Acme Co | 100 Elm St | Enterprise | 2024-01-01 | 2024-05-31 | false |
| 18 | 42 | Acme Co | 200 Oak Ave | Enterprise | 2024-06-01 | NULL | true |

| Column group | Columns | Role |
| --- | --- | --- |
| Surrogate key | `dim_customer_key` | System-generated, identifies **this version**; changes whenever a Type 2 attribute changes; facts reference it as FK |
| Business key | `customer_id` | Natural identifier from the source, stable across versions (42 in both rows) |
| Descriptive attributes | `name`, `address`, `segment` | What BI tools GROUP BY and filter on; kept denormalized so every attribute is one join away |
| SCD tracking | `start_date`, `end_date`, `is_current` | Validity window per version: open row has `end_date` NULL and `is_current = true` |

The address moved from Elm St to Oak Ave, so a new surrogate (18) was created and version 7 was closed with an `end_date`. Facts on key 7 see the old address, facts on key 18 see the new one — this is **SCD Type 2**.

### Wide dimensions and special patterns

- **Flatten hierarchies:** product category, subcategory and supplier live in `DIM_PRODUCT`, not in separate normalized tables.
- **Width is cheap on Delta:** columnar Parquet only reads the columns a query uses — `segment` and `region` from a 30-column dimension reads just those two.
- **Role-playing dimensions:** one physical dimension joined several times under aliases — `DIM_DATE` joined to `FCT_ORDER` on `order_date_key`, `ship_date_key` and `delivery_date_key` plays three roles without three tables.
- **Junk dimensions:** low-cardinality flags with no natural home (`order_type`, `is_online_order`) are consolidated into one junk dimension; the fact carries one FK instead of a dozen flag columns.

## Surrogate keys

A surrogate key is a system-generated integer (or identity column) that identifies a **version** of a dimension row. The business key (`customer_id = 42`) stays the same; the surrogate changes each time the dimension's attributes change.

| Business key | Surrogate | Valid | Address |
| --- | --- | --- | --- |
| customer\_id = 42 | dim\_customer\_key = 7 | 2024-01-01 to 2024-05-31 (closed) | Elm St |
| customer\_id = 42 | dim\_customer\_key = 18 | 2024-06-01 to current (open) | Oak Ave |

Facts point to the surrogate, not the business key: a fact recorded in March references 7 and sees Elm St; a fact recorded in July references 18 and sees Oak Ave. Point-in-time accuracy comes for free.

### Why business keys can't be the dimension PK

- **Business keys change:** acquisitions renumber customer IDs, product restructuring reassigns SKUs — a fact FK on a changing business key makes history unresolvable.
- **Keys are reused across sources:** customer 42 in the CRM is not account 42 in billing. Surrogates are warehouse-generated and unique across all sources.
- **Join performance:** a `BIGINT` surrogate joins faster than a composite key like `(OrderID, LineNum)` or a variable-length string like `product_sku` on a billion-row fact.

### `GENERATED ALWAYS AS IDENTITY` on Delta

- Delta assigns a unique `BIGINT` on every INSERT — no application-level sequencing logic.
- Identity values can't be updated after assignment, and the `ALWAYS` form **rejects any explicit value**. Use `GENERATED BY DEFAULT AS IDENTITY` only when importing rows from an existing warehouse that already has surrogate values.
- Identity columns **cannot be partition columns**.
- For SCD Type 2, each new version row gets a distinct surrogate automatically when `MERGE INTO` inserts it.

## Slowly Changing Dimensions (SCD)

Kimball defines four strategies for handling a change, chosen **per attribute, not per table**: one `DIM_CUSTOMER` can use Type 0 for `original_signup_date`, Type 1 for `email` and `phone`, and Type 2 for `address` and `segment`.

| Type | Strategy | Use for | Example (customer 42) | Result |
| --- | --- | --- | --- | --- |
| **0** | Never change — ignore the new source value | Values that must reflect the initial load: `original_signup_date`, `date_of_birth`, `account_open_date` | Source tries to change signup date 2020-03-15 → 2024-01-01 | No change; original preserved forever |
| **1** | Overwrite — UPDATE in place, no history | Typo fixes, email corrections | `acme@gmial.com` → `acme@gmail.com` | Same row, same surrogate; all historical facts now show the corrected value (intended, the old value had no analytical meaning) |
| **2** | New row per change — close old row, INSERT new one with a new surrogate | Address, segment, anywhere history matters | Elm St → Oak Ave: key 7 closed (`end_date = 2024-05-31`, `is_current = false`), key 18 inserted (`end_date` NULL, `is_current = true`) | Two rows, full history; facts on 7 see Elm St, on 18 see Oak Ave |
| **3** | New column — add a `previous_` column | Only when exactly one prior value is analytically meaningful | `address = 200 Oak Ave`, `previous_address = 100 Elm St` | One row, current + one prior; a second move loses Elm St |

A single `MERGE INTO` handles all types in one pass: Type 1 attributes are updated in `WHEN MATCHED`; Type 2 changes are staged as a close row and an open row (next section).

## SCD Type 2 on Delta

Type 2 is the workhorse for historized dimensions: it needs a surrogate PK, the natural key and effective-date columns. `GENERATED ALWAYS AS IDENTITY` handles the surrogate; `MERGE INTO` closes the old version and inserts the new one in a single statement.

```sql
CREATE TABLE gold.dim_customer (
  dim_customer_key BIGINT GENERATED ALWAYS AS IDENTITY,
  customer_id      INT,
  name             STRING,
  address          STRING,
  start_date       DATE,
  end_date         DATE,
  is_current       BOOLEAN,
  CONSTRAINT pk_dim_customer PRIMARY KEY (dim_customer_key)
);
```

### How the SCD2 MERGE works

1. **Source change:** the pipeline detects a changed attribute by comparing the incoming record with the current active dimension row.
2. **Staging:** it writes **two rows per changed key** — one flagged `merge_type = 'UPDATE'` (close the old version) and one flagged `merge_type = 'INSERT'` (open the new version).
3. **`MERGE INTO dim_customer` from staging**, one atomic statement:
   1. `WHEN MATCHED` on the UPDATE row → set `end_date`, `is_current = false`.
   2. `WHEN NOT MATCHED` on the INSERT row → insert the new version; the identity column assigns the new surrogate, `is_current = true`.

| MERGE clause | Fires for | Supports | Used for in SCD2 |
| --- | --- | --- | --- |
| `WHEN MATCHED` | Source rows matching a target row | UPDATE or DELETE | Close the current active version |
| `WHEN NOT MATCHED` | Source rows with no target match | INSERT only | Insert the new version |
| `WHEN NOT MATCHED BY SOURCE` | Target rows with no source match (DBR **12.2 LTS+**) | UPDATE or DELETE | Expire dimension records that disappeared from the source extract, without a separate UPDATE |

- **Deduplication is required:** Delta MERGE allows at most one source row per target row. Duplicates for the same business key (e.g. two UPDATE rows for customer 42) make the MERGE **fail with a runtime error** — deduplicate the staging query first (window function rank or GROUP BY).
- **Atomicity:** the MERGE is one Delta transaction — either all closes and inserts commit, or everything rolls back; no half-closed versions.

### Loading the fact

- **Current-state attribution** (deliberately): join to `dim_customer WHERE is_current = TRUE`.
- **Historical or late-arriving facts:** range-join the event date to the validity window, end-exclusive: `event_date >= start_date AND (end_date IS NULL OR event_date < end_date)`.
- **Point-in-time queries on existing facts:** join on the surrogate key directly — the fact already holds the surrogate that was current at the time of the sale.

## Star vs snowflake

The last design decision is layout: both use the same fact/dimension vocabulary but differ in how dimensions handle hierarchies. **On Delta, star wins** — use snowflake only when hierarchy semantics genuinely matter.

![Star reaches every attribute in one hop; snowflake adds hops](../assets/1-5-star-vs-snowflake.png)

|  | Star | Snowflake |
| --- | --- | --- |
| Hierarchies (Customer → Nation → Region) | Denormalized into the dimension as columns | Normalized into their own tables |
| Hops from fact | One | Several (`FactSales → DimCustomer → DimNation → DimRegion`) |
| BI tools | Simple joins, fast aggregations | More joins for full hierarchy |
| Storage | Slightly more (repeated hierarchy values) | Less redundant |

Snowflaking is usually selective: in the lecture only the customer hierarchy is snowflaked; `DimProduct` still connects in one hop. "Snowflake" names the diagram shape, from 1990s warehousing literature — **unrelated to Snowflake Inc.**

### Why star wins on Delta

- **Columnar reads:** unused columns are never read, so width doesn't add I/O for narrow queries.
- **Dictionary encoding** compresses repeated strings ("EMEA" in every customer row) to near-zero cost compared with a row-store.
- **Broadcast joins:** a 500,000-row, 30-column flattened `DIM_CUSTOMER` fits in executor memory, so Spark broadcasts it and skips the shuffle. Separate `DimNation` and `DimRegion` don't remove that join — they add two more, each a broadcast or sort-merge shuffle (Photon speeds them up but plan complexity and data movement still grow).

### Optimizing the fact on Delta

- **Data skipping:** Delta collects min/max statistics on the **first 32 columns** at write time, so `WHERE dim_date_key BETWEEN 20240101 AND 20240131` skips files outside the range.
- **Z-ORDER (legacy tables):** `OPTIMIZE fct_sales ZORDER BY (dim_date_key, dim_customer_key)` still works on non-clustered tables, but don't start new Z-ORDER designs.
- **Liquid clustering (recommended):** define cluster keys at creation, change them with `ALTER TABLE` without a full rewrite; Delta reorganizes incrementally during `OPTIMIZE` and handles skew and late-arriving data better than Z-ORDER.

### When snowflake is justified

- The hierarchy entity has its **own lifecycle**, e.g. `DIM_NATION` maintained by another team on a different schedule from `DIM_CUSTOMER`.
- **Extreme scale** (billions of dimension rows, not millions), where removing repeated strings may pay for the extra joins. For most BI workloads on Databricks, star with liquid clustering on the fact is faster.

## Conclusion

**Key takeaways (from the lecture)**

- Star schemas link facts (measures) and dimensions (context) via surrogate keys.
- Four fact types: Transaction, Periodic Snapshot, Accumulating Snapshot, Factless.
- Surrogate keys version dimension rows so facts reference the right point-in-time snapshot.
- SCD Type 2 is the workhorse for historized dimensions; use `MERGE INTO` on Delta.
- On Delta, prefer star over snowflake for BI performance.

**Exam tips** (my own addition, not lecture content)

- Declare the **grain** first; mixing grains (line items and order headers in one fact) causes double-counting.
- Accumulating snapshot is the **only** fact type updated in place; factless has no measure; periodic snapshot balances are **semi-additive**.
- SCD cheat sheet: 0 = ignore, 1 = overwrite (no history), 2 = new row + new surrogate (full history), 3 = `previous_` column (one prior value).
- `GENERATED ALWAYS` rejects explicit values; `GENERATED BY DEFAULT` accepts them (migrations). Identity columns can't be partition columns.
- MERGE with duplicate source rows per key → **runtime error**. `WHEN NOT MATCHED BY SOURCE` needs DBR 12.2 LTS+.
- Historical fact load = range join on the validity window, not `is_current = TRUE`.
- Role-playing = one dimension, many aliases (dates); junk = bundled low-cardinality flags; conformed = shared identically across facts.
- Snowflake the schema ≠ Snowflake the company.
