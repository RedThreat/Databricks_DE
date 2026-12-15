# Combining Modeling Approaches — Lecture Notes

*Notes written 15 Dec 2026*

Module 2.2 of the Analytics Engineer learning path (10 min): blending Inmon, Kimball and Data Vault on the Lakehouse.

## Overview

A real Lakehouse rarely uses one modeling approach. This lecture maps Inmon, Kimball and Data Vault onto a single medallion, walks through three common blends, and ends with a short matrix for choosing one.

**Learning objectives** — by the end of this lecture you should be able to:

1. Recognize three common hybrid patterns on the Lakehouse.
2. Map each pattern to the medallion architecture.
3. Pick a blend using a simple decision matrix.

## Each approach has a sweet spot

Each tradition is strong on one axis and pays on another. On the Lakehouse, blending is practical because **every artifact is a UC managed table**: lineage, permissions, discovery, ACID and time travel work the same for a Hub, a dim, a fact or a shared view — no separate governance plane per tradition.

| Approach | Solves | Strengths | Trade-offs |
| --- | --- | --- | --- |
| **Inmon (3NF)** | Enterprise-wide inconsistency: normalized Silver is the single source of truth for every Gold mart | Enterprise integration, single source of truth | Slower mart delivery, upfront design |
| **Kimball** | BI delivery speed: fact and all dimensions one join apart | Fast BI, intuitive queries, bottom-up delivery | History needs explicit SCD patterns; less integration focus |
| **Data Vault** | Source volatility and audit: a source schema change adds a Satellite without touching history | Audit trail, parallel ingest, source-system agility | Not directly BI-consumable; more artifacts to operate |

### Industry starting points

| Industry | Typical start | Why |
| --- | --- | --- |
| Retail and consumer goods | 3NF Silver + Kimball Gold | Stable domains with clear order lifecycles; BI speed matters |
| Financial services and insurance | Data Vault Silver | Regulatory lineage (e.g. BCBS 239): every attribute version auditable to its source file |
| Healthcare | Data Vault Satellites | Dozens of hospital systems sending HL7/FHIR with facility-specific schemas, absorbed without cascading rewrites |

## The big picture: approaches blended on one medallion

3NF, Data Vault and Kimball coexist on the same medallion, with Gold feeding the three consumption pillars from lecture 2.1.

![Two Silver paths converge on one Kimball Gold](../assets/2-2-combined-medallion.png)

- **Bronze** ingests all sources raw, before any modeling decision. The same Bronze tables feed both Silver paths at once, so changing Silver approach later needs **no re-ingestion**.
- **Silver holds two parallel structures:** 3NF integrated entities (Inmon-style) and the Raw Vault (Hubs, Links, Satellites), in separate schemas under the same access control and lineage.
- **Business Vault** (Gold) applies business rules to Raw Vault output before the star schemas, so derived attributes and calculated metrics are computed once, not in every report.
- **Star schemas** (Kimball) converge both Silver paths into one BI-consumable interface: a fact joined to conformed dimensions, optimized for Databricks SQL warehouses and dashboards.
- The three pillars all read from the star layer, so the Silver approach is **invisible to consumers**. Permissions, lineage and discovery are enforced once across every object, not per layer or pattern.

## Three common patterns

Three blends cover most real architectures, each a Silver-to-Gold hand-off with a clear trade-off.

| Pattern | Fits | Trade-off | On Databricks |
| --- | --- | --- | --- |
| **1. 3NF Silver → Kimball Gold** | Well-understood domains where enterprise integration matters and BI is the main consumer — the most common starting point (retail, logistics, HR) | Upfront modeling; cross-team agreement on entity definitions before any mart | Silver `MERGE` handles late-arriving records and SCD Type 1; PK/FK are informational, so validation (e.g. the anti-join check in Demo 1.4) verifies integrity; Gold facts use ZORDER on the most-filtered dimension key; materialized views pre-aggregate dashboard metrics |
| **2. Data Vault Silver → Kimball Gold** | Regulated, multi-source or audit-heavy environments | More artifacts to build and maintain: Hub, Links, Satellites per entity, hash keys, load-date stamping | Delta append + load dates keep full Raw Vault history; Spark Declarative Pipelines load Hubs, Links and Satellites in parallel in one DAG; the **Business Vault** applies business rules once before the stars |
| **3. 3NF + Data Vault in Silver** | Large orgs where domains differ: a stable product catalog fits 3NF, volatile telemetry or transactions fit Data Vault | Teams must agree on naming conventions and governance across both Silver styles | Both schemas in the same metastore under separate namespaces; one `GRANT` model and audit log; UC lineage traces any Gold metric through either path to Bronze |

## Choosing a blend

Seven questions, each pointing to a pattern.

| Question | Yes → leans toward |
| --- | --- |
| Small, stable, well-understood domain? | 3NF Silver + Kimball Gold (Pattern 1) |
| Is enterprise-wide integration the priority? | 3NF Silver as the single source of truth (Pattern 1) |
| Regulated, multi-source or audit-heavy? | Data Vault Silver + Kimball Gold (Pattern 2) |
| Do source systems change frequently? | Data Vault absorbs changes via new Satellites (Pattern 2) |
| Are some domains simple while others are complex? | Mix 3NF + Data Vault per domain in Silver (Pattern 3) |
| Do different teams need different levels of history and auditability? | Let each team pick the approach for its domain (Pattern 3) |
| Is fast BI delivery more important than integration? | Kimball Gold directly from Bronze, **skipping Silver integration** — fine for small, well-scoped domains but loses the shared canonical entity layer |

**Blending is normal:** most organizations have at least two domains that score differently, so one pattern across the whole Lakehouse is rare. Tagging schemas with `modeling_approach = data_vault` or `modeling_approach = 3nf` keeps catalog search working across both conventions.

## Conclusion

**Key takeaways (from the lecture)**

- Inmon, Kimball and Data Vault are complementary, not competing.
- Three common blends: 3NF → Kimball, Data Vault → Kimball, 3NF + Data Vault coexisting per domain.
- Unity Catalog provides one governance plane across all patterns.
- The next demo builds two Silver paths from the same Bronze and shows they produce the same Gold answer.

**Exam tips** (my own addition, not lecture content)

- Kimball is the common Gold endpoint of every pattern; Silver is where the choice happens.
- Data Vault Silver needs a **Business Vault** before the star schemas; 3NF Silver feeds the stars directly.
- "Different domains need different things" → Pattern 3 (both styles in Silver). "Regulated / volatile sources" → Pattern 2. "Stable domain, BI first" → Pattern 1.
- Skipping Silver (Kimball straight from Bronze) is valid only for small, well-scoped domains: you lose the canonical entity layer.
- Same Bronze feeds both Silver paths, so switching Silver approach later needs no re-ingestion.
