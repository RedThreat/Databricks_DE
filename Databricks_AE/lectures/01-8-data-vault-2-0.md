# Data Vault 2.0 — Lecture Notes

*Notes written 15 Dec 2026*

Module 1.8 of the Analytics Engineer learning path (12 min): auditable, scalable, hash-keyed warehouse modeling.

## Overview

This lecture covers the three core artifacts of Data Vault (Hubs, Links, Satellites), the hash-key mechanics that let them load in parallel, and the layered Raw Vault / Business Vault / Information Mart architecture they sit inside.

**Learning objectives** — by the end of this lecture you should be able to:

1. Explain why Data Vault exists as an alternative to Inmon and Kimball.
2. Identify a Hub, Link and Satellite from their structure.
3. Explain why MD5 hash keys enable parallel loads.
4. Describe the insert-only Satellite load pattern using `hash_diff`.
5. Position the Raw Vault, Business Vault and Information Marts in the architecture.

## Why Data Vault exists

Inmon gives a single integrated 3NF warehouse and Kimball gives BI-friendly stars, but both struggle when audit is mandatory, sources are volatile and teams work in parallel. **Data Vault 2.0 was designed for exactly this**: it separates *structure* (business keys and relationships) from *context* (descriptive attributes), uses hash keys so every table loads independently, and keeps full insert-only history by default.

| Requirement | Data Vault design choice | Where Inmon / Kimball fall short |
| --- | --- | --- |
| **Audit is mandatory** — full history, no overwrites | Insert-only: every row carries `load_ts` and `record_source` and is never deleted or overwritten | Inmon 3NF: a new source can require altering existing tables and reprocessing history that must not change in a regulated environment |
| **Sources are volatile** — schemas change, feeds arrive independently | Additive schema evolution: a new source feed adds new Satellites without touching Hubs or Links | — |
| **Teams work in parallel** — domains load independently | MD5 hash keys: `customer_hk` is derived from `customer_id`, so any team computes it without querying a shared sequence | Kimball: SCD2 dimension loads have a strict dependency order and can't parallelize across teams sharing dimension keys |

## Hubs, Links and Satellites

Data Vault splits a model into three table types — keys, relationships and descriptive history — each with a small, predictable shape.

| Artifact | Holds | Columns | Rules |
| --- | --- | --- | --- |
| **Hub** — business keys | One row per unique business entity; registers that a customer, order or product *exists* | `hash_key` (PK), `business_key`, `load_ts`, `record_source` | No descriptive attributes. One Hub per business concept, however many sources report on it |
| **Link** — relationships | That two or more Hubs are related ("Customer 42 placed Order 1001") | `composite_hash_key` (PK, MD5 of the concatenated parent hash keys), one parent hash key FK per Hub, `load_ts`, `record_source` | Insert-only, one row per unique combination of parents. Relationship termination goes in an **Effectivity Satellite** on the Link, not in the Link |
| **Satellite** — descriptive + history | Attributes describing a Hub or Link | parent `hash_key` (FK), `hash_diff`, descriptive attributes, `load_ts`, `record_source` | Insert-only: a new row each time `hash_diff` changes. **One Satellite per source per context** (CRM address and risk-system credit data live in separate Satellites on the same `customer_hk`) |

![Structure](../assets/1-8-hub-link-satellite.png)

Example data for customer 42 placing order 1001 (TPC-H customer-order slice):

| Table | Rows |
| --- | --- |
| `H_Customer` | customer\_hk `a1d0c6e8…`, customer\_id 42 |
| `H_Order` | order\_hk `b8c37e33…`, order\_id 1001 |
| `L_Customer_Order` | composite\_hk `02493b1f…`, customer\_hk `a1d0c6e8…`, order\_hk `b8c37e33…` |
| `S_Customer` (2 versions) | `a1d0c6e8…` 100 Elm St, Jan 2024; `a1d0c6e8…` 200 Oak Ave, Jun 2024 |
| `S_Order` | order\_hk `b8c37e33…`, amount 1,250.00, status F |

- Hubs have **one row per entity** — they record existence, not change history; the address change is a new Satellite row, never an overwrite.
- **New source? Add Satellites.** An ERP with its own customer attributes adds a new Satellite with its own `record_source` on the same `customer_hk`, with no Hub or Link changes.

## Hash keys and the load pattern

Data Vault keys come from **MD5 hashing**: any input (number, string, concatenated columns) becomes a fixed-length 32-character hex string, and the same input always gives the same output. MD5 is deterministic but **not collision-resistant** — use it only when that compatibility trade-off is acceptable. The ETL computes two hashes per source row:

|  | `hash_key` | `hash_diff` |
| --- | --- | --- |
| MD5 of | Business key(s) only | Descriptive attributes only |
| Identifies | *Which* entity | *What* changed |
| Used in | Hubs (PK), Links (composite PK), Satellites (FK) | Satellites only |
| Changes? | Never — same key = same hash | Yes — new hash = new Satellite row |

**Derived, not generated:** with a database sequence, the Hub must insert first so its surrogate exists before Links and Satellites reference it — a strict serial dependency. With MD5, `md5(UPPER(TRIM(CAST(customer_id AS STRING))))` gives the same result for customer 42 whenever and wherever it runs, so **Hubs, Links and Satellites load in parallel, in any order**, in separate Spark jobs.

### Hashing in action

Source row: `customer_id = 42`, `name = Acme Co`, `address = 200 Oak Ave`, `phone = 555-1234`.

- `customer_hk = MD5(42) = a1d0c6e8…` — only the business key, normalized with `UPPER(TRIM(CAST(…)))`.
- `hash_diff = MD5('{"name":"Acme Co","address":"200 Oak Ave","phone":"555-1234"}') = dc089f48…` — all descriptive attributes in a named JSON structure with explicit nulls.

| Table | Row inserted on first load (2024-06-01) |
| --- | --- |
| `H_Customer` | customer\_hk `a1d0c6e8…`, customer\_id 42, load\_ts 2024-06-01 |
| `S_Customer` | customer\_hk `a1d0c6e8…`, hash\_diff `dc089f48…`, Acme Co, 200 Oak Ave, load\_ts 2024-06-01 |

On the next load with unchanged data, `a1d0c6e8…` already exists in the Hub → **no-op**, and the Satellite recomputes `dc089f48…`, finds it stored → **inserts nothing**.

### Canonicalization contract

- A delimiter alone is not a safe canonical form, because values can contain the delimiter. The demos hash `to_json(named_struct(...), map('ignoreNullFields','false'))`, which keeps field names, order and nulls unambiguous.
- Every pipeline computing a given hash must use the **same types, trimming/case rules, field order and null handling** — a different normalization produces a different key for the same business value.

## How Satellites load

The Hub load is a no-op for known keys; the Satellite asks whether anything changed since the last load — and `hash_diff` answers it.

1. **Source row arrives:** `customer_id = 42, address = 'Oak Ave'`.
2. **ETL computes hashes:** `hash_key = a1d0c6e8…`, `hash_diff = dc089f48…`.
3. **Compare** the incoming `hash_diff` with the latest stored one for that `hash_key`:
   1. **Same → skip.** Attributes identical to the last load: no row inserted, no storage wasted across daily loads.
   2. **Different → INSERT** a new Satellite row with the new `hash_diff`, attributes and current timestamp. The previous row is untouched — full history, no overwrites.

- The comparison is always **one column to one column**, so the cost stays constant however wide the Satellite grows.
- On Databricks, Satellite loads are `INSERT INTO … SELECT` with a `hash_diff` **anti-join** filter — cheap appends without MERGE overhead.

## End-to-end architecture

Hubs, Links and Satellites are one layer of a three-layer pipeline: the **Raw Vault** records, the **Business Vault** interprets, and the **Information Marts** serve BI.

![Raw Vault records, Business Vault interprets, Marts serve BI](../assets/1-8-data-vault-architecture.png)

| Layer | Tier | Role |
| --- | --- | --- |
| **Raw Vault** | Silver | The audit layer: Hubs, Links and Satellites load in parallel, as-is from source, no business rules. Every source correction arrives as a new row alongside the original |
| **Business Vault** | Gold | Business rules on top, without modifying the Raw Vault: **PIT (Point-in-Time) tables** snapshot Satellite state at a chosen timestamp for efficient time-travel queries; **Bridge tables** pre-join Link paths; **Computed Satellites** derive metrics such as customer lifetime value |
| **Information Marts** | Gold | Consumption views for BI, typically Kimball stars: dimensions are Hub hash keys joined to the latest Satellite row; facts come from Link tables joined to their Satellites |

### Delta features that support the architecture

- **ACID transactions:** concurrent Spark jobs load separate Hub, Link and Satellite tables with no partial-write visibility.
- **`MERGE INTO … WHEN NOT MATCHED THEN INSERT`:** the idempotent Hub and Link load — new hash keys are inserted, existing ones silently skipped, so every load is re-runnable.
- **Time travel + Satellite `load_ts`:** two independent audit dimensions — when a file was written to storage vs when the source reported the event.
- **Schema evolution** (`ALTER TABLE ADD COLUMNS` or the `mergeSchema` option) adds new source attributes as Satellite columns without touching Hubs or Links.

## When Data Vault wins

Data Vault pays off when audit, source volatility or parallel team delivery dominate — worth it when **at least two of those three** hold.

| Fit | Condition | Why |
| --- | --- | --- |
| Good | Regulated: finance, health, gov | Every Raw Vault row carries `load_ts` and `record_source` and is never deleted — satisfies BCBS 239, HIPAA and Solvency II directly from raw data |
| Good | Many volatile source systems | One Satellite per source on a shared Hub: CRM, ERP and billing keep independent change history for the same customer; a schema change touches only its own Satellite |
| Good | Parallel teams per domain | Customer and order teams compute the same hash independently; a third team loads the Link without waiting |
| Good | "What did we know, when?" queries | Satellite history plus Delta time travel give two independent audit dimensions |
| Poor | Small team, single source | More tables, more joins at query time, steeper learning curve |
| Poor | BI-only, no audit need | Kimball delivers faster with lower complexity |
| Poor | No need for history | The insert-only machinery adds cost without benefit |

**Why it fits Databricks:** Delta `MERGE INTO`, Photon-accelerated MD5 hashing and Unity Catalog lineage remove the historical pain points, and the insert-only Satellite pattern maps one-to-one to Delta's append semantics.

## Conclusion

**Key takeaways (from the lecture)**

- Data Vault separates structure (Hubs, Links) from context (Satellites) for audit and parallel loading.
- **Hub** = business keys, **Link** = relationships, **Satellite** = descriptive attributes + history.
- MD5 hash keys are derived, not generated, which enables independent parallel loads.
- `hash_diff` makes insert-only change tracking efficient (one comparison per row).
- Raw Vault (audit layer) → Business Vault (rules) → Information Marts (BI consumption).
- Best fit for regulated, multi-source, parallel-team environments.

**Exam tips** (my own addition, not lecture content)

- Identify the table by its columns: business key + `hash_key` only → **Hub**; several parent hash keys → **Link**; `hash_diff` + attributes + `load_ts` → **Satellite**.
- `hash_key` never changes; `hash_diff` changes when attributes change and triggers a new Satellite row.
- "Why can Hubs, Links and Satellites load in parallel?" → keys are **derived (MD5)**, not sequence-generated.
- Hub / Link load = `MERGE INTO … WHEN NOT MATCHED THEN INSERT` (idempotent). Satellite load = `INSERT INTO … SELECT` with a `hash_diff` anti-join.
- Relationship end-dating lives in an **Effectivity Satellite**, not in the Link.
- Raw Vault = Silver, no business rules. PIT, Bridge and computed Satellites = Business Vault (Gold). Information Marts = Kimball stars (Gold).
- New source → new Satellite; Hubs and Links stay untouched.
