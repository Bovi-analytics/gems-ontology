# GEMS ontology

The GEMS ontology describes what the tables of the GEMS database mean. GEMS (GreenFeed Emissions Measurement System) pools enteric methane measurements from GreenFeed systems with the animal, diet, intake and milk records collected in the same studies.

- **Ontology IRI:** `https://w3id.org/gems/ontology`
- **Namespace:** `https://w3id.org/gems/ontology#` (prefix `gems:`)
- **Version:** 0.3.0 (`https://w3id.org/gems/ontology/0.3.0`)
- **DOI:** [10.5281/zenodo.24149670](https://doi.org/10.5281/zenodo.24149670) (all versions; Zenodo gives each version its own DOI too)
- **Documentation:** https://bovi-analytics.github.io/gems-ontology/ (every class and term, with its definition)
- **Files:** [`gems.ttl`](gems.ttl) (OWL in Turtle) and [`gems-shapes.ttl`](gems-shapes.ttl) (SHACL rules)
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Creators:** Puchun Niu, Hanlu Zhang, Miel Hostens

## What is in it

| Part | What it is | Example |
|---|---|---|
| Classes (25) | The kinds of record | `gems:Study`, `gems:Animal`, `gems:GreenFeedVisit`, `gems:MilkObservation` |
| Object properties (9) | Links between records | `gems:aboutAnimal`, `gems:belongsToStudy`, `gems:receivesTreatment` |
| Shared terms (130) | What a value means, with a definition | `gems:GEMS_0000027` "milk yield" |
| Column properties (189) | The database columns that hold each shared term, with datatype and unit | `gems:col_milk_MilkProduction` "milk yield (milk observation)" |

Every term has a definition (`obo:IAO_0000115`); some also have a usage note (`skos:scopeNote`). Each column property is a sub-property of its shared term, so a query that follows `rdfs:subPropertyOf` finds "milk yield" in every table that holds it.

Where a shared term matches a term in a public ontology, it carries `skos:exactMatch`, `skos:closeMatch` or `skos:relatedMatch` to that term. Terms come first from the Livestock Health Ontology (LHO), then ATOL, ChEBI, PATO, CMO, FoodOn, ENVO, OBI, TO, LBO and NCIT. Terms with no match are GEMS-only terms. This file refers to those terms by their IRI and does not copy them.

Each column property also records the table and column it comes from (`gems:fromTable`, `gems:fromColumn`) and its unit, as text (`gems:unit`) and as a QUDT unit (`gems:qudtUnit`).

## Rules for the data (SHACL)

[`gems-shapes.ttl`](gems-shapes.ttl) holds the SHACL shapes that GEMS data are checked against, one shape per kind of record. They are generated from the same spreadsheets as the ontology. A `sh:Violation` means the graph is built wrongly (for example a record without its study); a `sh:Warning` means a problem in the source data (for example a blank key column, text in a number column, or a value outside a plausible range).

## Reused ontologies

- **Livestock Health Ontology (LHO), version 1.5.** `gems:Observation` (animal observation) is a kind of LHO measurement, and many GEMS terms are matched to LHO terms. Documentation: https://decide-project-eu.github.io/LivestockHealthOntology/. Please also cite: Noor S, Degroote J, van Schaik G, Pardon B, Bokma J, Slegers Y, Morante BG, Hostens M (2024). Advancing precision livestock farming through ontology-driven interoperable health data management: extending the Livestock Health Ontology (LHO) for enhanced disease surveillance. 11th European Conference on Precision Livestock Farming. https://doi.org/10.5281/zenodo.15356227
- **W3C SOSA** (https://www.w3.org/TR/vocab-ssn/). Observations are SOSA observations, the study animal is their feature of interest, and GreenFeed units and respiration chambers are sensors.
- **QUDT units** (https://qudt.org/). Each unit links to a QUDT unit term, so values can be compared and converted.

## Checks before release

Each release is checked with an OWL 2 RL reasoner (owlrl) and with [OOPS!](https://oops.linkeddata.es). For 0.3.0 the reasoner found no inconsistency and no unsatisfiable class, and every name is declared as one kind of OWL entity. Kinds of record that cannot overlap are declared disjoint, so a reasoner flags a record that is given two of them. OOPS! reports no critical pitfall. Its remaining notes are by design: definitions use `obo:IAO_0000115` rather than `rdfs:comment`, and shared terms have no domain because one term is used by several kinds of record.

## Changes in 0.3.0

- 130 shared terms (`gems:GEMS_0000001` ...) with definitions; each database column is a sub-property of its term. Column property addresses are unchanged.
- New classes `gems:FeedMixture`, `gems:IngredientRecord` and `gems:AnimalRecord`; a new link `gems:hasRecord` (the inverse of `gems:aboutAnimal`); disjoint kinds of record.
- Alignment with W3C SOSA, QUDT units for 95 columns, and a reference to LHO.
- Public-term links checked again and corrected; `skos:relatedMatch` for looser matches.
- SHACL rules published as `gems-shapes.ttl`.

## Data

This file holds no animal data. Records in the GEMS knowledge graph use IDs under `https://w3id.org/gems/id/`, for example `https://w3id.org/gems/id/animal/<study>/<animal identifier>`.

## Citing

Niu P, Zhang H, Hostens M. GEMS ontology, version 0.3.0. https://w3id.org/gems/ontology. https://doi.org/10.5281/zenodo.24149670
