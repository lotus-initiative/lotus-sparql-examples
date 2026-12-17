# Open Domain Questions

Unresolved scientific or curation policy questions requiring domain-owner decisions.

## H-03 — Taxonomic scope of `wd_nps_source_marine_scholarly_subgraph`

- **Question:** Which exact taxonomic clades should define marine natural products in `examples/NPs/wd_nps_source_marine_scholarly_subgraph.ttl`?
- **Options:**
  1. Replace `wd:Q152` (paraphyletic common-name item with few `P171*` descendants in Wikidata; the current count is produced by [wd_maintenance_taxon_descendant_count.ttl](examples/Maintenance/wd_maintenance_taxon_descendant_count.ttl) and should be re-run before deciding) with monophyletic marine clades (e.g., Actinopteri, Chondrichthyes, Cephalopoda, Crustacea, Echinodermata, Porifera, Anthozoa, Rhodophyta, Phaeophyceae) and add habitat/environment filters where available.
  2. Keep the six historical clades (`wd:Q152`, `wd:Q93315`, `wd:Q103169`, `wd:Q264543`, `wd:Q18960`, `wd:Q28524`) as a representative multi-clade example.
- **Consequence of each:** Option 1 increases recall for marine metazoans and brown algae; Option 2 preserves historical query outputs while avoiding overclaiming in the title/comment (which now explicitly list the six clades).
- **Recommendation:** Adopt Option 1 by replacing `wd:Q152` with Actinopteri (`wd:Q156893`) + Chondrichthyes (`wd:Q25371`) and adding Echinodermata/Anthozoa/Phaeophyceae after verifying Wikidata taxonomy coverage.
- **Affected code:** [wd_nps_source_marine_scholarly_subgraph.ttl](examples/NPs/wd_nps_source_marine_scholarly_subgraph.ttl)

## H-04 — QuickStatement action for retracted multi-reference claims in `wd_maintenance_nps_retracted_remove` (resolved)

- **Resolution:** Option 2 was implemented. [wd_maintenance_nps_retracted_remove.ttl](examples/Maintenance/wd_maintenance_nps_retracted_remove.ttl) now emits `-STATEMENT` only for statements with more than one reference node where every reference node cites a retracted article (`pr:P248` to an instance of `wd:Q45182324`). Statements that also carry a non-retracted reference (or a reference without `pr:P248`) are no longer output, so valid co-references are not deleted; their retracted references still need reference-level removal by hand.
- **Not yet verified:** the rewritten query passes the offline syntax/SHACL validator but has not been run against the live Wikidata endpoints; review its output before running it in QuickStatements.

## H-05 — Unit normalization and external mass validation scope in `wd_maintenance_chemicals_*_incorrect_mass`

- **Question:** Should `wd_maintenance_chemicals_no_smiles_isomeric_incorrect_mass.ttl` and `wd_maintenance_chemicals_smiles_isomeric_incorrect_mass.ttl` also project the `P2067` quantity unit (`psv:P2067/wikibase:quantityUnit`) or filter to dalton (`wd:Q483261`)?
- **Options:**
  1. Project `?unit` via `p:P2067/psv:P2067/wikibase:quantityUnit` (or filter to `wd:Q483261`) so external validation scripts do not compare non-dalton masses (e.g., kg or g/mol) against molecular weights.
  2. Keep raw `wdt:P2067 ?mass` for compatibility with existing downstream LOTUS maintenance scripts.
- **Consequence of each:** Option 1 prevents silent unit mismatches at the cost of changing output columns or filtering statements without unit nodes; Option 2 requires the downstream consumer to verify units separately.
- **Recommendation:** Option 1 (project `?unit` as an `OPTIONAL` column so no statements are dropped while unit information is explicit).
- **Affected code:** [wd_maintenance_chemicals_no_smiles_isomeric_incorrect_mass.ttl](examples/Maintenance/wd_maintenance_chemicals_no_smiles_isomeric_incorrect_mass.ttl), [wd_maintenance_chemicals_smiles_isomeric_incorrect_mass.ttl](examples/Maintenance/wd_maintenance_chemicals_smiles_isomeric_incorrect_mass.ttl)
