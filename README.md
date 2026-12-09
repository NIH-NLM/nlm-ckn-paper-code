# nlm-ckn-paper-code

Code archive for v1.0 of **[NLM-CKN](https://nlm-ckn.org)**.

This repository records the exact version of the software used for the paper. Each component is a Git submodule fixed at a specific commit.

- **Paper Preprint on bioRxiv :** *A trustworthy semantic knowledge network linking data-driven cell phenotypes to diseases and drugs* [doi:10.64898/2026.10.30.763199](https://www.biorxiv.org/content/10.64898/2026.10.30.763199v1)
- **Zenodo record:** [10.5281/zenodo.23407775](https://doi.org/10.5281/zenodo.23407775)
- **Knowledge network:** [nlm-ckn.org](https://nlm-ckn.org)

## Get the code

Clone this repository with its submodules:

```bash
git clone --recurse-submodules https://github.com/NIH-NLM/nlm-ckn-paper-code.git
```

The "Download ZIP" option on GitHub does not include submodule contents.

## Modules

Each module is a Git submodule in `software/`, fixed at the tag or commit shown. Each owner confirms the entries for their own modules.

| Module | Owner | Reference | Commit | Purpose |
|---|---|---|---|---|
| [cellxgene-harvester](https://github.com/NIH-NLM/cellxgene-harvester) | Anne Deslattes Mays | tag `v1.0` | `5544cf42eb523bce9fab356a2d4c74aa71c0e75e` | Selects datasets from CELLxGENE using ontology identifiers for tissue, disease, and age |
| [scsilhouette](https://github.com/NIH-NLM/scsilhouette) | Anne Deslattes Mays | tag `v1.0` | `20e2b979108f2bc53fc0be008ffa7bdf44bb5988` | Computes silhouette scores to assess clustering quality |
| [sc-nsforest-qc-nf](https://github.com/NIH-NLM/sc-nsforest-qc-nf) | Anne Deslattes Mays | tag `v1.0` | `d1fae1bafdd0b3d76b0bc2069e6df63f7aba19c6` | Runs NS-Forest marker gene discovery and silhouette quality control across datasets |
| [sc-nsforest-qc-nf, neocortex run](https://github.com/NIH-NLM/sc-nsforest-qc-nf/tree/neocortex-run-v1.0) | Anne Deslattes Mays | tag `neocortex-run-v1.0` | `5f2f0f3031c6a40beea98b24e08c1d53e54745ca` | Processes the Jorstad neocortex dataset |
| [sc-nsforest-qc-nf, retina run](https://github.com/NIH-NLM/sc-nsforest-qc-nf/tree/retina-run-v1.0) | Anne Deslattes Mays | tag `retina-run-v1.0` | `93d10d366659d2114159983b69a42426960d6c81` | Processes the Li retina dataset |
| [ckn-schema](https://github.com/NIH-NLM/nlm-ckn-schema) | Matt Diller | tag `v1.0` | `0af7a52c157371490c53f9b1fe21c9916001ef87` | schema for the nlm-ckn - defines structure of knowledge graph and basis for ETL |
| [nlm-ckn-etl](https://github.com/NIH-NLM/nlm-ckn-etl) | Raymond LeClair | tag `v1.8.0-rc.10` | `86a91e6ed74f5dc7192fc2d60c9d8570cf46242d` | Combines workflow results, source ontologies, and external data into the knowledge network's graph database |
| [nlm-ckn-ui](https://github.com/NIH-NLM/nlm-ckn-ui) | William Spear | tag `v1.8.0-rc.2` | `8e2ac3733f39af156948074cee4af78f805c0ab8` | Web interface for searching, browsing, and querying the knowledge network, including the workflow presets for the use cases |

To add a module, use [`git submodule add`](https://git-scm.com/docs/git-submodule), check out the tag inside it, and open a pull request.

### Why two datasets have their own runs

The paper's figures for these two datasets came from earlier analyses, so each dataset has its own documented process. Neither dataset went through the standard filtering used in the main run.

- **Neocortex (Jorstad):** NS-Forest was run on downsampled data. Silhouette scores were computed on each of the 5 superclusters, covering the entire dataset. Earlier work is available at [Zenodo DOI].
- **Retina (Li):** The run follows the 2024 analysis, which preserves the RPE65 result shown in the paper.

### Data

The h5ad input files are publicly available. Their URLs are listed in `[file name].csv` in the Zenodo record.

## How the workflows connect

1. [`cellxgene-harvester`](https://github.com/NIH-NLM/cellxgene-harvester) resolves tissue, disease, and age to ontology identifiers and writes them to JSON files. It uses these files to select datasets.
2. [`sc-nsforest-qc-nf`](https://github.com/NIH-NLM/sc-nsforest-qc-nf) uses the same JSON files to filter cells. It then runs [`NS-Forest`](https://github.com/NLM-DIR/NSForest) and [`scsilhouette`](https://github.com/NIH-NLM/scsilhouette).
3. Workflow results are the input to the ETL process. [`nlm-ckn-etl`](https://github.com/NIH-NLM/nlm-ckn-etl) takes them as a release archive from the [`nlm-ckn/data/prod`](https://github.com/NIH-NLM/nlm-ckn/data/prod) directory and loads them, with ontologies and external data, into an ArangoDB graph database.

## Database schema

[`ckn-schema`](https://github.com/NIH-NLM/nlm-ckn-schema) in `software/ckn-schema` forms the foundation of the nlm-ckn graph database.  The [Modules](#modules) table gives its tag and commit.  The nlm-ckn-schema is a [LinkML](https://linkml.io) data model for cell phenotypes and biological entities.  The schema is defined in ckn-schema.yaml. Pydantic models, SHACL shapes, and JSON Schema are generated from it at build time.


## Extract, transform, load (ETL) and deployment

[`nlm-ckn-etl`](https://github.com/NIH-NLM/nlm-ckn-etl), in `software/nlm-ckn-etl`, builds the knowledge network's graph database. The [Modules](#modules) table gives its tag and commit. It contains Java code that loads ontologies and builds the graphs, and Python code that fetches external data and creates subject-predicate-object triples.

For a release, the pipeline:

1. Downloads and extracts the release archive of workflow results. [`release.json`](https://github.com/NIH-NLM/nlm-ckn-etl/blob/v1.8.0-rc.10/release.json) names the archive and its tag.
2. Fetches external data, or reuses cached data. Sources include CELLxGENE, Open Targets, NCBI Gene, UniProt, and HuBMAP.
3. Builds the database in three phases:
   1. Loads the source ontologies into ArangoDB.
   2. Creates triples from the workflow results, cell type mappings to the Cell Ontology, and external data, then loads them into the graph.
   3. Builds the phenotype subgraph and saves the final ArangoDB dump.

**Deployment:** Publishing a GitHub release of `nlm-ckn-etl` runs the tests, builds Docker images, and submits an AWS Batch job that runs the full pipeline. See the [module README](https://github.com/NIH-NLM/nlm-ckn-etl/blob/v1.8.0-rc.10/README.md) for setup and usage.

## User interface

- **Repository:** [nlm-ckn-ui](https://github.com/NIH-NLM/nlm-ckn-ui)
- **Tag:** `v1.8.0-rc.2`
- **Commit:** `8e2ac3733f39af156948074cee4af78f805c0ab8`

The web interface at [nlm-ckn.org](https://nlm-ckn.org): a Django API over the ArangoDB knowledge network and a React front end. It provides search, a page for each node, interactive graph views, and a workflow builder whose presets run the use cases described in the paper. It is built against dataset release `v1.8.0-rc.10`, recorded in its `ETL_VERSION` file.

## Citation

If you use this code, please cite the paper:  *A trustworthy semantic knowledge network linking data-driven cell phenotypes to diseases and drugs* [doi:10.64898/2026.10.30.763199](https://www.biorxiv.org/content/10.64898/2026.10.30.763199v1)
To cite this code, use the version DOI: [DOI].

## License

See [LICENSE](LICENSE). Each submodule is covered by the license in its own repository.
