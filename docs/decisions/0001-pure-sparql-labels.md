# 0001. Use standard SPARQL 1.1 label lookups instead of Blazegraph extensions

## Context

Ten queries still used Blazegraph's `SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }` extension against `https://query-next.wikidata.org/sparql`, creating three concrete defects:

1. `wd_chemical_classes_taxonomy.ttl` combined `SELECT *` with `SERVICE wikibase:label`, which produced zero `?classLabel` and `?parentLabel` bindings because auto-labeling requires explicit projection.
2. `wd_nps_source_date_cascade_scholarly_subgraph.ttl` used invalid comma spacing (`"[AUTO_LANGUAGE], mul, en"`).
3. `bd:` and `<http://wikiba.se/ontology#label>` tied queries to Blazegraph-specific federation semantics rather than standard SPARQL 1.1.

## Decision

Replace `SERVICE wikibase:label` across all ten queries with explicit `OPTIONAL { ?entity rdfs:label ?entityLabel . FILTER(LANG(?entityLabel) = "en") }`, project the underlying entity IRIs alongside their labels, remove `bd:` from queries and `examples/prefixes.ttl`, and remove `<http://wikiba.se/ontology#label>` from `spex:federatesWith`.

## Consequences

- All queries use portable SPARQL 1.1 without Blazegraph extensions, matching `sparql-examples`.
- `wd_chemical_classes_taxonomy.ttl` now returns actual English labels for `?class` and `?parent`.

## Alternatives rejected

- Keeping `SERVICE wikibase:label` and fixing only `SELECT *` and comma spacing: rejected because `query-next` compatibility and portability across SPARQL 1.1 engines (including QLever) require standard `rdfs:label` patterns.
