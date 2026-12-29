# Knowledge graph usage metadata: Insights from SPARQL log analysis

Code and data for analyzing how the schemas of RDF knowledge graphs (KGs) are used in SPARQL query
logs, applied to Bio2RDF and Wikidata (with DBpedia for the class-usage analyses). For each query log
and KG version, the pipeline extracts the schema elements (types and predicates) that queries
reference, computes the SPARQL schema coverage, and analyzes usage frequency, concentration and change
over time. The resulting KG usage metadata are released in CSV and RDF.

**SPARQL schema coverage:** SC = USE / TSE × 100, where TSE is the number of schema elements (types
and predicates) of the KG and USE the number of them referenced in valid queries of a log.

## Repository structure

| Folder | Content |
|---|---|
| `KG-Schema-extractors/` | Extract the schema (types and predicates) of Bio2RDF and Wikidata |
| `Schema-coverage-method/` | Query-log preprocessing (cleaning, deduplication, agent classification, parsing) and coverage computation; SPARQL parsing workers (Node.js, `sparqljs`) |
| `KG-Usage-analysis/` | Usage analyses: coverage, frequency and concentration, rarefaction, statistical tests, class/value position, class size and class usage, temporal analyses, type suggestion, figures |
| `generated-usage-metadata/` | The released KG usage metadata (one CSV and one Turtle file per log–KG pair), the extracted schemas and the code that converts the CSVs to RDF |
| `analysis-results/` | Outputs of the analyses, one folder per analysis, each with a README (purpose, command, input, output) |
| `ontology/` | The KGUmeta vocabulary (`https://w3id.org/kgumeta`) used to describe the usage metadata |
| `docs/` | Interactive schema usage graph of Bio2RDF, published at <https://maastrichtu-ids.github.io/KGUmeta/> |

## Data

The input data (about 60 GB) are not part of this repository. Scripts expect them under `data/`.

| Data | Source |
|---|---|
| Wikidata 2017 and 2018 dumps | Internet Archive: [2017-08-21](https://archive.org/download/wikibase-wikidatawiki-20170821), [2018-02-05](https://archive.org/download/wikibase-wikidatawiki-20180205) |
| Wikidata query logs (28-day intervals, organic and all agents) | ICCL, TU Dresden: [Wikidata SPARQL Logs](https://iccl.inf.tu-dresden.de/web/Wikidata_SPARQL_Logs/en) |
| Bio2RDF query log 2019–2021 | [download.dumontierlab.com/Bio2RDF/logs](https://download.dumontierlab.com/Bio2RDF/logs/) |
| Bio2RDF query log 2013–2014 and DBpedia queries | LSQ 2.0 endpoint: [lsq.data.dice-research.org/sparql](https://lsq.data.dice-research.org/sparql) |
| Bio2RDF 2024 schema | [Bio2RDF SPARQL endpoint](https://Bio2RDF.org/sparql/); the extracted schema is kept in `generated-usage-metadata/bio2rdf-schema/` |
| Bio2RDF Release 2 and 3 schemas | Bio2RDF release statistics files; the extracted schemas are kept in `generated-usage-metadata/bio2rdf-schema-release{2,3}/` |

## Requirements

- Python 3 with `pandas`, `numpy`, `scipy`, `matplotlib`, `networkx`, `rdflib` and `SPARQLWrapper`.
- Node.js with `sparqljs`: run `npm install` in `Schema-coverage-method/sparqljs-worker/` and copy the folder to `~/.local/sparqljs-worker/`.

## Running

Run all scripts from the repository root.

1. **Schema extraction:** `KG-Schema-extractors/wd_schema_extract.py` (Wikidata) and `KG-Schema-extractors/build_bio2rdf_canonical_schema.py` (Bio2RDF).
2. **Used schema elements and coverage:** `Schema-coverage-method/sparql_log_preprocess.py` (Bio2RDF) and `KG-Usage-analysis/wd_coverage.py` (Wikidata). Both write the per-element files in `generated-usage-metadata/`.
3. **Usage analyses:** the scripts in `KG-Usage-analysis/`. The README in each `analysis-results/` folder gives the command, input and output of one analysis.

## License

Code: MIT (see `LICENSE`). Usage metadata: CC BY 4.0.
