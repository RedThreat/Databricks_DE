# Lakehouse Architecture Recap — Lecture Notes

*Notes written 15 Dec 2026*

Module 1.1 of the Analytics Engineer learning path (10 min): positioning data modeling within the Databricks Data Intelligence Platform.

## Overview

This lecture sets the scene before the modeling deep-dives: which medallion tier each modeling style targets, and which Delta Lake and Unity Catalog primitives the rest of the course leans on.

**Learning objectives** — by the end of this lecture you should be able to:

1. Place each modeling approach on the Bronze / Silver / Gold medallion.
2. Identify the Delta Lake and Unity Catalog features this course relies on.

## The medallion at a glance

Data flows left to right through three quality tiers, each serving a different downstream consumer — and each tier is also where a different modeling style lives.

![Modeling happens in Silver and Gold, never in Bronze](../assets/1-1-medallion-modeling.png)

Bronze keeps the source as-is; Silver integrates sources (Inmon, Raw Vault); Gold shapes data per consumer (Kimball, marts, feature tables) and feeds BI, ML and data products.

## Where each modeling style lives

Raw shapes stay in Bronze, integration patterns land in Silver, and consumption-oriented models live in Gold.

| Tier | Role | Modeling applied | Why it belongs here |
| --- | --- | --- | --- |
| **Bronze** — faithful capture | Raw ingest, exactly as the source produced it | None: source-shaped, append-only tables | The only design decision is fidelity to the source. Modeling here would require knowing every future use case up front and risks losing raw history. |
| **Silver** — cleansed + conformed | Typed, deduplicated, null-handled, joined; non-aggregated | 3NF / ERM (Inmon), Raw Vault (Data Vault), refined business entities | Integration patterns: the goal is conforming many sources into one coherent model, not query performance. |
| **Gold** — consumption ready | Aggregated, enriched, shaped per consumer (BI, ML, data products) | Star schema (Kimball), Business Vault + marts, materialized views, feature tables | Each structure is shaped around a specific consumer's query pattern. |

### Bronze details

- Column types are preserved as `STRING`, `VARIANT` or `BINARY` to protect against upstream schema drift.
- Append-only: nothing is modified or discarded after landing, so Bronze is the single source of truth that can rebuild every downstream layer from scratch.
- No transformation or quality filtering happens here. Ingestion tools such as **Auto Loader** and **Apache Spark Declarative Pipelines** land data using inferred, evolved or explicitly provided schemas; Silver then validates and conforms those types.

### Silver details

- **Inmon 3NF** eliminates redundancy and enforces referential integrity across enterprise entities — the foundation for a consistent, non-aggregated Silver.
- **Data Vault Raw Vault** separates business keys from descriptive history for auditability, using **Hubs** (business keys), **Links** (relationships) and **Satellites** (history). Sources can load in parallel without coordination, which suits Silver as a multi-source integration point.
- Silver is a conformance checkpoint: it decouples source volatility in Bronze from consumption requirements in Gold.

### Gold details

- Gold is not one monolithic layer but a set of purpose-fit structures.
- **Kimball star schemas** denormalize Silver entities into wide fact and dimension tables that BI tools query with simple joins — trading storage for query speed.
- **Feature tables** serve ML training and serving with pre-computed, point-in-time correct values, registered in Unity Catalog's Feature Store.
- Gold guarantees business alignment and query performance, so consumers never need to touch the complexity of Bronze or Silver.

Documentation: Medallion Architecture ([AWS](https://docs.databricks.com/aws/en/lakehouse/medallion) · [Azure](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion) · [GCP](https://docs.databricks.com/gcp/en/lakehouse/medallion))

## Foundations: Delta Lake + Unity Catalog

Two platform layers do most of the heavy lifting in this course: **Delta Lake** is the open storage and transaction layer, **Unity Catalog** provides governance and discovery. Each contributes four features.

### Delta Lake

| Feature | What it does | Used in the course for |
| --- | --- | --- |
| ACID `MERGE INTO` | Atomically matches incoming rows to existing ones and applies inserts, updates and expiry in a single statement | Every SCD Type 2 update and Data Vault Satellite load in the labs |
| `GENERATED ALWAYS AS IDENTITY` | Auto-increments surrogate keys without a separate sequence object | Stable, platform-managed keys for Kimball dimensions and Inmon entity tables |
| Informational `PRIMARY KEY` / `FOREIGN KEY` | **Not enforced** at write time; stored in table metadata | Lets Unity Catalog render ER diagrams |
| Time travel (`VERSION AS OF <n>`) | Queries prior table versions while log and data files are within retention | Point-in-time investigation, audit and rollback — **not** a long-term backup strategy |

### Unity Catalog

| Feature | What it does | Link to modeling |
| --- | --- | --- |
| Three-level namespace `catalog.schema.table` | Organizes every object in three levels | Catalog per environment (dev/prod), schema per medallion tier or subject domain, table per entity or mart |
| ER diagram rendering | Surfaces the declared PK/FK constraints as interactive ER diagrams in Catalog Explorer | Makes the logical data model visible without a separate modeling tool |
| Lineage Bronze → Silver → Gold | Captured automatically, no instrumentation required | Visual graph of which sources feed each Silver entity and which Gold marts derive from each Silver table |
| Unified governance | One `GRANT` / `REVOKE` model across tables, views, volumes, ML models and feature tables | Access to Gold marts and Silver entities controlled in one place |

Documentation: Delta Lake ([AWS](https://docs.databricks.com/aws/en/delta/) · [Azure](https://learn.microsoft.com/en-us/azure/databricks/delta/) · [GCP](https://docs.databricks.com/gcp/en/delta/)) · Unity Catalog ([AWS](https://docs.databricks.com/aws/en/data-governance/unity-catalog/) · [Azure](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/) · [GCP](https://docs.databricks.com/gcp/en/data-governance/unity-catalog/))

## Conclusion

**Key takeaways (from the lecture)**

- **Bronze** is ingestion, **Silver** is modeled, **Gold** is served.
- Inmon and Data Vault live in Silver; Kimball and Feature Store live in Gold.
- Delta + Unity Catalog provide `MERGE`, identity columns, PK/FK relationships, ER diagrams and lineage out of the box.

**Exam tips** (my own addition, not lecture content)

- Match the pattern to the tier: 3NF and Raw Vault → Silver; star schema, Business Vault, marts and feature tables → Gold. A question that puts modeling in Bronze is almost always the wrong option.
- Delta PK/FK constraints are **informational only** — they are not enforced on write. Uniqueness and referential integrity still have to be handled by your pipeline logic.
- Time travel is for audit, investigation and rollback within retention, not for long-term backup.
- `MERGE INTO` is the go-to answer for SCD Type 2 and Satellite loads; `GENERATED ALWAYS AS IDENTITY` is the go-to answer for surrogate keys.
- Remember the renamed term: **Apache Spark Declarative Pipelines** was formerly Delta Live Tables (DLT).
