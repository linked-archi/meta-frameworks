# Zachman Framework

SKOS taxonomy, SHACL shapes, deliverable templates, and metamodel manifest for the Zachman Framework for Enterprise Architecture (John Zachman, 1987).

> **Disclaimer:** This is a community semantic representation of the Zachman Framework for interoperability purposes. It is not produced by, endorsed by, or affiliated with Zachman International, Inc. "Zachman Framework" is a registered trademark of Zachman International, Inc.

> **Guide:** For a full introduction with worked examples, see the [Zachman Primer & Classification Guide](https://meta.linked.archi/docs/guide/zachman/modeling-guide/).

## Purpose

The Linked.Archi Zachman asset represents the Zachman Framework as a semantic classification scheme for architecture descriptions. It models the communication interrogatives, the reification transformations, the stakeholder/perspective labels commonly associated with the rows, the column abstraction names, and the 36 cells of the framework.

It does not define a modeling language, process, method, or artifact catalogue. Instead, it provides a framework-neutral classification layer that can be applied to models, documents, viewpoints, and deliverables produced using other metamodels such as ArchiMate, BPMN, UML, C4, TOGAF, or EA on a Page.

**Important distinctions:**
- A Zachman cell classifies an architecture artifact, view, or view component — not a deliverable.
- Architecture deliverables (e.g., Architecture Definition Documents) are compositions that aggregate multiple artifacts/views and therefore typically cover many cells.
- A Zachman cell is not an ISO 42010 viewpoint — it may correspond to a viewpoint family, but only becomes a proper viewpoint if stakeholders, concerns, model kinds, and construction rules are defined.

The Zachman Framework is a 6×6 classification schema formed by the intersection of:

- **Communication Interrogatives (columns):** What, How, Where, Who, When, Why
- **Reification Transformations (rows):** Identification, Definition, Representation, Specification, Configuration, Instantiation
- **Stakeholder Perspectives (row labels):** Planner, Owner, Designer, Builder, Implementer, Functioning Enterprise

Its value is as a completeness check: "which cells have no artifacts?" reveals gaps in your EA practice.

## Concept Structure

```
<zachman/tax#>  (ConceptScheme)
├── Aspect (6 columns — classification name / interrogative)
│   ├── Inventory / What
│   ├── Process / How
│   ├── Distribution / Where
│   ├── Responsibility / Who
│   ├── Timing / When
│   └── Motivation / Why
├── Perspective (6 rows — audience perspective / reification transformation)
│   ├── Executive / Identification
│   ├── Business Management / Definition
│   ├── Architect / Representation
│   ├── Engineer / Specification
│   ├── Technician / Configuration
│   └── Enterprise / Instantiation
├── Enterprise Type (6 — category of enterprise description per column)
│   ├── Inventory Sets
│   ├── Process Flows
│   ├── Distribution Networks
│   ├── Responsibility Assignments
│   ├── Timing Cycles
│   └── Motivation Intentions
├── Model Type (6 — category of model per row)
│   ├── Scope Contexts
│   ├── Business Concepts
│   ├── System Logic
│   ├── Technology Physics
│   ├── Tool Components
│   └── Operations Instances
└── Cell (36 intersections)
    ├── Inventory Identification ... Motivation Identification
    ├── Inventory Definition ... Motivation Definition
    ├── Inventory Representation ... Motivation Representation
    ├── Inventory Specification ... Motivation Specification
    ├── Inventory Configuration ... Motivation Configuration
    └── Inventory Instantiation ... Motivation Instantiation
```

## Usage

### Axis-level classification (row + column)

Tag artifacts with their Zachman cell via viewpoints:

```turtle
@prefix zach: <https://meta.linked.archi/zachman/onto#> .
@prefix zachtax: <https://meta.linked.archi/zachman/tax#> .
@prefix arch: <https://meta.linked.archi/core#> .

# Define viewpoints classified by Zachman cells
ex:CapabilityModelViewpoint a arch:Viewpoint ;
    skos:prefLabel "Capability Model Viewpoint"@en ;
    arch:viewpointCoversAspect zachtax:Inventory ;
    arch:viewpointAddressesPerspective zachtax:BusinessManagement ;
    zach:classifiedByCell zachtax:RC1_InventoryDefinition .

ex:NetworkArchViewpoint a arch:Viewpoint ;
    skos:prefLabel "Network Architecture Viewpoint"@en ;
    arch:viewpointCoversAspect zachtax:Distribution ;
    arch:viewpointAddressesPerspective zachtax:Architect ;
    zach:classifiedByCell zachtax:RC3_DistributionRepresentation .

# Views conform to viewpoints
ex:CapabilityMap a arch:Diagram ;
    skos:prefLabel "Enterprise Capability Map"@en ;
    arch:viewConformsToViewpoint ex:CapabilityModelViewpoint .

ex:IntegrationLandscape a arch:Diagram ;
    skos:prefLabel "System Integration Map"@en ;
    arch:viewConformsToViewpoint ex:NetworkArchViewpoint .
```

### Cell-level classification (direct)

Classify artifacts directly by their Zachman cell:

```turtle
@prefix zach: <https://meta.linked.archi/zachman/onto#> .
@prefix zachtax: <https://meta.linked.archi/zachman/tax#> .
@prefix arch: <https://meta.linked.archi/core#> .

ex:LogicalDataModel a arch:Model ;
    skos:prefLabel "Customer Domain Logical Data Model"@en ;
    zach:classifiedByCell zachtax:RC1_InventoryRepresentation .

ex:DeploymentDiagram a arch:Diagram ;
    skos:prefLabel "Production Deployment Architecture"@en ;
    zach:classifiedByCell zachtax:RC3_DistributionSpecification .
```

### Coverage gap analysis

```sparql
PREFIX zach: <https://meta.linked.archi/zachman/onto#>
PREFIX zachtax: <https://meta.linked.archi/zachman/tax#>
PREFIX arch: <https://meta.linked.archi/core#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

# Which Zachman cells have no artifacts?
SELECT ?cell ?cellLabel ?perspLabel ?intLabel WHERE {
    ?cell skos:broader zachtax:Cell ;
          skos:prefLabel ?cellLabel ;
          zach:hasPerspective ?perspective ;
          zach:hasAspect ?interrogative .
    ?perspective skos:prefLabel ?perspLabel .
    ?interrogative skos:prefLabel ?intLabel .
    FILTER NOT EXISTS {
        UNION
        { ?artifact zach:classifiedByCell ?cell . }
    }
}
ORDER BY (zach:rowOrder) (zach:columnOrder)
```

### Query by reification transformation

```sparql
PREFIX zach: <https://meta.linked.archi/zachman/onto#>
PREFIX zachtax: <https://meta.linked.archi/zachman/tax#>
PREFIX arch: <https://meta.linked.archi/core#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

# All artifacts at the Representation (logical) level
SELECT ?artifact ?label ?interrogative WHERE {
    ?perspective zach:hasPerspective zachtax:Representation .
              skos:prefLabel ?label .
}
```

## Files

| File | Content |
|------|---------|
| `zachman-onto.ttl` | OWL ontology — Framework individual, properties (hasAspect, hasPerspective, rowOrder, columnOrder) |
| `zachman-tax.ttl` | SKOS taxonomy — 6 Aspects (columns), 6 Perspectives (rows), 36 Cells |
| `zachman-shapes.ttl` | SHACL validation shapes — completeness and consistency checks for artifact classification |
| `zachman-deliverable-templates.ttl` | EA Artifact Coverage Report template (5 sections with SPARQL queries) |
| `zachman-metamodel.ttl` | Metamodel manifest — entry point wiring ontology, taxonomy, shapes, and templates |

## Classification Properties

| Property | Domain | Range | Purpose |
|----------|--------|-------|---------|
| `arch:viewpointCoversAspect` | `arch:Viewpoint` | `arch:Aspect` | Links viewpoint to Zachman Aspect (column) |
| `arch:viewpointAddressesPerspective` | `arch:Viewpoint` | `arch:Perspective` | Links viewpoint to Zachman Perspective (row) |
| `zach:classifiedByCell` | `arch:Viewpoint` | `skos:Concept` (Cell) | Links viewpoint to the Zachman Cell coordinate |
| `zach:hasAspect` | Cell | Aspect | Links a Cell to its column |
| `zach:hasPerspective` | Cell | Perspective | Links a Cell to its row |
| `zach:relatedEnterpriseType` | Aspect | EnterpriseType | Links an Aspect to its enterprise description category |
| `zach:relatedModelType` | Perspective | ModelType | Links a Perspective to its model category |

The classification chain: **Aspect + Perspective → organize → Cell → classifies → Viewpoint → governs → View**

## References

- Zachman, J.A. (1987). A Framework for Information Systems Architecture. IBM Systems Journal, 26(3).
- Zachman, J.A. (2008). [The Concise Definition of The Zachman Framework](https://www.brcommunity.com/articles.php?id=b696). Business Rules Community.
- [About the Zachman Framework — Zachman International / FEAC Institute](https://zachman-feac.com/zachman/about-the-zachman-framework/)
- [Zachman International](https://www.zachman.com/about-the-zachman-framework)
