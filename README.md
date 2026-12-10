# gUFO-UI Events

A gUFO specification ontology of UI Events. Namespace `https://hiltonroscoe.com/ns/gufo/uievents#`. Turtle prefix `uievents`. The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode).

Pinned editions, in `references/`:

- UI Events, W3C Working Draft, 21 February 2026
- UI Events KeyboardEvent key Values, W3C Recommendation, 22 April 2025
- Pointer Events Level 4, W3C Working Draft, 8 October 2026
- Pointer Lock 2.0, W3C Working Draft, 25 February 2026

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

`gufo-coverage`, `gufo-harness`, and `gufo-markup` are used at the `main` branch. `ci/upstream.lock` records those branch names. Callers of `HiltonRoscoe/gufo-ci` use `@main`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import. The gate re-extracts each HTML file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

Definitions in the Turtle are original wording. `uievents:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

```
references/                    the four pinned editions
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl empty spine examples
ontology/model.ttl             event interfaces, key values, pointer state
ontology/model-abox.ttl        publications and sample individuals
ontology/named-keys.ttl        closed set of named key tokens
ontology/event-types.ttl       event type names, not closed
ontology/alignment.ttl         markup:alignsWith toward the DOM ontology
ontology/references.ttl        citation records, not loaded by the reasoner
ontology/clauses.ttl           section manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/foundational-cq.ttl
docs/clause-map.md
```

The spine does not import the DOM, HTML, UAX 15, or CSS ontologies. Cited editions of those documents are not the editions those ontologies model. The clause map records each row.
