# Schema

Maintainer: vincent.gardeux@epfl.ch

Document Status: _Released_

Version: 7.1.0+scfair1.0

Current schema: **multiome**

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED" "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14), [RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt), and [RFC8174](https://www.rfc-editor.org/rfc/rfc8174.txt) when, and only when, they appear in all capitals, as shown here. "STRONGLY RECOMMENDED" is to be interpreted as a stronger form of "RECOMMENDED" (i.e. "SHOULD"): it is not enforced by validation, but deviations require a strong justification.

## Schema split

The scFAIR schema is split into multiple parts, to differentiate the metadata specific to certain modalities:
- The **core** schema ['schema.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) is the main schema for all types of single-cell data (scRNA-seq, scATAC-seq, multiome, perturbation, spatial, ...). It describes the core metadata shared by all modalities.
- The **analysis_json** schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) describes the analysis pipeline, including software and versioning (cellranger, seurat, scanpy, ...), methods and parameters (umap, louvain, ...), and Docker/conda environments.
- The **spatial** schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md) describes the additional metadata that are specific to spatial datasets (Visium, bead-based, imaging-based, ...), including the AnnData-Zarr format and cell segmentation.
- The **perturb** schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md) describes the additional metadata that are specific to perturbation datasets (CRISPR screens, perturb-seq, ...).
- The **atac** schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md) describes the additional and modified metadata that are specific to scATAC-seq datasets, including the REQUIRED fragments file.
- This **multiome** schema ['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) describes how paired RNA + ATAC datasets are stored in the `.h5mu` (MuData) format.

## Scope

This schema applies to datasets whose `assay_ontology_term_id` values are all *paired assays* as defined in the [atac schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scope-and-file-formats), i.e. descendants of both <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920117"><code>"EFO:0920117"</code></a> for <i>sc/snATAC-seq</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008913"><code>"EFO:0008913"</code></a> for <i>single-cell RNA sequencing</i> (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030059"><code>"EFO:0030059"</code></a> for <i>10x multiome</i>), and that are stored in the `.h5mu` format. This is the STRONGLY RECOMMENDED format for paired RNA + ATAC data. Such data MAY instead be stored as a CZI CELLxGENE-compatible `.h5ad` containing the gene expression only, as described in the [atac schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scope-and-file-formats).

In this version, only the RNA + ATAC combination is supported. Other multimodal combinations (e.g. RNA + surface protein for CITE-seq) are not yet covered.

A [fragments file](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scatac-seq-asset-fragments-file) MUST be submitted together with the `.h5mu` file.

## File format

The dataset MUST be a [MuData](https://mudata.readthedocs.io/) object saved in the H5MU format (an HDF5 file following the [MuData file format specification](https://mudata.readthedocs.io/stable/io/spec.html), e.g. written with `mudata.write_h5mu`). Each modality inside the file is an AnnData object following the [AnnData on-disk format](https://anndata.readthedocs.io/en/latest/fileformat-prose.html).

The file MUST contain exactly two modalities, with the keys `"rna"` and `"atac"`. Additional modalities MUST NOT be present.

```
dataset.h5mu
├── obs            ← scFAIR cell metadata (core obs columns)
├── uns            ← scFAIR dataset metadata (core uns keys)
├── obsm           ← joint embeddings (e.g. X_wnn_umap)
└── mod/
    ├── rna        ← AnnData: X, raw, layers, var (Ensembl gene IDs), modality-specific obs/obsm/uns
    └── atac       ← AnnData: X, raw, layers, var (genomic regions), modality-specific obs/obsm/uns
```

## Where each part of the core schema goes

| Core schema element | Location in the `.h5mu` file | Rules |
|:--|:--|:--|
| [`obs`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obs-cell-metadata) (cell metadata) | global `obs` | Core `obs` rules, see [Observations](#observations-obs). |
| [`uns`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#uns-dataset-metadata) (dataset metadata) | global `uns` | Core `uns` rules, see [Dataset metadata](#dataset-metadata-uns). |
| [`obsm`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obsm-embeddings) (embeddings) | global `obsm` and/or `mod[...].obsm` | See [Embeddings](#embeddings-obsm). |
| [`X`, `raw`, `layers`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x-matrix-layers) | `mod['rna']` and `mod['atac']` | See [Modality `rna`](#modality-rna) and [Modality `atac`](#modality-atac). |
| [`var`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#var-and-rawvar-gene-metadata) (feature metadata) | `mod['rna'].var` and `mod['atac'].var` | The global `var` is generated by MuData from the modalities and has no additional requirements. |

## Observations (`obs`)

The global `obs` index MUST follow the core [`obs` index](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#index) rules. The `obs` index of `mod['rna']` and of `mod['atac']` MUST be identical to the global `obs` index (same values, in the same order): every observation is measured in both modalities.

The global `obs` MUST contain all the columns required by the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obs-cell-metadata), with the same rules (e.g. `assay_ontology_term_id`, `tissue_ontology_term_id`, `cell_type_ontology_term_id`, `donor_id`, ...). These columns MUST NOT be present in `mod['rna'].obs` or `mod['atac'].obs`, to avoid conflicting copies.

`mod['rna'].obs` and `mod['atac'].obs` MAY contain modality-specific columns (e.g. QC metrics such as `n_genes` or `tss_enrichment`). MuData copies them to the global `obs` with a modality prefix (e.g. `"rna:n_genes"`); such prefixed columns MAY be present in the global `obs`.

## Dataset metadata (`uns`)

The global `uns` MUST contain all the keys required by the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#uns-dataset-metadata), with the same rules (e.g. `title`, `organism_ontology_term_id`, `ensembl_release`, `ensembl_assembly`, `schema_reference`, `schema_version`, ...). Every key defined in the core `uns`, whether required or optional (e.g. `default_embedding`, `citation`, `batch_condition`, `analysis_pipeline`), MUST be stored in the global `uns` when present, and MUST NOT be present in `mod['rna'].uns` or `mod['atac'].uns`. There are two exceptions:

* [`X_approximate_distribution`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x_approximate_distribution) describes the `X` matrix of one modality: it MUST be stored in `mod['rna'].uns` and/or `mod['atac'].uns`, for the modality whose `X` it describes, and MUST NOT be present in the global `uns`.
* [`{column}_colors`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#column_colors) MUST be stored in the `uns` of the object that holds the column: the global `uns` for a column of the global `obs`, and `mod['rna'].uns` or `mod['atac'].uns` for a column present only in that modality's `obs` (e.g. `mod['rna'].uns['leiden_colors']` for `mod['rna'].obs['leiden']`, as scanpy and muon write it).

`mod['rna'].uns` and `mod['atac'].uns` MAY contain modality-specific analysis results (e.g. `rank_genes_groups`).

## Embeddings (`obsm`)

The core [`obsm`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obsm-embeddings) rules apply to the global `obsm`, which holds embeddings computed from both modalities (e.g. `X_wnn_umap`, `X_mofa_umap`). Embeddings computed from a single modality (e.g. `X_umap` of the RNA, `X_lsi` of the ATAC) MAY be stored in the global `obsm` or in the `obsm` of that modality, and follow the same rules. The embedding referenced by [`default_embedding`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#default_embedding), if present, MUST be in the global `obsm`.

## Modality `rna`

`mod['rna']` holds the gene expression. Its `X`, `raw` and `layers` MUST follow the core [matrix layers](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x-matrix-layers) rules for scRNA-seq (UMI). Its `var` and `raw.var` MUST follow the core [`var` and `raw.var`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#var-and-rawvar-gene-metadata) rules (Ensembl gene identifiers).

## Modality `atac`

`mod['atac']` holds the chromatin accessibility. Its `X`, `raw` and `layers` MUST follow the rules of the *unpaired assay* row of the [atac `X` table](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#x-matrix-layers) (peak or tile counts). Its `var` and `raw.var` MUST follow the [atac `var` rules](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#var-for-atac-features).

The fourth column of the [fragments file](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#fourth-column) MUST match the global `obs` index.

## Reading and writing

`.h5mu` files can be read and written with [mudata](https://mudata.readthedocs.io/) and [muon](https://muon.readthedocs.io/) in Python, and with the [MuData](https://bioconductor.org/packages/MuData/) (Bioconductor) and [MuDataSeurat](https://github.com/PMBio/MuDataSeurat) packages in R. A minimal example in Python:

```python
import mudata as md
mdata = md.MuData({"rna": rna, "atac": atac})   # two AnnData objects with identical obs_names
mdata.obs = cell_metadata                         # scFAIR core obs columns
mdata.uns.update(dataset_metadata)                # scFAIR core uns keys
mdata.write_h5mu("dataset.h5mu")
```
