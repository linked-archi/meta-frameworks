# 4+1 View Model

SKOS taxonomy, viewpoints, deliverable templates, and metamodel manifest for Philippe Kruchten's 4+1 Architectural View Model (IEEE Software, 1995).

## Purpose

The 4+1 model defines five viewpoint categories that are language-agnostic — they describe *what concerns* each view addresses, not *which notation* to use. This makes them useful as a viewpoint framework on top of any custom metamodel.

Unlike ArchiMate or C4, the 4+1 model does not define its own element types. It provides the viewpoint structure and document template — you bring your own elements from whatever modeling language fits your context.

## Usage

Reference 4+1 viewpoints and templates in your custom metamodel:

```turtle
@prefix arch:        <https://meta.linked.archi/core#> .
@prefix fourplus1vp: <https://meta.linked.archi/4plus1/viewpoints#> .
@prefix fourplus1dt: <https://meta.linked.archi/4plus1/deliverable-templates#> .

ex:MyMetamodel a arch:Metamodel ;
    arch:modelConcepts          <https://meta.linked.archi/mymodel#> ;
    arch:architectureViewpoints fourplus1vp:ViewpointCatalog ;
    arch:hasDeliverableTemplate fourplus1dt:SoftwareArchitectureDocument .
```

Classify your own viewpoints with 4+1 categories:

```turtle
@prefix fourplus1: <https://meta.linked.archi/4plus1#> .

ex:ServiceDependencyViewpoint a arch:Viewpoint ;
    skos:prefLabel "Service Dependency Viewpoint"@en ;
    arch:viewpointFramesConcern fourplus1:LogicalView ;
    arch:targetsStakeholder ex:SolutionArchitect .

ex:DeploymentTopologyViewpoint a arch:Viewpoint ;
    skos:prefLabel "Deployment Topology Viewpoint"@en ;
    arch:viewpointFramesConcern fourplus1:PhysicalView ;
    arch:targetsStakeholder ex:PlatformEngineer .
```

Query for completeness gaps:

```sparql
PREFIX fourplus1: <https://meta.linked.archi/4plus1#>
PREFIX arch:      <https://meta.linked.archi/core#>

# Which 4+1 views have no viewpoints in my metamodel?
SELECT ?view ?label WHERE {
    <https://meta.linked.archi/4plus1#> skos:hasTopConcept ?view .
    ?view skos:prefLabel ?label .
    FILTER NOT EXISTS {
        ?vp a arch:Viewpoint ;
            arch:viewpointFramesConcern ?view .
    }
}
```

## Files

| File | Content |
|------|---------|
| `4plus1-tax.ttl` | SKOS ConceptScheme — 5 viewpoint category concepts |
| `4plus1-viewpoints.ttl` | `arch:Viewpoint` individuals with stakeholders and concerns |
| `4plus1-deliverable-templates.ttl` | Software Architecture Document template (7 sections) |
| `4plus1-metamodel.ttl` | Metamodel manifest — entry point wiring all assets together |

## References

- Kruchten, P. (1995). [The 4+1 View Model of Software Architecture](https://www.researchgate.net/publication/220018231_The_41_View_Model_of_Architecture). IEEE Software, 12(6), 42–50.
- [RUP Software Architecture Document Template](https://sceweb.uhcl.edu/helm/RationalUnifiedProcess/webtmpl/templates/a_and_d/rup_sad.htm) — The template that operationalized 4+1 in industry.
