# Unified Architecture Framework (UAF) — Linked.Archi

> **Disclaimer:** This is not an official OMG document. The ontology files in this
> directory are an independent RDF/OWL representation of UAF concepts for use within
> the Linked.Archi architecture knowledge graph.

## Overview

The Unified Architecture Framework (UAF) is an OMG standard that provides a unified
architecture framework superseding DoDAF, MODAF, and NAF. UAF organizes architectural
data across **10 viewpoints** and **11 aspects**, defining approximately 288 metaclasses
across multiple domains.

UAF supports capability-based planning, service-oriented architecture, and enterprise-wide
architecture governance. It is designed for defense, government, and complex enterprise
environments requiring rigorous architecture descriptions conforming to ISO/IEC/IEEE 42010.

## Standards Referenced

| Document | Formal ID |
|----------|-----------|
| UAF 1.2 Specification | formal/2025-10-01 through formal/2025-10-07 |
| UAF Profile (UML) | formal/2025-10-01 |
| UAF Domain Metamodel | formal/2025-10-02 |
| UAF Traceability | formal/2025-10-03 |

- **Source:** <https://www.omg.org/spec/UAF/1.2/>
- **Predecessor frameworks:** DoDAF 2.02, MODAF 1.2, NAF 4.0

## UAF Grid Structure

UAF uses a grid of **Viewpoints × Aspects**:

### Viewpoints (10)
1. **Architecture Management (Am)** — governance, stakeholders, architectural descriptions
2. **Strategic (St)** — vision, goals, capabilities, drivers
3. **Operational (Op)** — activities, performers, exchanges (implementation-independent)
4. **Services (Sv)** — service-oriented architecture
5. **Personnel (Pr)** — organizations, persons, posts
6. **Resources (Rs)** — systems, platforms, functions (implementation-specific)
7. **Security (Sc)** — assets, controls, enclaves
8. **Projects (Pj)** — delivery projects, milestones, phases
9. **Standards (Sd)** — applicable standards and protocols
10. **Actual Resources (Ar)** — deployed instances

### Aspects (11)
1. **Motivation** — why (vision, goals, drivers)
2. **Taxonomy** — hierarchical classification
3. **Structure** — internal composition
4. **Connectivity** — connections and interfaces
5. **Processes** — behavioral flows
6. **States** — state machines
7. **Sequences** — ordered interactions
8. **Information** — data models
9. **Constraints** — rules and policies
10. **Roadmap** — temporal evolution
11. **Traceability** — cross-viewpoint mappings

## File Inventory

| File | Description |
|------|-------------|
| `uaf-onto.ttl` | Main ontology — UAF metaclasses and relationships |
| `uaf-metamodel.ttl` | Metamodel manifest — aggregates all resources |
| `uaf-tax.ttl` | SKOS taxonomy — classification by viewpoint and aspect |
| `uaf-viewpoints.ttl` | Viewpoint definitions — arch:Viewpoint instances |
| `uaf-shapes.ttl` | SHACL shapes — domain/range constraints |
| [uaf-archimate](https://meta.linked.archi/crossmappings/uaf-archimate), [uaf-dodaf](https://meta.linked.archi/crossmappings/uaf-dodaf), [togaf-uaf](https://meta.linked.archi/crossmappings/togaf-uaf) | Cross-language SKOS mappings — UAF ↔ ArchiMate 3.2 / 4.0, UAF ↔ DoDAF, TOGAF ↔ UAF |

## Namespaces

| Prefix | Namespace |
|--------|-----------|
| `uaf` | `https://meta.linked.archi/uaf/onto#` |
| `uafmm` | `https://meta.linked.archi/uaf/metamodel#` |
| `uaftax` | `https://meta.linked.archi/uaf/tax#` |
| `uafvp` | `https://meta.linked.archi/uaf/viewpoints#` |
| `uafsh` | `https://meta.linked.archi/uaf/shapes#` |

## Cross-Language Integration

UAF concepts integrate with other Linked.Archi modeling languages:

- **ArchiMate 3.2** — `uaf:Capability` ↔ `am:Capability` (closeMatch), service and
  organizational concepts mapped via relatedMatch
- **DoDAF 2.02** — Direct lineage mappings (closeMatch) for most operational and
  capability concepts
- **Core ontology** — All UAF elements extend `arch:Element`; all qualified relationships
  extend `arch:QualifiedRelationship`

## Validation

See the [Linked.Archi validation guide](https://meta.linked.archi/docs/guide/validation/) for SHACL checks. The local UAF shapes are in [`uaf-shapes.ttl`](uaf-shapes.ttl).

## Trademark Notice

UAF®, Unified Architecture Framework®, and the UAF logo are registered trademarks of
the Object Management Group, Inc. (OMG). DoDAF is a trademark of the U.S. Department
of Defense. MODAF is a trademark of the UK Ministry of Defence. NAF is a trademark of
NATO. All other trademarks are the property of their respective owners.

This work is licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/).
