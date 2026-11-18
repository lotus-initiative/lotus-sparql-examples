# LOTUS SPARQL examples

This repository collects SPARQL query examples used in [LOTUS](https://lotus.naturalproducts.net/) and related natural products research on Wikidata. Browse the rendered collection at [lotus-initiative.github.io/lotus-sparql-examples](https://lotus-initiative.github.io/lotus-sparql-examples/), or download the combined Turtle graph at [`all.ttl`](https://lotus-initiative.github.io/lotus-sparql-examples/all.ttl).

Each SPARQL query is stored one query per file as Turtle (`.ttl`) in the [`examples/`](examples/) directory, organized by topic:

* [`examples/Chemicals/`](examples/Chemicals/) — chemical structures, classes, identifiers, and stereochemistry
* [`examples/NPs/`](examples/NPs/) — natural products, bioactivities, authors, sources, and chemical similarity
* [`examples/Taxa/`](examples/Taxa/) — taxa containing compounds and taxonomic identifiers
* [`examples/Varia/`](examples/Varia/) — miscellaneous queries (e.g., drugs, dishes, Medline)
* [`examples/Maintenance/`](examples/Maintenance/) — Wikidata curation and data-quality maintenance queries
* [`quarantine/`](quarantine/) — queries using Blazegraph `WITH ... AS %...` named subqueries pending standard SPARQL parser support

We use the following vocabularies to describe each query example:

* SHACL (`sh:`) for the SPARQL query text and prefix declarations
* RDFS (`rdfs:`) for human-readable comments and labels with language tags
* RDF (`rdf:`) for basic type relations
* schema.org (`schema:`) for target SPARQL endpoints and keywords
* SPARQL Examples Ontology (`spex:`) for federated `SERVICE` endpoints
* Dublin Core (`dc:`, `dcterms:`) for creator and license metadata

## What it looks like

The following example (`examples/NPs/wd_nps_from_qid.ttl`) retrieves compounds found in *Arabidopsis thaliana* (`wd:Q158695`) or its child taxa from Wikidata:

```turtle
@prefix bd: <http://www.bigdata.com/rdf#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix ex: <https://lotus.nprod.net/lotus-sparql-examples/NPs/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix schema: <https://schema.org/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix spex: <https://purl.expasy.org/sparql-examples/ontology#> .
@prefix wd: <http://www.wikidata.org/entity/> .
@prefix wdt: <http://www.wikidata.org/prop/direct/> .
@prefix wikibase: <http://wikiba.se/ontology#> .

ex:wd_nps_from_qid a sh:SPARQLExecutable , sh:SPARQLSelectExecutable ;
    rdfs:comment "Compounds found in Arabidopsis thaliana (Q158695) or children taxa."@en ;
    sh:prefixes _:sparql_examples_prefixes ;
    sh:select """
PREFIX bd: <http://www.bigdata.com/rdf#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
#title: Compounds found in Arabidopsis thaliana (Q158695) or children taxa.
SELECT DISTINCT ?compound ?compoundLabel ?compound_inchikey WHERE {
    VALUES ?taxon {
        wd:Q158695                             # You can remove the Qxxxxxx and hit Ctrl+space, type the first letters and it should autocomplete
    }
    ?children (wdt:P171*) ?taxon.              # Include children taxa
    ?compound wdt:P235 ?compound_inchikey;     # Get the InChIKey
    wdt:P703 ?children.                        # Found in given taxon/taxa
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}
LIMIT 10000
""" ;
    schema:target <https://query.wikidata.org/sparql> ;
    spex:federatesWith <http://wikiba.se/ontology#label> ;
    dcterms:license <https://creativecommons.org/publicdomain/zero/1.0/> ;
    schema:keywords "natural products" ;
    dc:creator "Lotus Contributors" .
```

## Contributing

You can contribute new SPARQL query examples either by opening a Pull Request adding a `.ttl` file under `examples/` or by using the **Add SPARQL query example** issue template, which validates your query and opens a Pull Request automatically.

## Artifact generation and quality assurance

This repository is based on [`sib-swiss/sparql-examples-template`](https://github.com/sib-swiss/sparql-examples-template) and uses [SIB SPARQL Examples utils](https://github.com/sib-swiss/sparql-examples-utils/) for testing and generating artifacts.

First, download the jar file:

```bash
wget -O sparql-examples-utils.jar 'https://github.com/sib-swiss/sparql-examples-utils/releases/download/v2.0.24/sparql-examples-utils-2.0.24-uber.jar'
```

### Compile query files into a single RDF file

Compile all query files for a specific example folder into a single Turtle file including prefix declarations:

```bash
java -jar sparql-examples-utils.jar convert -i examples/ -p NPs -f ttl > examples_NPs.ttl
```

Or compile all folders together as Turtle or JSON-LD:

```bash
java -jar sparql-examples-utils.jar convert -i examples/ -p all -f ttl > all.ttl
java -jar sparql-examples-utils.jar convert -i examples/ -p all -f jsonld
```

### Generate RQ files

Generate [`.rq`](https://www.w3.org/TR/2013/REC-sparql11-query-20130321/#mediaType) files following [grlc](https://grlc.io/) syntax:

```bash
java -jar sparql-examples-utils.jar convert -i examples/ -p all -r
```

### Generate markdown files

Generate Markdown documentation pages with Mermaid query graphs for GitHub Pages:

```bash
java -jar sparql-examples-utils.jar convert -i examples/ -m
```

### Testing the queries

Parse and validate all `.ttl` examples (including Jena, RDF4J, BigData/Blazegraph, SHACL, and federation annotations):

```bash
java -Xss8m -jar sparql-examples-utils.jar test --input-directory=./examples
```

To also execute queries against their target endpoints (adding `LIMIT 1` when no limit is set):

```bash
java -Xss8m -jar sparql-examples-utils.jar test --input-directory=./examples/NPs --also-run-slow-tests
```

## Querying for queries

As the SPARQL examples are themselves RDF, they can be queried directly once loaded into a SPARQL endpoint (or queried via `all.ttl`):

```sparql
PREFIX sh: <http://www.w3.org/ns/shacl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX spex: <https://purl.expasy.org/sparql-examples/ontology#>

SELECT DISTINCT ?sq ?comment ?query
WHERE {
    ?sq a sh:SPARQLExecutable ;
        rdfs:comment ?comment ;
        sh:select|sh:ask|sh:construct|spex:describe ?query .
} ORDER BY ?sq
```

## How to test GitHub Pages rendering locally

Build the local Jekyll Docker image, generate the Markdown files, build the site, and serve `_site`:

```sh
java -jar sparql-examples-utils.jar convert -i examples/ -m
java -jar sparql-examples-utils.jar convert -i examples/ -r
docker build -t lotus-sparql-examples .
docker run --rm -v "$PWD":/srv/jekyll lotus-sparql-examples bundler exec jekyll build --watch &
python3 -m http.server 8792 --directory _site
```

Open `http://localhost:8792/` in a browser to preview the rendered site.

## How to cite this work

If you use the LOTUS knowledge base or these SPARQL examples, please cite [the LOTUS *eLife* paper](https://doi.org/10.7554/eLife.70780):

```bibtex
@article{rutz2022lotus,
    author = {Rutz, Adriano and Sorokina, Maria and Galgonek, Jakub and Mietchen, Daniel and Willighagen, Egon and Gaudry, Arnaud and Graham, James G and Stephan, Ralf and Page, Roderic and Vondrášek, Jiří and Steinbeck, Christoph and Pauli, Guido F and Wolfender, Jean-Luc and Bisson, Jonathan and Allard, Pierre-Marie},
    title = {The LOTUS initiative for open knowledge management in natural products research},
    journal = {eLife},
    volume = {11},
    pages = {e70780},
    year = {2022},
    doi = {10.7554/eLife.70780},
    url = {https://doi.org/10.7554/eLife.70780}
}
```

If you reuse the underlying SPARQL-examples ontology, format, or tooling, please also cite [the SIB SPARQL Examples *GigaScience* paper](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giaf045/8133871):

```bibtex
@article{bolleman2025sparql,
    author = {Bolleman, Jerven and Emonet, Vincent and Altenhoff, Adrian and Bairoch, Amos and Blatter, Marie-Claude and Bridge, Alan and Duvaud, Severine and Gasteiger, Elisabeth and Kuznetsov, Dmitry and Moretti, Sebastien and Michel, Pierre-Andre and Morgat, Anne and Pagni, Marco and Redaschi, Nicole and Zahn-Zabal, Monique and Mendes de Farias, Tarcisio and Sima, Ana Claudia},
    title = {A large collection of bioinformatics question-query pairs over federated knowledge graphs: methodology and applications},
    journal = {GigaScience},
    volume = {14},
    year = {2025},
    doi = {10.1093/gigascience/giaf045},
    url = {https://github.com/sib-swiss/sparql-examples-utils}
}
```
