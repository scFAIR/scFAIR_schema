# Schema

Maintainer: vincent.gardeux@epfl.ch

Document Status: _Released_

Version: 7.1.0+scfair1.0

Current schema: **core**

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED" "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14), [RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt), and [RFC8174](https://www.rfc-editor.org/rfc/rfc8174.txt) when, and only when, they appear in all capitals, as shown here. "STRONGLY RECOMMENDED" is to be interpreted as a stronger form of "RECOMMENDED" (i.e. "SHOULD"): it is not enforced by validation, but deviations require a strong justification.

## Schema versioning

An scFAIR schema version has two parts, e.g. `7.1.0+scfair1.0`:
* `7.1.0` is the version of the CZI CELLxGENE schema that scFAIR forked (see [Appendix A](#appendix-a-changelog) for the exact fork). It follows CELLxGENE's [Semantic Versioning](https://semver.org/).
* `+scfair1.0` numbers the scFAIR releases made on that CELLxGENE version (`1.0` is the first).

In Semantic Versioning the part after `+` is build metadata, which is ignored when versions are ordered: `7.1.0+scfair1.0` and a later `7.1.0+scfair1.1` have the same precedence. scFAIR releases are therefore told apart by their full version string, suffix included, never by Semantic Versioning precedence alone. Each release is tagged in this repository with its version (e.g. the Git tag `7.1.0+scfair1.0`), and the tag freezes the text of that release; the `main` branch can receive corrections after it.

Since this is the first fork of the CZI CELLxGENE schema, all changes are documented in the scFAIR schema [Changelog](#appendix-a-changelog).

## Schema split

The scFAIR schema is split into multiple parts, to differentiate the metadata specific to certain modalities:
- This **core** schema ['schema.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) is the main schema for all types of single-cell data (scRNA-seq, scATAC-seq, multiome, perturbation, spatial, ...). It describes the core metadata shared by all modalities.
- The **analysis_json** schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) describes the analysis pipeline, including software and versioning (cellranger, seurat, scanpy, ...), methods and parameters (umap, louvain, ...), and Docker/conda environments.
- The **spatial** schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md) describes the additional metadata that are specific to spatial datasets (Visium, bead-based, imaging-based, ...), including the AnnData-Zarr format and cell segmentation.
- The **perturb** schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md) describes the additional metadata that are specific to perturbation datasets (CRISPR screens, perturb-seq, ...).
- The **atac** schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md) describes the additional and modified metadata that are specific to scATAC-seq datasets, including the REQUIRED fragments file.
- The **multiome** schema ['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) describes how paired RNA + ATAC datasets are stored in the `.h5mu` (MuData) format.

## Acknowledgments

This document was forked and extended from [schema.md](https://github.com/chanzuckerberg/single-cell-curation/blob/main/schema/7.1.0/schema.md), a metadata schema made for CZI CELLxGENE.

## Background

This document describes the schema, a type of contract, that scFAIR requires all datasets to adhere to so that it can enable searching, filtering, and integration of datasets across platforms.

Note that the requirements in the schema are just the minimum required information. Datasets MAY have additional metadata.

## Overview

This schema supports multiple assay types. Each assay takes the form of one or more two-dimensional matrices whose values are quantitative measures of the phenotypes of cells.

The schema additionally describes how the dataset, genes, and cells are annotated to describe the biological and technical characteristics of the data.

This document is organized by:

* [General requirements](#general-requirements)
* [`X` (Matrix layers)](#x-matrix-layers), which describe the data required for different assays
* [`obs` (Cell metadata)](#obs-cell-metadata), which describe each cell in the dataset
* [`obsm` (Embeddings)](#obsm-embeddings), which describe each embedding in the dataset
* [`obsp`](#obsp), which describe pairwise annotation of observations
* [`var` and `raw.var` (Gene metadata)](#var-and-rawvar-gene-metadata), which describe each gene in the dataset
* [`varm`](#varm), which describe multi-dimensional annotation of variables/features
* [`varp`](#varp), which describe pairwise annotation of variables/features
* [`uns` (Dataset metadata)](#uns-dataset-metadata), which describe the dataset as a whole

## General Requirements

**AnnData.** The canonical data format adopted by scFAIR is HDF5-backed [AnnData](https://anndata.readthedocs.io/en/latest) as written by AnnData version 0.8.0 or greater. The on-disk format MUST be [AnnData specification (v0.1.0)](https://anndata.readthedocs.io/en/latest/fileformat-prose.html#anndata-specification-v0-1-0). Part of the rationale for selecting this format is to allow resources to access both the data and metadata within a single file. The schema requirements and definitions for the AnnData `X`, `obs`, `var`, `raw.var`, `obsm`, and `uns` attributes are described below.

**File formats.** A dataset MUST be submitted as a single `.h5ad` file, with the following exceptions, described in the corresponding sub-schemas:
* A spatial dataset MAY instead be submitted as an AnnData-Zarr store (`.zarr` directory or `.zarr.zip` archive), with exactly the same content as the `.h5ad` file. See the [spatial schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#file-formats).
* It is STRONGLY RECOMMENDED to submit a paired RNA + ATAC (multiome) dataset as a `.h5mu` (MuData) file, in which the core `obs` and `uns` requirements apply to the MuData object and each modality is an AnnData object. See the [multiome schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md).
* A scATAC-seq dataset (paired or unpaired) MUST be submitted together with a fragments file. See the [atac schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scatac-seq-assets).

In the rest of this document, "the `.h5ad` file" refers to any of these formats.

**Important note on types** For simplification, and for not entering into the HDF5 typing complexity, all types below are written as python3 types, as expected by the AnnData package.<br/>
It is important to understand, for tool/language cross-compatibilities that all these python types are valid only when loading the .h5ad in an AnnData object in Python. However, the .h5ad is an HDF5 file, so it has its own intrisic typing, chunking, indexing which makes it compatible with any computing language supporting HDF5 file loading, through dedicated computing language-specific packages.<br/>
Finally, please note that a python3 `str` is a sequence of Unicode code points, which is stored null-terminated and UTF-8-encoded by AnnData.

**Reserved Names**. The names of metadata fields MUST NOT start with `"__"`. The names of the metadata fields specified by the schema are **reserved** for the purposes and specifications described in the schema.

**Unique Names**. The names of schema and data submitter metadata fields in `obs` and `var` MUST be unique. For example, duplicate `"feature_biotype"` keys in AnnData `var` are not allowed.

Reserved Names from previous schema versions that have since been deprecated MUST NOT be present in datasets:

<table>
<thead>
  <tr>
    <th>Reserved Name</th>
    <th>AnnData</th>
    <th>Deprecated in</th>
  </tr>
</thead>
<tbody>
 <tr>
    <td>organism</td>
    <td>obs</td>
    <td>CELLxGENE schema 6.0.0</td>
  </tr>
  <tr>
    <td>organism_ontology_term_id</td>
    <td>obs</td>
    <td>CELLxGENE schema 6.0.0</td>
  </tr>
  <tr>
    <td>ethnicity</td>
    <td>obs</td>
    <td>CELLxGENE schema 3.0.0</td>
  </tr>
  <tr>
    <td>ethnicity_ontology_term_id</td>
    <td>obs</td>
    <td>CELLxGENE schema 3.0.0</td>
  </tr>
  <tr>
    <td>X_normalization</td>
    <td>uns</td>
    <td>CELLxGENE schema 3.0.0</td>
  </tr>
  <tr>
    <td>default_field</td>
    <td>uns</td>
    <td>CELLxGENE schema 2.0.0</td>
  </tr>
  <tr>
    <td>layer_descriptions</td>
    <td>uns</td>
    <td>CELLxGENE schema 2.0.0</td>
  </tr>
  <tr>
    <td>tags</td>
    <td>uns</td>
    <td>CELLxGENE schema 2.0.0</td>
  </tr>
   <tr>
    <td>version</td>
    <td>uns</td>
    <td>CELLxGENE schema 2.0.0</td>
  </tr>
  <tr>
    <td>contributors</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
  <tr>
    <td>preprint_doi</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
  <tr>
    <td>project_description</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
  <tr>
    <td>project_links</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
  <tr>
    <td>project_name</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
  <tr>
    <td>publication_doi</td>
    <td>uns</td>
    <td>CELLxGENE schema 1.1.0</td>
  </tr>
</tbody>
</table>

**Redundant Metadata**. It is STRONGLY RECOMMENDED to avoid multiple metadata fields containing identical or similar information.

**No Personal Identifiable Information (PII)**. This is not strictly enforced by validation because it is difficult to predict what is and is not PII; however, data submitters and curators MUST agree with this requirement:

> It is my responsibility to ensure that this data is not identifiable. In particular, I commit that I will remove any [direct personal identifiers](https://docs.google.com/document/d/1sboOmbafvMh3VYjK1-3MAUt0I13UUJfkQseq8ANLPl8/edit) in the metadata portions of the data.

This includes names, emails, exact date of birth, or other PII for researchers or curators involved in the data generation and submission.

**Ontology-dependent Metadata**. scFAIR requires ontology terms to enable search, comparison, and integration of data. With the exception of Cellosaurus and of the UniProt identifiers (`uniprot:` and `anti-uniprot:`), ontology terms for cell metadata MUST use [OBO-format identifiers](http://www.obofoundry.org/id-policy.html), meaning a CURIE (prefixed identifier) of the form **Ontology:Identifier**. For example, [EFO:0000001](https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0000001) is a term in the Experimental Factor Ontology (EFO). Cellosaurus requires a prefixed identifier of the form **Ontology_Identifier** such as [CVCL_1P02](https://www.cellosaurus.org/CVCL_1P02). UniProt identifiers are a UniProtKB accession prefixed with `uniprot:` (e.g. `"uniprot:P08575"`), or with `anti-uniprot:` for an antibody against that protein, as described in [`experimental_condition_ontology_term_id`](#experimental_condition_ontology_term_id). The accession MUST be the primary accession of an entry that is active in the current UniProtKB release, reviewed (Swiss-Prot) or unreviewed (TrEMBL); a secondary accession (merged into another entry) or a deleted one MUST NOT be used. An isoform accession (e.g. `"uniprot:P05112-2"`) MAY be used.

The most accurate ontology term MUST always be used. If an exact or approximate ontology term is not available, a new term may be requested:

- For the [Cell Ontology], data submitters may [suggest a new term](https://github.com/obophenotype/cell-ontology/issues/new?assignees=bvarner-ebi&labels=new+term+request&template=a_adding_term.md).

  To meet scFAIR schema requirements, the most accurate available CL term MUST be used until the new term is available. For example if `cell_type_ontology_term_id` describes a relay interneuron, but the most accurate available term in the CL ontology is [CL:0000099](https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL%3A0000099) for *interneuron*, then the interneuron term can be used to fulfill this requirement and ensures that users searching for "neuron" are able to find these data.  If no appropriate term can be found (e.g. the cell type is unknown), then `"unknown"` MUST be used. Users will still be able to access more specific cell type annotations that have been submitted with the dataset (but aren't required by the schema).

Terms documented as obsolete in an ontology MUST NOT be used. For example, [EFO:0009310](https://www.ebi.ac.uk/ols4/ontologies/efo/classes/http%253A%252F%252Fwww.ebi.ac.uk%252Fefo%252FEFO_0009310) for *obsolete_10x v2* was marked as obsolete in EFO version 3.31.0 and replaced by [EFO:0009899](https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009899) for *10x 3' v2*.

Of note, for tissue, cell type, and stage terms, the validation source is the [Uberon collected metazoan ontology] (`collected-metazoan`) of the [Uberon multi-species anatomy ontology]. It merges Uberon itself with the CL ontology and with taxon-specific ontologies describing anatomy (e.g. FBbt, ZFA, WBbt, XAO) and developmental and life stages (e.g. HsapDv, MmusDv, FBdv, WBls, and Uberon's species-specific life-stage ontologies such as RnorDv or GgalDv). The [Uberon composite metazoan ontology] (`composite-metazoan`) is derived from the collected ontology by removing, wherever possible, the taxon-specific terms, and mapping them to the corresponding taxon-neutral terms from Uberon, resulting in less redundancy (see [Combined Multispecies Ontologies document](https://obophenotype.github.io/uberon/combined_multispecies/) for more information). `composite-metazoan` MAY be used to search for terms or to roll annotations up to taxon-neutral terms, but not for validation, because it drops merged taxon-specific identifiers that this schema allows (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/fbbt/classes?obo_id=FBbt%3A00000015"><code>FBbt:00000015</code></a> for <i>thorax</i>). <br />
- Whenever possible, the taxon-neutral Uberon term SHOULD be used.
- A taxon-specific term MUST be used if it is the most precise term available, and corresponds to the correct taxon for the experiment.<br />
- For Metazoa, a tissue, cell type or development stage term MUST be a descendant in `collected-metazoan` of <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0001062"><code>UBERON:0001062</code></a> for <i>anatomical entity</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/cl/terms?obo_id=CL:0000000"><code>CL:0000000</code></a> for <i>cell</i>, or <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0000105"><code>UBERON:0000105</code></a> for <i>life cycle stage</i> respectively, cross-referenced terms included, unless the field definition gives another validation root.

**Descendants and cross-referenced terms.** In this schema, a *descendant* of a term X is any term in the transitive `is_a` (`rdfs:subClassOf`) closure below X, counting the genus of logical definitions (equivalence axioms, `intersection_of` in OBO format); other relations such as `part_of` are not followed. The closure is computed in `collected-metazoan`, or, for the ontologies marked **standalone** in [Appendix B](#appendix-b-relevant-ontologies), in the ontology itself. X itself is included only where the text says so (e.g. "X or one of its descendants", "X and its descendants"). A *cross-referenced* term is a taxon-specific term (e.g. a `FBbt:`, `ZFA:` or `WBls:` term) that `collected-metazoan` merges below one of the roots above, usually through a logical definition of the form "Uberon or CL term *in taxon*".

**Ontologies by clade.** The ontologies recognised by this schema fall into a **taxon-neutral core** (`UBERON:`, `CL:` and `MONDO:` for Metazoa; `PATO:`, `EFO:`, `CHEBI:`, `uniprot:`, `NCBITaxon:` and Cellosaurus `CVCL_` for any organism) and a set of **clade-specific extensions** (`ZFA:`, `ZFS:`, `XAO:`, `FBbt:`, `FBdv:`, `WBbt:`, `WBls:`, `HsapDv:`, `HANCESTRO:`, `AfPO:`, `MmusDv:`, the other species stage ontologies merged into Uberon such as `RnorDv:` or `GgalDv:`, `CEPH:`, `CTENO:`, `PORO:`, `HAO:` for Metazoa; `PO:`, `TO:`, `PECO:`, `PSO:` for <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i>). Whenever a taxon-neutral term is an adequate description it SHOULD be preferred; a clade-specific term MUST be used where it is more precise, or where the core does not cover the clade at all.

[Appendix B](#appendix-b-relevant-ontologies) is the authoritative index. For each ontology it gives the clade covered, the fields it applies to, the **validation root** its terms MUST descend from, and whether it is distributed inside a Uberon multi-species product. The field definitions below refer to Appendix B rather than restating it.

Note that the `UBERON:0001062` / `CL:0000000` / `UBERON:0000105` descendant requirement stated above is satisfied only by ontologies that are actually merged into `collected-metazoan`. Ontologies marked **standalone** in Appendix B (currently `ZFS:`, `HAO:` and the four Planteome ontologies) are in no Uberon product, and their terms MUST instead be validated against the root given in Appendix B.

**Multiple terms.** Where a field allows several terms or values separated by the delimiter `" || "`, its definition requires them in "ascending lexical order", which in this schema means Unicode code-point order (the order of Python's `sorted()` on `str` values): digits sort before uppercase letters, and uppercase letters before lowercase letters, e.g. `"EFO:0001702"` before `"anti-uniprot:Q99467"`.

**Special values stand alone.** The special values `"unknown"` and `"na"` are not terms. Where a field allows one of them and also allows several terms, the special value MUST be the whole value: it MUST NOT be combined with a term or with another special value. For example, `"CL:0000057 || unknown"`, `"PATO:0000383 || na"` and `"na || unknown"` are not valid.

**Missing values.** Every observation MUST have a value in each REQUIRED `obs` column, and in each conditionally REQUIRED `obs` column whose condition is met (e.g. `experimental_condition_ontology_term_id` when any observation was exposed to an experimental condition). A missing value (`NaN`, `None` or null, a categorical code of `-1`, an empty string `""`, or a string of only whitespace) MUST NOT be used. Where the information is not available for an observation and the field defines a special value for that case (e.g. `"unknown"` or `"na"`), that value MUST be used.

## `X` (Matrix Layers)

The data stored in the `AnnData.X` data matrix is the main dataset viewable in a portal resource. For `AnnData.X`, `AnnData.raw.X`, and all layers, if a data matrix contains 50% or more values that are zeros, it MUST be encoded as a [`scipy.sparse.csr_matrix`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.html) with zero values encoded as <a href="https://docs.scipy.org/doc/scipy/tutorial/sparse.html#sparse-arrays-implicit-zeros-and-duplicates">implicit zeros</a>.

scFAIR's matrix layer requirements are tailored to optimize data reuse. Because each assay has different characteristics, the requirements differ by assay type. In general, scFAIR requires submission of "raw" data suitable for computational reuse when a standard raw matrix format exists for an assay. It is STRONGLY RECOMMENDED to also include a "normalized" matrix with processed values ready for data analysis and suitable for visualization in data portals. So that scFAIR's data can be provided in download formats suitable for both R and Python, the schema imposes the following requirements:

*   All matrix layers MUST have the same shape, and have the same cell labels and gene labels.
*   Because it is impractical to retain all barcodes in raw and normalized matrices, any cell filtering MUST be applied to both.
    By contrast, those wishing to reuse datasets require access to raw gene expression values, so genes SHOULD NOT be filtered from either dataset.
    Summarizing, any cell barcodes that are removed from the data MUST be filtered from both raw and normalized matrices and genes SHOULD NOT be filtered from the raw matrix.
*   Any genes that publishers wish to filter from the normalized matrix MAY have their values replaced by zeros and MUST be flagged in the column [`feature_is_filtered`](#feature_is_filtered) of [`var`](#var-and-rawvar-gene-metadata), which will mask them from exploration.
*   Additional layers provided at author discretion MAY be stored using author-selected keys, but MUST have the same cells and genes as other layers. It is STRONGLY RECOMMENDED that these layers have names that accurately summarize what the numbers in the layer represent (e.g. `"counts_per_million"`, `"SCTransform_normalized"`, or `"RNA_velocity_unspliced"`).

The following table describes the matrix data and layers requirements that are **assay-specific**. If an entry in the table is empty, the schema does not have any other requirements on data in those layers beyond the ones listed above. Requirements for spatial assays (e.g. Visium, Xenium), for scATAC-seq assays, and for multiome assays stored as `.h5mu` are described in the [spatial](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#x-matrix-layers), [atac](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#x-matrix-layers) and [multiome](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) sub-schemas, respectively.

| Assay | "raw" required? | "raw" location | "normalized" required? | "normalized" location |
|-|-|-|-|-|
| scRNA-seq (UMI, e.g. 10x v3) | REQUIRED. Values MUST be de-duplicated molecule counts. Each cell MUST contain at least one non-zero value. All non-zero values MUST be positive integers stored as `numpy.float32`. Any two cells MUST NOT contain identical values for all their features. | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |
| scRNA-seq (non-UMI, e.g. SS2) | REQUIRED. Values MUST be one of read counts (e.g. FeatureCounts) or estimated fragments (e.g. output of RSEM). Each cell MUST contain at least one non-zero value. All non-zero values MUST be positive integers stored as `numpy.float32`. Any two cells MUST NOT contain identical values for all their features. | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |

## `obs` (Cell Metadata)

`obs` is a [`pandas.DataFrame`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html). Every REQUIRED column MUST have a value on every observation, without missing values (see **Missing values** in [General Requirements](#general-requirements)).

**Note:** Field names in italic are auto-filled by the CZI CELLxGENE submission pipeline. In scFAIR, they MUST be provided by the data submitter or curator, following the requirement level stated in each field definition.

### index

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>index</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code></td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        The index of the pandas.DataFrame MUST contain unique identifiers for observations (e.g. unique cell names).<br/>
        Of note, in the h5ad file, this is stored as an attribute of <code>obs</code> named <code>_index</code>, pointing to an existing <code>obs</code> metadata.
      </td>
    </tr>
</tbody></table>

### assay_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>assay_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be an EFO term and either:
          <ul>
            <li>the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0002772"><code>"EFO:0002772"</code></a> for <i>assay by molecule</i> excluding <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010961"><code>"EFO:0010961"</code></a> for <i>Visium Spatial Gene Expression</i> while allowing its descendants</li>
            <li>the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010183"><code>"EFO:0010183"</code></a>  for <i>single cell library construction</i> excluding <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010961"><code>"EFO:0010961"</code></a> for <i>Visium Spatial Gene Expression</i> while allowing its descendants</li>
            <li>the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920105"><code>"EFO:0920105"</code></a> for <i>spatial molecular profiling assay</i> (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920126"><code>"EFO:0920126"</code></a> for <i>Xenium</i>), which EFO does not place under the two branches above</li>
          </ul>
          Mass-spectrometry and region-of-interest spatial assays (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920114"><code>"EFO:0920114"</code></a> for <i>MS-spatial</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920109"><code>"EFO:0920109"</code></a> for <i>GeoMx</i>) are out of scope of this schema version, as stated in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a>.<br/><br/>
          If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay (a descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010961"><code>"EFO:0010961"</code></a> for <i>Visium Spatial Gene Expression</i>, except <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920058"><code>"EFO:0920058"</code></a> for <i>Visium HD</i> and its descendants, as defined in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a>) or a <i>bead-based</i> assay (<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920001"><code>"EFO:0920001"</code></a> for <i>bead-based spatial transcriptomics</i> or one of its descendants, e.g. <i>Slide-seqV2</i>, <i>Curio Seeker</i>), then all observations MUST contain the same value.<br/><br/>
          If any value of <code>assay_ontology_term_id</code> is a spatial assay (as defined in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a>), then every value MUST be a spatial assay: spatial and non-spatial assays MUST NOT be mixed in a dataset.<br/><br/>
          If <code>assay_ontology_term_id</code> is either <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920117"><code>"EFO:0920117"</code></a> for <i>sc/snATAC-seq</i> or its descendants (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010891"><code>"EFO:0010891"</code></a> for <i>scATAC-seq</i>), a fragments file MUST be submitted with the dataset, and the additional requirements of the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scatac-seq-assets">atac schema</a> apply. It is STRONGLY RECOMMENDED to store paired RNA + ATAC datasets as <code>.h5mu</code>, see the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md">multiome schema</a>.<br/><br/>
          If <code>assay_ontology_term_id</code> is a spatial assay, as defined in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a> (e.g. Visium, Visium HD, Xenium, MERFISH, CosMx), the additional requirements of the spatial schema apply.<br/><br/>
          An assay based on 10X Genomics products SHOULD be the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008995"><code>"EFO:0008995"</code></a> for <i>10x technology</i>, except for spatial molecular profiling assays (descendants of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920105"><code>"EFO:0920105"</code></a>, e.g. <i>Xenium</i>), which EFO does not place under that term.<br/><br/>
          An assay based on <i>SMART (Switching Mechanism at the 5' end of the RNA Template) or SMARTer technology</i> SHOULD either be <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010184"><code>"EFO:0010184"</code></a> for <i>Smart-like</i> or preferably its most accurate descendant.<br/><br/>
          Recommended values for specific assays:
          <table>
            <thead>
              <tr>
                <th>For</th>
                <th>Use</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><i>10x 3' v2</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009899"><code>"EFO:0009899"</code></a></td>
              </tr>
              <tr>
                <td><i>10x 3' v3</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009922"><code>"EFO:0009922"</code></a></td>
              </tr>
              <tr>
                <td><i>10x 3' v4</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022604"><code>"EFO:0022604"</code></a></td>
              </tr>
              <tr>
                <td><i>10x 5' v1</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0011025"><code>"EFO:0011025"</code></a></td>
              </tr>
              <tr>
                <td><i>10x 5' v2</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009900"><code>"EFO:0009900"</code></a></td>
              </tr>
              <tr>
                <td><i>10x 5' v3</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022605"><code>"EFO:0022605"</code></a></td>
              </tr>
              <tr>
                <td><i>10x multiome</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030059"><code>"EFO:0030059"</code></a></td>
              </tr>
              <tr>
                <td><i>Smart-seq2</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008931"><code>"EFO:0008931"</code></a></td>
              </tr>
              <tr>
                <td><i>Visium Spatial Gene Expression V1</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022857"><code>"EFO:0022857"</code></a></td>
              </tr>
              <tr>
                <td><i>Visium CytAssist Spatial Gene Expression, 6.5mm</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022859"><code>"EFO:0022859"</code></a></td>
              </tr>
              <tr>
                <td><i>Visium CytAssist Spatial Gene Expression, 11mm</i></td>
                <td><a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>"EFO:0022860"</code></a></td>
              </tr>
            </tbody>
          </table>
        </td>
    </tr>
</tbody></table>

### *assay*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>assay</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
          This MUST be the human-readable name assigned to the value of <code>assay_ontology_term_id</code>.
      </td>
    </tr>
</tbody></table>

### tissue_type

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>tissue_type</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This MUST be one of:
        <ul>
          <li><code>"cell line"</code></li>
          <li><code>"organoid"</code></li>
          <li><code>"primary cell culture"</code></li>
          <li><code>"tissue"</code></li>
        </ul>
        For <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants: callus is <code>"tissue"</code> (annotated with <a href="http://browser.planteome.org/amigo/term/PO:0005052"><code>PO:0005052</code></a> for <i>plant callus</i> or its most accurate descendant); a cell suspension from a catalogued immortalised line such as BY-2 is <code>"cell line"</code>, one established for the experiment from primary explant is <code>"primary cell culture"</code>; protoplast isolation is a dissociation method rather than a <code>tissue_type</code>, so the value MUST describe the source material.
      </td>
    </tr>
</tbody></table>

### tissue_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>tissue_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        Please refer to <a href="#appendix-b-relevant-ontologies">Appendix B</a> for relevant anatomical ontologies according to your species.<br/><br/>      
        If <code>tissue_type</code> is <code>"cell line"</code>, this MUST be one or more Cellosaurus terms (several lines pooled in one observation are combined as in Note 2).<br/><br/>
        If <code>tissue_type</code> is <code>"primary cell culture"</code>, this MUST follow the requirements for <code>cell_type_ontology_term_id</code>.<br/><br/>
        If <code>tissue_type</code> is <code>"organoid"</code>, this MUST NOT be <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0000922"><code>UBERON:0000922</code></a> for <i>embryo</i>.<br/>
        <ul>
          <li>If the organoid is an embryoid, it is STRONGLY RECOMMENDED that the value is <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0014374"><code>UBERON:0014374</code></a> for <i>embryoid body</i>.</li>
          <li>If the organoid is a gastruloid, it is STRONGLY RECOMMENDED that the value is <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0004734"><code>UBERON:0004734</code></a> for <i>gastrula</i>.</li>
        </ul>
        Otherwise, if <code>tissue_type</code> is <code>"organoid"</code> or <code>"tissue"</code> then MUST be the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0001062"><code>UBERON:0001062</code></a> for <i>anatomical entity</i> <b>or</b> any term from an imported ontology cross-referenced to it, e.g., <a href="https://www.ebi.ac.uk/ols4/ontologies/fbbt/classes?obo_id=FBbt%3A10000000"><code>FBbt:10000000</code></a> for <i>anatomical entity</i> in <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A7147"><code>NCBITaxon:7147</code></a> for <i>Diptera</i> and its descendants.<br/><br/>
       In this <code>"organoid"</code>/<code>"tissue"</code> branch, the term MUST use a prefix listed in <a href="#b1-taxon-neutral-core-and-clade-specific-ontologies">Appendix B.1</a> for this field and for the clade of <code>organism_ontology_term_id</code> (the taxon-neutral core plus the rows of that clade). Other ontologies that <code>collected-metazoan</code> merges below <code>UBERON:0001062</code> (<code>GO:</code>, <code>NCBITaxon:</code>, <code>COB:</code>, the Allen brain atlases <code>DHBA:</code>, <code>HBA:</code>, <code>MBA:</code>, <code>DMBA:</code> and <code>PBA:</code>, <code>EMAPA:</code>, <code>MA:</code> and <code>EHDAA2:</code>) MUST NOT be used; in particular, human and mouse tissues use <code>UBERON:</code> terms.<br/><br/>
       In this <code>"organoid"</code>/<code>"tissue"</code> branch, the following terms MUST NOT be used, as they describe cells, sub-cellular components, whole organisms of a given sex, or placeholders rather than anatomical entities:
       <ul>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/cl/classes?obo_id=CL%3A0000000"><code>CL:0000000</code></a> for <i>cell</i> and its descendants, including the cross-referenced cell terms <a href="https://www.ebi.ac.uk/ols4/ontologies/fbbt/classes?obo_id=FBbt%3A00007002"><code>FBbt:00007002</code></a> for <i>cell</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/zfa/classes?obo_id=ZFA%3A0009000"><code>ZFA:0009000</code></a> for <i>cell</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0004017"><code>WBbt:0004017</code></a> for <i>Cell</i>, and their descendants. Cell types belong in <code>cell_type_ontology_term_id</code>, or in this field only when <code>tissue_type</code> is <code>"primary cell culture"</code></li>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0006803"><code>WBbt:0006803</code></a> for <i>Nucleus</i> and its descendants</li>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0003100"><code>UBERON:0003100</code></a> for <i>female organism</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0003101"><code>UBERON:0003101</code></a> for <i>male organism</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0007197"><code>UBERON:0007197</code></a> for <i>hermaphroditic organism</i>, and their descendants (the sex belongs in <code>sex_ontology_term_id</code>)</li>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0007849"><code>WBbt:0007849</code></a> for <i>hermaphrodite</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0007850"><code>WBbt:0007850</code></a> for <i>male</i>, and <a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0008595"><code>WBbt:0008595</code></a> for <i>female</i></li>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/zfa/classes?obo_id=ZFA%3A0001093"><code>ZFA:0001093</code></a> for <i>unspecified</i></li>
         <li><a href="https://www.ebi.ac.uk/ols4/ontologies/hao/classes?obo_id=HAO%3A0000013"><code>HAO:0000013</code></a> for <i>cell</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/hao/classes?obo_id=HAO%3A0000014"><code>HAO:0000014</code></a> for <i>cell component</i>, and their descendants</li>
       </ul>
       If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants, the <code>"cell line"</code> and <code>"primary cell culture"</code> branches above are unchanged, but Uberon does not cover Viridiplantae: the final <code>"organoid"</code>/<code>"tissue"</code> branch is instead the most accurate descendant of <a href="http://browser.planteome.org/amigo/term/PO:0025131"><code>PO:0025131</code></a> for <i>plant anatomical entity</i>, excluding <a href="http://browser.planteome.org/amigo/term/PO:0009002"><code>PO:0009002</code></a> for <i>plant cell</i> and its descendants, which belong in <code>cell_type_ontology_term_id</code>. There is no Uberon fallback for Viridiplantae, so Note 1 below and the examples in Note 2 apply to Metazoa only; the multi-term rule of Note 2 applies to all organisms.<br/><br/>
       If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A7399"><code>NCBITaxon:7399</code></a> for <i>Hymenoptera</i> or one of its descendants, this MAY instead be the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/hao/classes?obo_id=HAO%3A0000000"><code>HAO:0000000</code></a> for <i>anatomical entity</i>. <code>HAO:</code> is not merged into any Uberon multi-species product, so such a term satisfies this field by virtue of this clause rather than by a Uberon cross-reference.<br/><br/>
       <b>Note 1:</b> A taxon-specific term MUST be used if it is the most precise term available, and corresponds to the correct taxon for the experiment. A taxon-restricted equivalent or subclass of a taxon-neutral term counts as more precise and MUST be used, e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/fbbt/classes?obo_id=FBbt%3A00000001"><code>FBbt:00000001</code></a> for <i>organism</i> (defined as <code>UBERON:0000468</code> for <i>multicellular organism</i> in <i>Drosophila melanogaster</i>) rather than <code>UBERON:0000468</code>. Otherwise, a taxon-neutral Uberon term SHOULD be used.<br/><br/>
       <b>Note 2:</b> The value MAY be a combination of terms in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms. For example, for <i>Drosophila melanogaster</i>, this entry could be <code>"FBbt:00000015 || FBbt:00000020"</code> for <code>"thorax || abdomen"</code> as a substitute for "body without head" since this term does not exist in the ontology. In addition, even if <code>"FBbt:00000004 || FBbt:00000015 || FBbt:00000020"</code> for <code>"head || thorax || abdomen"</code> could be used to describe the whole fly, we rather recommend using the unique term <code>"FBbt:00000001"</code> for <code>"organism"</code>. <code>"unknown"</code>, possible through the <code>"primary cell culture"</code> branch, MUST be the whole value and MUST NOT be combined with terms (see <a href="#general-requirements">General Requirements</a>).
      </td>
  </tr>
</tbody></table>

### *tissue*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>tissue</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This MUST be <code>"unknown"</code> if the value of <code>tissue_ontology_term_id</code> is <code>"unknown"</code> (possible when <code>tissue_type</code> is <code>"primary cell culture"</code>, which follows the requirements for <code>cell_type_ontology_term_id</code>).<br/><br/>
        Otherwise, this MUST be one or more human-readable names for the terms in <code>tissue_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
        For example, if the value of <code>tissue_ontology_term_id</code> is <code>"FBbt:00000015 || FBbt:00000020"</code> then the value of <code>tissue</code> MUST be <code>"thorax || abdomen"</code>.
      </td>
    </tr>
</tbody></table>
<br/>

### cell_type_ontology_term_id

<table><tbody>
  <tr>
    <th>Key</th>
    <td><code>cell_type_ontology_term_id</code></td>
  </tr>
  <tr>
    <th>Requirement</th>
    <td>REQUIRED</td>
  </tr>
  <tr>
    <th>Type</th>
    <td>categorical with <code>str</code> categories.</td>
  </tr>
  <tr>
    <th>Value</th>
    <td>
      Please refer to <a href="#appendix-b-relevant-ontologies">Appendix B</a> for relevant cell ontologies according to your species.<br/><br/>
      This MUST be <code>"unknown"</code> when:
      <ul>
        <li>
          no appropriate term can be found (e.g. the cell type is unknown)
        </li>
        <li>
          <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay (a descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010961"><code>"EFO:0010961"</code></a> for <i>Visium Spatial Gene Expression</i>, except <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920058"><code>"EFO:0920058"</code></a> for <i>Visium HD</i> and its descendants, as defined in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a>),<br/><code>uns['spatial']['is_single']</code> is <code>True</code>,<br/>and the corresponding value of <code>in_tissue</code> is <code>0</code>
        </li>
      </ul>
      If <code>tissue_type</code> is <code>"cell line"</code>, this MAY be <code>"na"</code>, but then all observations where <code>tissue_type</code> is <code>"cell line"</code> MUST be <code>"na"</code>.<br/><br/>The following terms MUST NOT be used:
      <ul>
        <li><a href="https://www.ebi.ac.uk/ols4/ontologies/cl/terms?obo_id=CL:0000255"><code>"CL:0000255"</code></a> for <i>eukaryotic cell</i></li>
        <li><a href="https://www.ebi.ac.uk/ols4/ontologies/cl/terms?obo_id=CL:0000257"><code>"CL:0000257"</code></a> for <i>Eumycetozoan cell</i></li>
        <li>for <i>Caenorhabditis elegans</i> (<a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6239"><code>"NCBITaxon:6239"</code></a>), <a href="https://www.ebi.ac.uk/ols4/ontologies/wbbt/classes?obo_id=WBbt%3A0006803"><code>"WBbt:0006803"</code></a> for <i>Nucleus</i> and its descendants</li>
      </ul>
      Otherwise, this MUST be the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/cl/terms?obo_id=CL:0000000"><code>CL:0000000</code></a> for <i>cell</i> <b>or</b> any term from an imported ontology cross-referenced to it, e.g., <a href="https://www.ebi.ac.uk/ols4/ontologies/fbbt/terms?obo_id=FBbt:00007002"><code>FBbt:00007002</code></a> for <i>cell</i> in <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/terms?obo_id=NCBITaxon:7147"><code>NCBITaxon:7147</code></a> for <i>Diptera</i> and its descendants.<br/><br/>
       If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants, the <code>"unknown"</code>, <code>"na"</code> and excluded-term rules above are unchanged, but CL contains no non-obsolete plant cell terms: the final branch is instead the most accurate descendant of <a href="http://browser.planteome.org/amigo/term/PO:0009002"><code>PO:0009002</code></a> for <i>plant cell</i>. There is no CL fallback for Viridiplantae, so Note 1 below applies to Metazoa only; the multi-term rule of Note 2 applies to all organisms.<br/><br/>
       <b>Note 1:</b> A taxon-specific term MUST be used if it is the most precise term available, and corresponds to the correct taxon for the experiment. A taxon-restricted equivalent or subclass of a taxon-neutral term counts as more precise and MUST be used (see Note 1 of <a href="#tissue_ontology_term_id"><code>tissue_ontology_term_id</code></a>). Otherwise, a taxon-neutral CL term SHOULD be used.<br/><br/>
       <b>Note 2:</b> The value MAY be a combination of terms in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms. For example, for <i>Drosophila melanogaster</i>, this entry could be <code>"FBbt:00003731 || FBbt:00003736"</code> for <code>"T4 neuron || T5 neuron"</code>. Even though, in this case, <code>"FBbt:00003726"</code> for <code>"T neuron"</code> could be used (as direct ascendant of both terms), this feature is meant to allow for more precise annotation of cell-types, preventing loss of information. <code>"unknown"</code> and <code>"na"</code> MUST be the whole value and MUST NOT be combined with terms (see <a href="#general-requirements">General Requirements</a>).
    </td>
  </tr>
</tbody></table>

### *cell_type*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>cell_type</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be <code>"na"</code> if the value of  <code>cell_type_ontology_term_id</code> is <code>"na"</code>.<br/><br/>
          This MUST be <code>"unknown"</code> if the value of  <code>cell_type_ontology_term_id</code> is <code>"unknown"</code>.<br/><br/>
          Otherwise, this MUST be one or more human-readable names for the terms in <code>cell_type_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          For example, if the value of <code>cell_type_ontology_term_id</code> is <code>"FBbt:00003731 || FBbt:00003736"</code> then the value of <code>cell_type</code> MUST be <code>"T4 neuron || T5 neuron"</code>.
        </td>
    </tr>
</tbody></table>

### development_stage_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>development_stage_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        Please refer to <a href="#appendix-b-relevant-ontologies">Appendix B</a> for relevant developmental ontologies according to your species.<br/><br/>
        If <code>tissue_type</code> is <code>"cell line"</code>, this MUST be <code>"na"</code>.<br/><br/>If unavailable, this MUST be <code>"unknown"</code>.<br/><br/>
        Otherwise, for Metazoa, this MUST be either:
        <ul>
          <li>the most accurate descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/terms?obo_id=UBERON%3A0000105"><code>UBERON:0000105</code></a> for <i>life cycle stage</i> <b>or</b> any term from an imported ontology cross-referenced to it, e.g., <a href="https://www.ebi.ac.uk/ols4/ontologies/hsapdv/classes?obo_id=HsapDv%3A0000258"><code>HsapDv:0000258</code></a> for <i>adult stage</i>, which <code>collected-metazoan</code> defines as <a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0000113"><code>UBERON:0000113</code></a> for <i>post-juvenile adult stage</i> in <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A9606"><code>NCBITaxon:9606</code></a> for <i>Homo sapiens</i>, excluding:
            <ul>
              <li><a href="https://www.ebi.ac.uk/ols4/ontologies/uberon/classes?obo_id=UBERON%3A0000071"><code>UBERON:0000071</code></a> for <i>death stage</i> and its descendants;</li>
              <li>the roots of the species stage ontologies, which <code>collected-metazoan</code> defines as <code>UBERON:0000105</code> restricted to a taxon and which are therefore the root itself, not one of its descendants (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/hsapdv/classes?obo_id=HsapDv%3A0000000"><code>HsapDv:0000000</code></a> for <i>life cycle stage</i>, which is <code>UBERON:0000105</code> in <i>Homo sapiens</i>; the full list is in <a href="#b1-taxon-neutral-core-and-clade-specific-ontologies">Appendix B.1</a>);</li>
              <li><a href="https://www.ebi.ac.uk/ols4/ontologies/zfs/classes?obo_id=ZFS%3A0000000"><code>ZFS:0000000</code></a> for <i>unknown</i> (<code>"unknown"</code> MUST be used instead);</li>
            </ul>
          or</li>
          <li>for an organism covered by a row of the table below that gives a taxon-specific validation root, the most accurate term allowed by that root.</li>
        </ul>
        These branches are alternatives: a taxon-specific root does not remove the first branch, and a taxon-neutral <code>UBERON:</code> term remains valid when no more precise taxon-specific term exists (Note 1).<br/><br/>
          <b>Note 1:</b> When a taxon-specific developmental stage ontology is available for the organism under study, terms from that ontology MUST be preferred over taxon-neutral UBERON terms where a more precise match exists. A taxon-restricted equivalent or subclass of a taxon-neutral term counts as more precise (see Note 1 of <a href="#tissue_ontology_term_id"><code>tissue_ontology_term_id</code></a>).<br/><br/>
          <b>Note 2:</b> The value MAY be a combination of terms in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms. This feature is meant to prevent loss of information when multiple samples are pooled but without a way to later demultiplex & assign each cell back to the original pre-pooled sample. For example, for <i>Homo sapiens</i>, this entry could be <code>"HsapDv:0000124 || HsapDv:0000130"</code> for <code>"30-year-old stage || 36-year-old stage"</code> instead of <code>"HsapDv:0000238"</code> for <code>"fourth decade stage"</code> which would be a unique term, but with loss of information. <code>"unknown"</code> and <code>"na"</code> MUST be the whole value and MUST NOT be combined with terms (see <a href="#general-requirements">General Requirements</a>).<br/><br/>
          If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants, the <code>"na"</code> and <code>"unknown"</code> rules above are unchanged, but Uberon does not cover Viridiplantae: the value MUST instead be the most accurate descendant of <a href="http://browser.planteome.org/amigo/term/PO:0009012"><code>PO:0009012</code></a> for <i>plant structure development stage</i>.<br/><br/>
          The following organism-specific ontologies are recognized. For Metazoa their terms are valid in addition to UBERON; for <i>Viridiplantae</i>, <code>PO:</code> replaces UBERON entirely, as stated above:
          <table><tbody>
            <tr>
              <th>Organism</th>
              <th><code>organism_ontology_term_id</code></th>
              <th>Ontology prefix</th>
              <th>Validation root</th>
              <th>Notes</th>
            </tr>
            <tr>
              <td><i>Homo sapiens</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A9606"><code>NCBITaxon:9606</code></a></td>
              <td><code>HsapDv:</code></td>
              <td>the most accurate descendant of<br/><a href="https://www.ebi.ac.uk/ols4/ontologies/hsapdv/classes?obo_id=HsapDv%3A0000000"><code>HsapDv:0000000</code></a> for <i>life cycle stage</i></td>
              <td><code>HsapDv:</code> is merged into<br/><code>collected-metazoan</code>.</td>
            </tr>
            <tr>
              <td><i>Mus musculus</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A10090"><code>NCBITaxon:10090</code></a> or one of its descendants</td>
              <td><code>MmusDv:</code></td>
              <td>the most accurate descendant of<br/><a href="https://www.ebi.ac.uk/ols4/ontologies/mmusdv/classes?obo_id=MmusDv%3A0000000"><code>MmusDv:0000000</code></a> for <i>life cycle stage</i></td>
              <td><code>MmusDv:</code> is merged into<br/><code>collected-metazoan</code>.</td>
            </tr>
            <tr>
              <td><i>Nematoda</i> (roundworms)<br/>and <i>Platyhelminthes</i> (flatworms)</td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6231"><code>NCBITaxon:6231</code></a> or<br/><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6157"><code>NCBITaxon:6157</code></a>, or one of<br/>their descendants</td>
              <td><code>WBls:</code></td>
              <td>
                the most accurate descendant of<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/wbls/classes?obo_id=WBls%3A0000075"><code>WBls:0000075</code></a> for <i>worm life stage</i>
              </td>
              <td>
                Built for <i>Caenorhabditis elegans</i><br/>
                (<code>NCBITaxon:6239</code>), it also holds stages<br/>
                of other nematodes and of flatworms<br/>
                (e.g. <i>Brugia</i>, <i>Schistosoma</i>):<br/>
                see <a href="#b1-taxon-neutral-core-and-clade-specific-ontologies">Appendix B.1</a>.
              </td>
            </tr>
            <tr>
              <td><i>Danio rerio</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A7955"><code>NCBITaxon:7955</code></a></td>
              <td><code>ZFS:</code></td>
              <td>
                the most accurate descendant of<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/zfs/classes?obo_id=ZFS%3A0100000"><code>ZFS:0100000</code></a> for <i>zebrafish stage</i>,<br/>
                excluding <a href="https://www.ebi.ac.uk/ols4/ontologies/zfs/classes?obo_id=ZFS%3A0000000"><code>ZFS:0000000</code></a> for <i>unknown</i>
              </td>
              <td><code>ZFS:</code> is in no Uberon product<br/>(<b>standalone</b>): its descendants are<br/>computed in ZFS itself.</td>
            </tr>
            <tr>
              <td><i>Xenopus</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A8353"><code>NCBITaxon:8353</code></a> or one of its descendants</td>
              <td><code>XAO:</code></td>
              <td>first branch (<code>UBERON:0000105</code>)</td>
              <td>
                No dedicated stage ontology exists;<br/>
                XAO carries its own stage terms under<br/>
                <code>XAO:1000000</code> for <i>Xenopus<br/>
                developmental stage</i>, which the Uberon<br/>
                bridge defines as <code>UBERON:0000105</code><br/>
                restricted to <code>NCBITaxon:8353</code>.<br/>
                The Nieuwkoop&ndash;Faber series sits under<br/>
                <code>XAO:1000094</code> for <i>NF stage</i>,<br/>
                e.g. <code>XAO:1000020</code> for <i>NF stage 10</i>.
              </td>
            </tr>
            <tr>
              <td><i>Diptera</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A7147"><code>NCBITaxon:7147</code></a> or one of its descendants</td>
              <td><code>FBdv:</code></td>
              <td>
                the most accurate descendant of<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00007014"><code>FBdv:00007014</code></a> for <i>adult age in days</i>, or<br/>
                the most accurate descendant of<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00005259"><code>FBdv:00005259</code></a> for <i>developmental stage</i>,<br/>
                excluding <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00007012"><code>FBdv:00007012</code></a> for <i>life stage</i>, or<br/>
                the most accurate descendant of<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00007011"><code>FBdv:00007011</code></a> for <i>embryonic cycle</i>,<br/>
                <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00007022"><code>FBdv:00007022</code></a> for <i>embryonic cycle<br/>interphase</i> or
                <a href="https://www.ebi.ac.uk/ols4/ontologies/fbdv/classes?obo_id=FBdv%3A00007023"><code>FBdv:00007023</code></a> for<br/><i>embryonic cycle M-phase</i> (the nuclear<br/>cycles used to stage early embryos)
              </td>
              <td>
                Built for <i>Drosophila melanogaster</i><br/>
                (<code>NCBITaxon:7227</code>). For any other<br/>
                dipteran, e.g. <i>Aedes aegypti</i><br/>
                (<code>NCBITaxon:7159</code>), <code>FBdv:</code> is<br/>
                used as a proxy given the conservation<br/>
                of dipteran developmental stages.
              </td>
            </tr>
            <tr>
              <td><i>Ctenophora</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A10197"><code>NCBITaxon:10197</code></a> or one of its descendants</td>
              <td><code>CTENO:</code></td>
              <td>first branch (<code>UBERON:0000105</code>)</td>
              <td>CTENO carries its own stage terms,<br/>e.g. <code>CTENO:0000024</code> for <i>cydippid stage</i>.</td>
            </tr>
            <tr>
              <td><i>Cephalopoda</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6605"><code>NCBITaxon:6605</code></a> or one of its descendants</td>
              <td><code>CEPH:</code></td>
              <td>first branch (<code>UBERON:0000105</code>)</td>
              <td>CEPH carries a few stage terms,<br/>e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/ceph/classes?obo_id=CEPH%3A0000127"><code>CEPH:0000127</code></a> for <i>hatchling stage</i>.</td>
            </tr>
            <tr>
              <td><i>Porifera</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6040"><code>NCBITaxon:6040</code></a> or one of its descendants</td>
              <td><code>PORO:</code></td>
              <td>first branch (<code>UBERON:0000105</code>)</td>
              <td>PORO carries a few stage terms,<br/>e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/poro/classes?obo_id=PORO%3A0000420"><code>PORO:0000420</code></a> for <i>olynthus stage</i>.</td>
            </tr>
            <tr>
              <td>The species of each of Uberon's species-specific life-stage ontologies, e.g. <i>Rattus norvegicus</i>, <i>Gallus gallus</i></td>
              <td>The taxon of the ontology (listed in <a href="#b1-taxon-neutral-core-and-clade-specific-ontologies">Appendix B.1</a>) or one of its descendants, e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A10116"><code>NCBITaxon:10116</code></a> for <code>RnorDv:</code>, <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A9031"><code>NCBITaxon:9031</code></a> for <code>GgalDv:</code></td>
              <td><code>AcarDv:</code>, <code>BtauDv:</code>, <code>CfamDv:</code>, <code>ChirDv:</code>, <code>CporDv:</code>, <code>DpseDv:</code>, <code>DsimDv:</code>, <code>EcabDv:</code>, <code>FcatDv:</code>, <code>GgalDv:</code>, <code>GgorDv:</code>, <code>MdomDv:</code>, <code>MmulDv:</code>, <code>OanaDv:</code>, <code>OariDv:</code>, <code>OcunDv:</code>, <code>PpanDv:</code>, <code>PtroDv:</code>, <code>RnorDv:</code>, <code>SscrDv:</code>, <code>SsalDv:</code></td>
              <td>first branch (<code>UBERON:0000105</code>)</td>
              <td>Merged into <code>collected-metazoan</code>.<br/>Each prefix only for its own species.</td>
            </tr>
            <tr>
              <td><i>Viridiplantae</i></td>
              <td><a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> or one of its descendants</td>
              <td><code>PO:</code></td>
              <td>the most accurate descendant of<br/><code>PO:0009012</code> for<br/><i>plant structure development stage</i></td>
              <td>No taxon-neutral fallback exists.</td>
            </tr>
          </tbody></table>    
          Terms from organism-specific ontologies MUST NOT be used for organisms that are not listed, or do not descend from a clade listed, in the table above or in <a href="#appendix-b-relevant-ontologies">Appendix B</a> (please contact maintainer if you need to add one). An organism that has no dedicated row uses the species stage ontology merged into Uberon for its species (row above <i>Viridiplantae</i>) if one exists, and otherwise a taxon-neutral <code>UBERON:</code> term. <code>HAO:</code> covers anatomy only and provides no developmental stage terms.
      </td>
  </tr>
</tbody></table>

### *development_stage*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>development_stage</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This MUST be <code>"na"</code> if the value of <code>development_stage_ontology_term_id</code> is <code>"na"</code>.<br/><br/>This MUST be <code>"unknown"</code> if the value of <code>development_stage_ontology_term_id</code> is <code>"unknown"</code>.<br/><br/>
        Otherwise, this MUST be one or more human-readable names for the terms in <code>development_stage_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          For example, if the value of <code>development_stage_ontology_term_id</code> is <code>"HsapDv:0000124 || HsapDv:0000130"</code> then the value of <code>development_stage</code> MUST be <code>"30-year-old stage || 36-year-old stage"</code>.
      </td>
    </tr>
</tbody></table>

### sex_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>sex_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If <code>tissue_type</code> is <code>"cell line"</code>, this MUST be <code>"na"</code>.<br/><br/>
          If the sampled organism has no applicable sex phenotype, this MUST be <code>"na"</code>. This applies to any organism, e.g. many plants, sponges, comb jellies, or asexual organisms.<br/><br/>
          If unavailable, i.e. the organism has a sex that was not recorded, this MUST be <code>"unknown"</code>; this also applies to <i>Caenorhabditis elegans</i>. <code>"unknown"</code> MUST NOT be used to mean "not applicable".<br/><br/>
          If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6239"><code>"NCBITaxon:6239"</code></a> for <i>Caenorhabditis elegans</i>, a recorded sex MUST be <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000384"><code>"PATO:0000384"</code></a> for <i>male</i> or <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0001340"><code>"PATO:0001340"</code></a> for <i>hermaphrodite</i>.<br/><br/>
          If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6040"><code>NCBITaxon:6040</code></a> for <i>Porifera</i> or <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A10197"><code>NCBITaxon:10197</code></a> for <i>Ctenophora</i>, or one of their descendants, a female/male distinction is frequently not applicable to the sampled organism. This MUST then be one of <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000383"><code>"PATO:0000383"</code></a> for <i>female</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000384"><code>"PATO:0000384"</code></a> for <i>male</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0001340"><code>"PATO:0001340"</code></a> for <i>hermaphrodite</i>, <code>"na"</code>, or <code>"unknown"</code>. Use <code>"PATO:0001340"</code> for a monoecious plant or a simultaneous hermaphrodite, <code>"na"</code> where the organism has no applicable sex phenotype, and <code>"PATO:0000383"</code> or <code>"PATO:0000384"</code> only for a dioecious plant or a gonochoric individual whose sex was determined.<br/><br/>
          Otherwise, this MUST be one of:
          <ul>
            <li><a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000383"><code>"PATO:0000383"</code></a> for  <i>female</i></li>
            <li><a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000384"><code>"PATO:0000384"</code></a> for  <i>male</i></li>
            <li><a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0001340"><code>"PATO:0001340"</code></a> for  <i>hermaphrodite</i></li>
          </ul>
          <b>Pooled samples, for every organism:</b> for observations from a sample pooling individuals of different sexes that were not assigned to a single individual, the value MAY be a combination of the sex terms allowed above for the organism, in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms, e.g. <code>"PATO:0000383 || PATO:0000384"</code>, or <code>"PATO:0000384 || PATO:0001340"</code> for <i>Caenorhabditis elegans</i>. This applies to every organism, <i>Viridiplantae</i>, <i>Porifera</i>, <i>Ctenophora</i> and <i>Caenorhabditis elegans</i> included. Only the PATO sex terms MAY be combined: <code>"na"</code> and <code>"unknown"</code> MUST be the whole value and MUST NOT be part of a combination (see <a href="#general-requirements">General Requirements</a>).
        </td>
    </tr>
</tbody></table>

### *sex*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>sex</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be <code>"na"</code> if the value of  <code>sex_ontology_term_id</code> is <code>"na"</code>.<br/><br/>This MUST be <code>"unknown"</code> if the value of  <code>sex_ontology_term_id</code> is <code>"unknown"</code>.<br/><br/>
          Otherwise, this MUST be one or more human-readable names for the terms in <code>sex_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          For example, if the value of <code>sex_ontology_term_id</code> is <code>"PATO:0000383 || PATO:0000384"</code> then the value of <code>sex</code> MUST be <code>"female || male"</code>.
        </td>
    </tr>
</tbody></table>

### self_reported_ethnicity_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>self_reported_ethnicity_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        If <code>tissue_type</code> is <code>"cell line"</code>, this MUST be <code>"na"</code><br/><br/>
        If <code>organism_ontology_term_id</code> is NOT <code>"NCBITaxon:9606"</code> for <i>Homo sapiens</i>, this MUST be <code>"na"</code>.<br/><br/>
        Otherwise, if <code>organism_ontology_term_id</code> is <code>"NCBITaxon:9606"</code> for <i>Homo sapiens</i>, this MUST be <code>"unknown"</code> if unavailable; otherwise, this MUST meet the following requirements:
        <ul>
          <li>
            The value MUST be formatted as one or more AfPO or HANCESTRO terms in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms. <code>"unknown"</code> and <code>"na"</code> MUST be the whole value and MUST NOT be combined with terms (see <a href="#general-requirements">General Requirements</a>).
          </li>
          <li>
            Each AfPO or HANCESTRO term MUST be a descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/hancestro/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FHANCESTRO_0601"><code>"HANCESTRO:0601"</code></a> for <i>ethnicity category</i> or <a href="https://www.ebi.ac.uk/ols4/ontologies/hancestro/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FHANCESTRO_0602"><code>"HANCESTRO:0602"</code></a> for <i>geography-based population category</i>.
          </li>
          <li>
            For example, if the terms are <code>"HANCESTRO:0590"</code> and <code>"HANCESTRO:0580"</code> then the value of <code>self_reported_ethnicity_ontology_term_id</code> MUST be <code>"HANCESTRO:0580 || HANCESTRO:0590"</code>.
          </li>
        </ul>
      </td>
    </tr>
</tbody></table>

### *self_reported_ethnicity*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>self_reported_ethnicity</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be <code>"na"</code> if the value of <code>self_reported_ethnicity_ontology_term_id</code> is <code>"na"</code>.<br/><br/>
          This MUST be <code>"unknown"</code> if the value of <code>self_reported_ethnicity_ontology_term_id</code> is <code>"unknown"</code>.<br/><br/>
          Otherwise, this MUST be one or more human-readable names for the terms in <code>self_reported_ethnicity_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          For example, if the value of <code>self_reported_ethnicity_ontology_term_id</code> is <code>"HANCESTRO:0580 || HANCESTRO:0590"</code> then the value of <code>self_reported_ethnicity</code> MUST be <code>"Malaysian Chinese || European American"</code>.
        </td>
    </tr>
</tbody></table>

### strain_or_genetic_background_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>strain_or_genetic_background_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
          When existing and relevant, this SHOULD be a controlled value describing the experimentally relevant genetic background of a non human organism, such as strain, stock, cultivar, genotype, ecotype, variety, serovar, or breeding and crossing design. Suggested sources are EFO strain terms, such as <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0002742"><code>"EFO:0002742"</code></a> for <code>"B6.H2_g7"</code> (a C57BL/6 mouse strain congenically expressing H2g7), and the strain or stock identifiers of the organism's model organism database or stock centre. When no such identifier exists, only the free-text <a href="#strain_or_genetic_background"><code>strain_or_genetic_background</code></a> SHOULD be provided.
      </td>
    </tr>
</tbody></table>

### strain_or_genetic_background

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>strain_or_genetic_background</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
          This MUST be the human-readable name assigned to the value of <code>strain_or_genetic_background_term_id</code> if set. Else, it is a free text describing the experimentally relevant genetic background of a non human organism, such as strain, stock, line, cultivar, genotype, ecotype, variety, serovar, or breeding and crossing design.
      </td>
    </tr>
</tbody></table>

### disease_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>disease_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be one of:
          <ul>
            <li><a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000461"><code>"PATO:0000461"</code></a> for <i>normal</i> or <i>healthy</i>.</li>
            <li>one or more MONDO terms in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of terms. For example, if the terms are <code>"MONDO:1030008"</code>, <code>"MONDO:0800349"</code>, <code>"MONDO:0004604"</code>, and <code>"MONDO:0043004"</code> then the value MUST be <code>"MONDO:0004604 || MONDO:0043004 || MONDO:0800349 || MONDO:1030008"</code>.</li>
          </ul>
          MONDO terms MUST be either:
          <ul>
            <li>a descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/mondo/classes?obo_id=MONDO%3A0000001"><code>"MONDO:0000001"</code></a> for <i>disease</i></li>
            <li><a href="https://www.ebi.ac.uk/ols4/ontologies/mondo/classes?obo_id=MONDO%3A0021178"><code>"MONDO:0021178"</code></a> for <i>injury</i> or <b>preferably</b> its most accurate descendant</li>
          </ul>
          MONDO does not cover plant disease. If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants, this MUST instead be <a href="https://www.ebi.ac.uk/ols4/ontologies/pato/classes?obo_id=PATO%3A0000461"><code>"PATO:0000461"</code></a> for <i>normal</i> or <i>healthy</i>, or one or more descendants of <code>"PSO:0000001"</code> for <i>plant stress</i> in ascending lexical order separated by <code>" || "</code> with no duplication of terms. Both branches of PSO are permitted: the biotic stress branch covers pathogen- and pest-induced disease, and the abiotic stress branch covers environmental damage. A <code>PSO:</code> term MUST describe an observed disease or damage phenotype; an applied stress (e.g. drought) is recorded as a <code>PECO:</code> term in <a href="#experimental_condition_ontology_term_id"><code>experimental_condition_ontology_term_id</code></a>, and a <code>PSO:</code> term is added here only if the stress caused an observed disease or damage phenotype. <code>MONDO:</code> MUST NOT be used for Viridiplantae, and <code>PSO:</code> MUST NOT be used outside it. Where the study concerns a resistance or susceptibility trait rather than an observed disease state, it is STRONGLY RECOMMENDED to also record the matching descendant of <code>"TO:0000387"</code> for <i>plant trait</i> as an author-defined column in <code>obs</code>. <code>TO:</code> terms are documentation only and are not validated by this schema. See <a href="#appendix-b-relevant-ontologies">Appendix B</a>.
        </td>
    </tr>
</tbody></table>

### *disease*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>disease</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be one or more human-readable names for the terms in <code>disease_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          For example, if the value of <code>disease_ontology_term_id</code> is <code>"MONDO:0004604 || MONDO:0043004 || MONDO:0800349 || MONDO:1030008"</code> then the value MUST be <code>"Hodgkin's lymphoma, lymphocytic-histiocytic predominance || Weil's disease || atrial fibrillation, familial, 16 || mitral valve insufficiency"</code>.
        </td>
    </tr>
</tbody></table>

### experimental_condition_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>experimental_condition_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if any observation was exposed to an experimental condition covered by this field; otherwise this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        Please refer to <a href="#appendix-b-relevant-ontologies">Appendix B</a> for relevant experimental condition ontologies according to your species.<br/><br/>
        The value MUST be either <code>"na"</code> or one or more experimental condition term identifiers in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of identifiers. <code>"na"</code> MUST NOT be combined with identifiers (see <a href="#general-requirements">General Requirements</a>).<br/><br/>
        For example, if the terms are <code>"uniprot:P05112"</code>, <code>"anti-uniprot:Q99467"</code>, <code>"EFO:0002757"</code>, <code>"CHEBI:16412"</code>, <code>"EFO:0001702"</code>, and <code>"CHEBI:41774"</code> then the value MUST be <code>"CHEBI:16412 || CHEBI:41774 || EFO:0001702 || EFO:0002757 || anti-uniprot:Q99467 || uniprot:P05112"</code>.<br/><br/>
        The value MUST be <code>"na"</code> when there is no experimental condition for this observation. If all observations are <code>"na"</code>, then this field MUST NOT be present.<br/><br/>
        If the experimental condition is a protein perturbation, then the value MUST include one or more UniProt terms such as <code>"uniprot:P08575"</code> for proteins or a UniProt term prefixed with <code>"anti-"</code> such as <code>"anti-uniprot:P08575"</code> for antibodies.<br/><br/>
        If the experimental condition is a chemical perturbation, then the value MUST include one or more descendants of <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_24431?lang=en"><code>"CHEBI:24431"</code></a> for <i>chemical entity</i> (for <i>Viridiplantae</i>, a matching <code>PECO:</code> term satisfies this requirement, see below).<br/><br/>
        The following CHEBI terms MUST NOT be used:
        <ul>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_23367?lang=en"><code>"CHEBI:23367"</code></a> for <i>molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_24431?lang=en"><code>"CHEBI:24431"</code></a> for <i>chemical entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_24835?lang=en"><code>"CHEBI:24835"</code></a> for <i>inorganic molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_24867?lang=en"><code>"CHEBI:24867"</code></a> for <i>monoatomic ion</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_24870?lang=en"><code>"CHEBI:24870"</code></a> for <i>ion</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_25212?lang=en"><code>"CHEBI:25212"</code></a> for <i>metabolite</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_25367?lang=en"><code>"CHEBI:25367"</code></a> for <i>molecule</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_25699?lang=en"><code>"CHEBI:25699"</code></a> for <i>organic ion</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33238?lang=en"><code>"CHEBI:33238"</code></a> for <i>monoatomic entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33259?lang=en"><code>"CHEBI:33259"</code></a> for <i>elemental molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33497?lang=en"><code>"CHEBI:33497"</code></a> for <i>transition element molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33595?lang=en"><code>"CHEBI:33595"</code></a> for <i>cyclic compound</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33674?lang=en"><code>"CHEBI:33674"</code></a> for <i>s-block molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_33675?lang=en"><code>"CHEBI:33675"</code></a> for <i>p-block molecular entity</i>
          </li> 
           <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_36342?lang=en"><code>"CHEBI:36342"</code></a> for <i>subatomic particle</i> and its descendants
          </li>         
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_36357?lang=en"><code>"CHEBI:36357"</code></a> for <i>polyatomic entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_36358?lang=en"><code>"CHEBI:36358"</code></a> for <i>polyatomic ion</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_36914?lang=en"><code>"CHEBI:36914"</code></a> for <i>inorganic ion</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_37577?lang=en"><code>"CHEBI:37577"</code></a> for <i>heteroatomic molecular entity</i>
          </li>
          <li>
            <a href="https://www.ebi.ac.uk/ols4/ontologies/chebi/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FCHEBI_50906?lang=en"><code>"CHEBI:50906"</code></a> for <i>role</i> and its descendants
          </li>
        </ul>
        If the experimental condition is a diet perturbation, then the value MUST include either <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0002755"><code>"EFO:0002755"</code></a> for <i>diet</i>, its most accurate descendant, or <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0002756"><code>"EFO:0002756"</code></a> for <i>fasting</i> (for <i>Viridiplantae</i>, a matching <code>PECO:</code> term satisfies this requirement, see below).<br/><br/>
        If the experimental condition is a temperature perturbation, then the value MUST include <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0001702"><code>"EFO:0001702"</code></a> for <i>temperature</i> (for <i>Viridiplantae</i>, a matching <code>PECO:</code> term satisfies this requirement, see below).<br/><br/>
        If <code>organism_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i> or one of its descendants, the value MAY also include one or more descendants of <a href="http://browser.planteome.org/amigo/term/PECO:0001001"><code>"PECO:0001001"</code></a> for <i>plant exposure</i>, covering the biotic and abiotic exposures and growing conditions used in plant experiments (water deficit, red light, photoperiod, soil type, fertiliser, nutrients, growth hormone application). An applied stress (e.g. drought) is recorded here as a <code>PECO:</code> term, not in <a href="#disease_ontology_term_id"><code>disease_ontology_term_id</code></a>. For <i>Viridiplantae</i>, a matching <code>PECO:</code> term satisfies the chemical, diet and temperature requirements above; the corresponding <code>CHEBI:</code> or <code>EFO:</code> term MAY then also be added. <code>PECO:</code> terms MUST NOT be used for any organism outside Viridiplantae.<br/><br/>
        Other values MUST NOT be present for experimental conditions. 
      </td>
    </tr>
</tbody></table>

### *experimental_condition*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>experimental_condition</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>obs['experimental_condition_ontology_term_id']</code> is present; otherwise this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
          This MUST be <code>"na"</code> if the value of <code>experimental_condition_ontology_term_id</code> is <code>"na"</code>.<br/><br/>
          Otherwise, this MUST be one or more human-readable names for the terms in <code>experimental_condition_ontology_term_id</code> in the same order separated by the delimiter <code>" || "</code>.<br/><br/>
          The human-readable name of a UniProt term is its UniProtKB entry name (e.g. <code>"IL4_HUMAN"</code>), the entry name of the canonical entry for an isoform accession. If an antibody value is present, then the human-readable name is prefixed with <code>"anti-"</code> such as <code>"anti-PTPRC_HUMAN"</code>.<br/><br/>For example, if the value of <code>experimental_condition_ontology_term_id</code> is <code>"CHEBI:16412 || CHEBI:41774 || EFO:0001702 || EFO:0002757 || anti-uniprot:Q99467 || uniprot:P05112"</code> then the value of <code>experimental_condition</code> MUST be <code>"lipopolysaccharide || tamoxifen || temperature || high fat diet || anti-CD180_HUMAN || IL4_HUMAN"</code>.
      </td>
    </tr>
</tbody></table>

### *perturbation_types*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>perturbation_types</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>obs['experimental_condition_ontology_term_id']</code> or <code>obs['genetic_perturbation_id']</code> is present; otherwise this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The value MUST be <code>"no perturbations"</code> when:
          <ul>
            <li>only one of <code>obs['experimental_condition_ontology_term_id']</code> or <code>obs['genetic_perturbation_id']</code> is present and its value is <code>"na"</code></li>
            <li>both <code>obs['experimental_condition_ontology_term_id']</code> and <code>obs['genetic_perturbation_id']</code> are present and their values are <code>"na"</code></li>
          </ul>
          Otherwise, the value MUST be the <b>set</b> of perturbation types present in the observation, limited to the following types:
            <ul>
              <li> <code>"chemical"</code></li>
              <li> <code>"diet"</code></li>
              <li> <code>"genetic"</code></li>
              <li> <code>"protein"</code></li>
              <li> <code>"temperature"</code></li>
              <li> <code>"environmental"</code></li>
            </ul>
          and formatted in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of elements.<br/><br/>
          If <code>experimental_condition_ontology_term_id</code> contains a <code>"CHEBI:"</code> term identifier, then <code>"chemical"</code> MUST be added to the set of values.<br/><br/>
          If <code>experimental_condition_ontology_term_id</code> contains the <code>"EFO:0002755"</code> term identifier, its descendants, or the <code>"EFO:0002756"</code> term identifier, then <code>"diet"</code> MUST be added to the set of values.<br/><br/>
          If <code>obs['<a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md#genetic_perturbation_id">genetic_perturbation_id</a>']</code> is present and its value is not <code>"na"</code>, then <code>"genetic"</code> MUST be added to the set of values, even if every perturbation referenced by the observation has the role <code>"control"</code> (the observation was still transduced, as in CELLxGENE).<br/><br/>
          If <code>experimental_condition_ontology_term_id</code> contains a <code>"uniprot:"</code> or <code>"anti-uniprot:"</code> term identifier, then <code>"protein"</code> MUST be added to the set of values.<br/><br/>
          If <code>experimental_condition_ontology_term_id</code> contains the <code>"EFO:0001702"</code> term identifier, then <code>"temperature"</code> MUST be added to the set of values.<br/><br/>
          If <code>experimental_condition_ontology_term_id</code> contains a <code>"PECO:"</code> term identifier (a descendant of <code>"PECO:0001001"</code> for <i>plant exposure</i>), then the set MUST include the matching type, whether or not the corresponding <code>CHEBI:</code> or <code>EFO:</code> term is also present: <code>"chemical"</code> for a chemical or nutrient application, <code>"diet"</code> for a nutrient regime, <code>"temperature"</code> for a thermal condition, and <code>"environmental"</code> for any other growing condition, treatment or applied stress such as photoperiod, light quality, water deficit or drought, soil type or biotic challenge. Where a <code>"PECO:"</code> term matches more than one type, all matching types MUST be added; where it clearly matches none, <code>"environmental"</code> MUST be used. A <code>"PECO:"</code> term therefore never leaves the set empty, and <code>"no perturbations"</code> MUST NOT be used for an observation carrying one.
      </td>
    </tr>
</tbody></table>

### donor_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>donor_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If <code>tissue_type</code> is <code>"cell line"</code>, this MUST be <code>"na"</code>; otherwise, this MUST NOT be <code>"na"</code>, but MUST be free-text that identifies a unique individual that data were derived from, with two exceptions: <code>"pooled"</code> and <code>"unknown"</code>, used as described below.<br/><br/>
          It is STRONGLY RECOMMENDED that this identifier be designed so that it is unique to all datasets, specifically datasets from a same collection (sharing the same DOI).<br/><br/>
          It is STRONGLY RECOMMENDED that <code>"pooled"</code> be used  for observations from a sample of multiple individuals that were not confidently assigned to a single individual through demultiplexing.<br/><br/>
          It is STRONGLY RECOMMENDED that <code>"unknown"</code> only be used for observations in a dataset when it is not known which observations are from the same individual.
        </td>
    </tr>
</tbody></table>

### is_primary_data

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>is_primary_data</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>bool</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> or <i>bead-based</i> assay, as defined in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial schema</a>, this MUST be <code>False</code> if <code>uns['spatial']['is_single']</code> is <code>False</code>. For other spatial assays, a dataset with several libraries (<code>uns['spatial']['is_single']</code> is <code>False</code>) MAY be primary data.<br/><br/>
          This MUST be <code>True</code> if this is the canonical instance of this cellular observation and <code>False</code> if not.<br/><br/>
          This is commonly <code>False</code> for meta-analyses reusing data or for secondary views of data.
        </td>
    </tr>
</tbody></table>

### suspension_type

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>suspension_type</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be <code>"cell"</code>, <code>"nucleus"</code>, or <code>"na"</code>.<br/><br/>
          This MUST be the correct type for the corresponding assay:
          <table>
          <thead>
          <tr>
          <th>For Assay</th>
          <th>MUST Use</th>
          </tr>
          </thead>
          <tbody>
            <tr>
              <td><i>10x transcription profiling</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030080"><code>EFO:0030080</code></a>] and its descendants</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr> 
            <tr>
              <td><i>ATAC-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0007045"><code>EFO:0007045</code></a>] and its descendants</td>
              <td><code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>BD Rhapsody Targeted mRNA</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0700004"><code>EFO:0700004</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>BD Rhapsody Whole Transcriptome Analysis</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0700003"><code>EFO:0700003</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>CEL-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008679"><code>EFO:0008679</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>CEL-seq2</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010010"><code>EFO:0010010</code></a>] and its descendants</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>DroNc-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008720"><code>EFO:0008720</code></a>]</td>
              <td><code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>Drop-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008722"><code>EFO:0008722</code></a>]</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>GEXSCOPE technology</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0700011"><code>EFO:0700011</code></a>]</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr> 
            <tr>
              <td><i>inDrop</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008780"><code>EFO:0008780</code></a>]</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>MARS-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008796"><code>EFO:0008796</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
           <tr>
             <td><i>mCT-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030060"><code>EFO:0030060</code></a>]</td>
             <td><code>"cell"</code> or <code>"nucleus"</code></td>
          </tr>
          <tr>
            <td><i>MERFISH</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008992"><code>EFO:0008992</code></a>] (a spatial assay, see below)</td>
            <td><code>"na"</code></td>
          </tr>
          <tr>
           <td><i>methylation profiling by high throughput sequencing</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0002761"><code>EFO:0002761</code></a>] and its descendants</td>
           <td><code>"nucleus"</code></td>
          </tr>
          <tr>
              <td><i>microwell-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030002"><code>EFO:0030002</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>    
            <tr>
              <td><i>Patch-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008853"><code>EFO:0008853</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>Quartz-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008877"><code>EFO:0008877</code></a>]</td>
              <td><code>"cell"</code></td>
           </tr>
          <tr>
            <td><i>ScaleBio single cell RNA sequencing</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022490"><code>EFO:0022490</code></a>]</td>
           <td><code>"cell"</code> or <code>"nucleus"</code></td>
          </tr>
            <tr>
              <td><i>sci-Plex</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030026"><code>EFO:0030026</code></a>]</td>
              <td><code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>sci-RNA-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010550"><code>EFO:0010550</code></a>] (the term itself; its descendants <i>sci-Plex</i> and <i>sci-RNA-seq3</i> have their own rows)</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>sci-RNA-seq3</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030028"><code>EFO:0030028</code></a>]</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td><i>Seq-Well</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008919"><code>EFO:0008919</code></a>] and its descendants</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>Smart-like</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010184"><code>EFO:0010184</code></a>] and its descendants</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr>
            <tr>
              <td>any <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope">spatial assay</a>: <i>spatial transcriptomics</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008994"><code>EFO:0008994</code></a>], <i>spatial molecular profiling assay</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920105"><code>EFO:0920105</code></a>] or <i>smFISH</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009918"><code>EFO:0009918</code></a>], and their descendants (e.g. <i>MERFISH</i>, <i>Xenium</i>, <i>Visium HD</i>)</td>
              <td><code>"na"</code></td>
           </tr> 
            <tr>
              <td><i>SPLiT-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009919"><code>EFO:0009919</code></a>] and its descendants</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr> 
            <tr>
              <td><i>STRT-seq</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008953"><code>EFO:0008953</code></a>] and its descendants</td>
              <td><code>"cell"</code></td>
           </tr>
            <tr>
              <td><i>TruDrop</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0700010"><code>EFO:0700010</code></a>]</td>
              <td><code>"cell"</code> or <code>"nucleus"</code></td>
           </tr> 
          </tbody></table>
          If the assay does not appear in this table, the most appropriate value MUST be selected.
        </td>
    </tr>
</tbody></table>

## `obsm` (Embeddings)

The value for each `str` key MUST be a  `numpy.ndarray` of shape `(n_obs, m)`, where `n_obs` is the number of rows in `X` and `m >= 2`.

For spatial assays, the spatial coordinates are stored in `obsm['spatial']`, described in the [spatial schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#spatial).

### X_{suffix}

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>X_{suffix}</code> with the following requirements:<br/><br/>
      <ul>
        <li>{suffix} MUST be at least one character in length.</li>
        <li>The first character of {suffix} MUST be a letter of the alphabet and the remaining characters MUST be alphanumeric characters, <code>'_'</code>, <code>'-'</code>, or <code>'.'</code> (This is equivalent to the regular expression pattern <code>"^[a-zA-Z][a-zA-Z0-9_.-]*$"</code>.)</li>
        <li>{suffix} MUST NOT be <code>"spatial"</code>.</li>
      </ul>
      <b>Note:</b> See also <code><a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#default_embedding">default_embedding</a></code> in <code><a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#uns-dataset-metadata">uns</a></code>.</td>
    </tr>
    <tr>
      <th>Requirement</th>
         <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>numpy.ndarray</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td> 
          If present, this MUST meet the following requirements:
          <ul>
            <li>MUST have the same number of rows as <code>X</code> and MUST include at least two columns</li>
            <li>MUST be a <a href="https://numpy.org/doc/stable/reference/generated/numpy.dtype.kind.html"><code>numpy.dtype.kind</code></a> of <code>"f"</code>, <code>"i"</code>, or <code>"u"</code></li>
            <li>MUST NOT contain any <a href="https://numpy.org/devdocs/reference/constants.html#numpy.inf">positive infinity (<code>numpy.inf</code>)</a> or negative infinity (<code>-numpy.inf</code>) values</li>
            <li>MUST NOT contain all <a href="https://numpy.org/devdocs/reference/constants.html#numpy.nan">Not a Number (<code>numpy.nan</code>)</a> values</li>
          </ul>
        </td>
    </tr>
</tbody></table>

## `obsp`

If present, the size of the ndarray stored for a key in `obsp` MUST NOT be zero.

## `var` and `raw.var` (Gene Metadata)

`var` and `raw.var` are both of type [`pandas.DataFrame`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).

### index

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>index</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The index of the <code>pandas.DataFrame</code> MUST contain unique identifiers for features (Ensembl gene IDs, or ERCC IDs for spike-ins). If present, the index of <code>raw.var</code> MUST be identical to the index of <code>var</code>.<br/><br/>
          Here, we accept both genes and ERCC spike-ins. In short, ENSEMBL identifiers are required for genes and <a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4978944/">External RNA Controls Consortium (ERCC)</a> identifiers for <a href="https://www.thermofisher.com/document-connect/document-connect.html?url=https%3A%2F%2Fassets.thermofisher.com%2FTFS-Assets%2FLSG%2Fmanuals%2Fcms_086340.pdf&title=VXNlciBHdWlkZTogRVJDQyBSTkEgU3Bpa2UtSW4gQ29udHJvbCBNaXhlcyAoRW5nbGlzaCAp">RNA Spike-In Control Mixes</a> to ensure that all datasets measure the same features and can therefore be integrated.<br/><br/>
          If the feature is a gene then the value MUST be the <code>gene_id</code> attribute from the Ensembl gene annotation of either the <code>organism_ontology_term_id</code> or <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A2697049"><code>NCBITaxon:2697049</code></a> for <i>Severe acute respiratory syndrome coronavirus 2</i> (SARS-CoV-2) (see <a href="#feature_reference"><code>feature_reference</code></a>). scFAIR allows gene annotations from any species, and any release present in the Ensembl database.<br/><br/>
          The Ensembl release and assembly used for gene annotation MUST also be specified in <a href="#uns-dataset-metadata"><code>uns</code></a> entries <a href="#ensembl_release"><code>ensembl_release</code></a>, and <a href="#ensembl_assembly"><code>ensembl_assembly</code></a>.<br/><br/>
          <b>Note:</b> Version numbers MUST be removed from the <code>gene_id</code> if it is prefixed with <code>"ENS"</code> for <i>Ensembl stable identifier</i>. See <a href="https://ensembl.org/Help/Faq?id=488">I have an Ensembl ID, what can I tell about it from the ID?</a> For example, if the <code>gene_id</code> is <code>“ENSG00000186092.7”</code>, then the value MUST be <code>“ENSG00000186092”</code>.<br/><br/>
          If the feature is a <a href="https://www.thermofisher.com/document-connect/document-connect.html?url=https%3A%2F%2Fassets.thermofisher.com%2FTFS-Assets%2FLSG%2Fmanuals%2Fcms_086340.pdf&title=VXNlciBHdWlkZTogRVJDQyBSTkEgU3Bpa2UtSW4gQ29udHJvbCBNaXhlcyAoRW5nbGlzaCAp">RNA Spike-In Control Mix</a> then the value MUST be an ERCC Spike-In identifier (e.g. <code>"ERCC-00002"</code>) from <a href="https://assets.thermofisher.com/TFS-Assets/LSG/manuals/cms_095047.txt">cms_095047.txt</a>.<br/>
        Of note, in the h5ad file, this is stored as an attribute of <code>var</code> named <code>_index</code>, pointing to an existing <code>var</code> metadata.
        </td>
    </tr>
</tbody></table>

### feature_is_filtered

This column is REQUIRED only in the `var` dataframe. This column MUST NOT be present in `raw.var`:

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_is_filtered</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>bool</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          When a raw matrix is not present, the value for all features MUST be <code>False</code>.<br/><br/>
          When both a raw and normalized matrix are present, this MUST be <code>True</code> if the feature was filtered out in the normalized matrix (<code>X</code>) but is present in the raw matrix (<code>raw.X</code>). The value for all cells of the given feature in the normalized matrix MUST be <code>0</code>. If a feature contains all zeroes in the normalized matrix, then either the corresponding feature in the raw matrix MUST be all zeroes or the value MUST be <code>True</code>.
        </td>
    </tr>
</tbody></table>

### *feature_biotype*

This column is REQUIRED in the `var` dataframe and if present, also in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_biotype</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be <code>"gene"</code> or <code>"spike-in"</code>.</td>
    </tr>
</tbody></table>

### *feature_length*

This column is REQUIRED in the `var` dataframe and if present, in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_length</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>uint</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
        Number of base-pairs (bps) usually used for some normalizations such as RPKM. The value SHOULD be calculated as the median of the lengths of isoforms, reusing the median calculation from <a href="https://doi.org/10.1093/bioinformatics/btac561">GTFtools: a software package for analyzing various features of gene models.</a>
      </td>
    </tr>
</tbody></table>

### *feature_name*

This column is REQUIRED in the `var` dataframe and if present, in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_name</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If the <code>feature_biotype</code> is <code>"spike-in"</code> then this MUST be the ERCC Spike-In identifier appended with <code>" (spike-in control)"</code>.<br/><br/>
          If the <code>feature_biotype</code> is <code>"gene"</code> and a <code>gene_name</code> attribute is assigned to the <code>var.index</code> feature identifier in its corresponding gene reference, this MUST be the value of the <code>gene_name</code>.<br/><br/>
          If a <code>gene_name</code> attribute is not assigned, then this MUST default to the <code>var.index</code> feature identifier. 
        </td>
    </tr>
</tbody></table>

### *feature_reference*

This column is REQUIRED in the `var` dataframe and if present, in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_reference</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the reference organism for the corresponding feature. For example, if the feature comes from the <i>Caenorhabditis elegans</i> assembly then the value MUST be <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A6239"><code>"NCBITaxon:6239"</code></a>.<br /><br />
          Special case when the feature comes from <i>SARS-CoV-2</i>, then the value MUST be <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A2697049"><code>"NCBITaxon:2697049"</code></a><br /><br />
          Similarly, if the feature is an <i>ERCC Spike-Ins</i>, then the value MUST be <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A32630"><code>"NCBITaxon:32630"</code></a>
        </td>
    </tr>
</tbody></table>

### *feature_type*

This column is REQUIRED in the `var` dataframe and if present, in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_type</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If the <code>feature_biotype</code> is <code>"gene"</code> then this MUST be the gene type assigned to the feature identifier in <code>var.index</code>.<br/><br/>
          If the <code>feature_biotype</code> is <code>"spike-in"</code> then this MUST be <code>"synthetic"</code>.<br/><br/>
          See <a href="https://useast.ensembl.org/info/genome/genebuild/biotypes.html ">Ensembl</a> references.
        </td>
    </tr>
</tbody></table>

### feature_chromosome

This column is REQUIRED in the `var` dataframe and if present, in the `raw.var` dataframe.

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>feature_chromosome</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If the <code>feature_biotype</code> is <code>"gene"</code> then this MUST be the chromosome location corresponding to the feature identifier in <code>var.index</code>.<br/><br/>
          If the <code>feature_biotype</code> is <code>"spike-in"</code> then this MUST be <code>"na"</code>.<br/><br/>
          Each chromosome name MUST be the Ensembl sequence name, copied verbatim from the <a href="https://www.ncbi.nlm.nih.gov/genbank/fastaformat/">sequence identifier</a> of the Ensembl assembly FASTA of the feature's organism (its <a href="#feature_reference"><code>feature_reference</code></a>). The only change allowed is the removal of a <code>"chr"</code> prefix, if present.<br/><br/>
          For example, the mitochondrial genome is <code>"MT"</code> for <i>Homo sapiens</i> (GRCh38), <code>"mitochondrion_genome"</code> for <i>Drosophila melanogaster</i> (BDGP6) and <code>"MtDNA"</code> for <i>Caenorhabditis elegans</i> (WBcel235).
        </td>
    </tr>
</tbody></table>

## `varm`

If present, the size of the ndarray stored for a key in `varm` MUST NOT be zero.

## `varp`

If present, the size of the ndarray stored for a key in `varp` MUST NOT be zero.

## `uns` (Dataset Metadata)

`uns` is an ordered dictionary with a `str` key. The data stored as a value for a key in `uns` MUST be `True`, `False`, `None`, or its size MUST NOT be zero.

### ensembl_release

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>ensembl_release</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code> or <code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If the gene annotation comes from an Ensembl site with numbered releases, the value MUST be the <b>Ensembl</b> release number of that site, as an <code>int</code> or as a <code>str</code> of digits (<code>115</code> or <code>"115"</code>): either the release of <a href="https://ftp.ensembl.org/pub/">ftp.ensembl.org</a>, e.g. <code>115</code> for <a href="https://ftp.ensembl.org/pub/release-115/">Ensembl r.115</a>, or the release of the Ensembl Plants or Ensembl Metazoa division (<a href="https://ftp.ensemblgenomes.ebi.ac.uk/pub/">ftp.ensemblgenomes.ebi.ac.uk</a>), e.g. <code>63</code> for <a href="https://ftp.ensemblgenomes.ebi.ac.uk/pub/plants/release-63/">Ensembl Plants r.63</a>. Note that the two numberings differ.<br/><br/>
          If the species is available only on the new Ensembl platform (<a href="https://ftp.ebi.ac.uk/pub/ensemblorganisms/">ftp.ebi.ac.uk/pub/ensemblorganisms</a>), which is organised by assembly accession and genebuild date and has no release number, the value MUST be the genebuild date of the annotation as a <code>str</code> in the format <code>"YYYY_MM"</code> (the date directory of the download path, e.g. <code>"2023_03"</code>), and <a href="#ensembl_assembly"><code>ensembl_assembly</code></a> MUST be the assembly accession.
        </td>
    </tr>
</tbody></table>

### ensembl_assembly

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>ensembl_assembly</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The value MUST be the <b>Ensembl</b> assembly name of the assembly used for gene annotation, e.g. <code>"GRCh38.p14"</code> for <i>Homo sapiens</i> release 115. You can relate for e.g. to this <a href="https://www.ensembl.org/info/website/archives/assembly.html">correspondance table</a>.<br/><br/>
          If the species is available only on the new Ensembl platform (see <a href="#ensembl_release"><code>ensembl_release</code></a>), the value MUST be the GCA or GCF assembly accession, with its version, under which the annotation was downloaded (e.g. <code>"GCA_000001405.29"</code> for the path <code>GCA/000/001/405/29/</code>).
        </td>
    </tr>
</tbody></table>

### organism_ontology_term_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>organism_ontology_term_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the <code>NCBITaxon</code> ontology term corresponding to the main organism of the study, e.g. <code>"NCBITaxon:7227"</code> for <i>Drosophila melanogaster</i>, <code>"NCBITaxon:9606"</code> for <i>Homo sapiens</i>, or <code>"NCBITaxon:10090"</code> for <i>Mus musculus</i> and its descendants.<br/><br/>
          In this schema version, this MUST be <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33208"><code>"NCBITaxon:33208"</code></a> for <i>Metazoa</i> or <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>"NCBITaxon:33090"</code></a> for <i>Viridiplantae</i>, or a descendant of either. Support for other kingdoms MAY be requested from the schema maintainers.
        </td>
    </tr>
</tbody></table>

### *organism*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>organism</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the human-readable name assigned to the value of <code>organism_ontology_term_id</code>.
        </td>
    </tr>
</tbody></table>

### title

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>title</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This text describes and differentiates the dataset from other datasets.<br/><br/>
        It is STRONGLY RECOMMENDED to make sure that each dataset <code>title</code> is unique and does not depend on other metadata such as a different <code>assay</code> to disambiguate it from other datasets.
      </td>
    </tr>
</tbody></table>

### *schema_reference*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>schema_reference</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This MUST be a valid schema URL e.g. the current one <code>"https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md"</code>.<br/><br/>
        The URL of the release tag, <code>"https://github.com/scFAIR/scFAIR_schema/blob/7.1.0+scfair1.0/schema/7.1.0/schema.md"</code>, is also valid: it points to the text of release <code>7.1.0+scfair1.0</code>, frozen by the tag (see <a href="#schema-versioning">Schema versioning</a>), while the <code>main</code> URL follows later corrections.<br/><br/>
        Two URLs written by earlier drafts of this schema remain valid, so that files made with them still pass: <code>"https://github.com/scFAIR/scFAIR/blob/main/schema/7.1.0/schema.md"</code> (the former name of this repository, which redirects to the current one) and <code>"https://github.com/scFAIR/scFAIR/edit/main/schema/7.1.0/schema.md"</code> (the form required until December 2026).
      </td>
    </tr>
</tbody></table>

### *schema_version*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>schema_version</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
      <td>
        This MUST be a valid schema version e.g. the current one <code>"7.1.0+scfair1.0"</code> (see <a href="#schema-versioning">Schema versioning</a>).<br/><br/>
        The value <code>"7.1.0_scfair"</code>, written by earlier drafts of this schema (February to June 2026), remains valid, so that files made with it still pass.
      </td>
    </tr>
</tbody></table>

---

The following keys and values in `uns` are OPTIONAL. If the key is present, then its value MUST NOT be empty.

### analysis_pipeline

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>analysis_pipeline</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          A JSON entry describing the analysis pipeline used to preprocess (sequencing, alignment, counting) and perform the downstream analysis (filtering, normalization, dimension reduction, integration, clustering, annotation of the clusters) of the dataset.<br/><br/>
          The JSON MUST follow the standard defined in <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md"><code>schema_analysis_json.md</code></a>.<br/><br/>
          The goal of this field is to better understand how the results were obtained and also to enhance reproducibility.
        </td>
    </tr>
</tbody></table>

### batch_condition

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>batch_condition</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>list[str]</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          <code>str</code> values MUST refer to cell metadata keys in <code>obs</code>. Together, these keys define the <i>batches</i> that a normalization or integration algorithm should be aware of.<br/><br/>
          For example if <code>"patient"</code> and <code>"seqBatch"</code> are keys of vectors of cell metadata, either <code>["patient"]</code>, <code>["seqBatch"]</code>, or <code>["patient", "seqBatch"]</code> are valid values.
        </td>
    </tr>
</tbody></table>

### *citation*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>citation</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the DOI URL of the publication associated with the dataset, e.g. <code>"https://doi.org/10.xxxx/xxxxx"</code>.
        </td>
    </tr>
</tbody></table>

### {column}_colors

<table><tbody>
  <tr>
    <th>Key</th>
      <td>
        <code>{column}_colors</code> where {column} MUST be the name of a <code>category</code> data type column in <code>obs</code> that<br/> is annotated by the data submitter or curator.<br/><br/>
        {column} can be for example <code>assay</code>, <code>assay_ontology_term_id</code>, <code>cell_type</code>, or any other categorical <code>obs</code>.
      </td>
  </tr>
  <tr>
    <th>Requirement</th>
    <td>OPTIONAL</td>
  </tr>
  <tr>
    <th>Type</th>
    <td><code>numpy.ndarray</code>.</td>
  </tr>
  <tr>
    <th>Value</th>
      <td>
        This MUST be a 1-D array of shape <code>(, c)</code>, where <code>c</code> is greater than or equal to the<br/> number of categories in the {column} as calculated by:<br/><br/>
           <samp>anndata.obs.{column}.cat.categories.size</samp><br/><br/>
        The color code at the Nth position in the <code>ndarray</code> corresponds to the Nth category of <samp>anndata.obs.{column}.cat.categories</samp>.<br/><br/>
        For example, if <code>cell_type_ontology_term_id</code> includes two categories:<br/><br/>
        <samp>anndata.obs.cell_type_ontology_term_id.cat.categories.values</samp><br/><br/>
        <samp>array(['CL:0000057', 'CL:0000115'], dtype='object')</samp><br/><br/>
        then <code>cell_type_ontology_term_id_colors</code> MUST contain two or more colors such as:<br/><br/>
        <samp>['aqua' 'blueviolet']</samp><br/><br/>where <code>'aqua'</code> is the color assigned to <code>'CL:0000057'</code> and <code>'blueviolet'</code> is the color assigned to<br/> <code>'CL:0000115'</code>.<br/><br/>
        All elements in the <code>ndarray</code> MUST use the same color model, limited to:
          <table>
          <thead>
            <tr>
              <th>Color Model</th>
              <th>Element Format</th>
            </tr>
          </thead><tbody>
            <tr>
              <td>
                <a href="https://www.w3.org/TR/css-color-4/#named-colors"><i>Named Colors </i></a>
              </td>
              <td>
                <code>str</code>. MUST be a case-insensitive CSS4 color name with no spaces such as<br/> <code>"aliceblue"</code>
              </td>
            </tr>
            <tr>
             <td>
              <a href="https://www.w3.org/TR/css-color-4/#hex-notation"><i>Hex Triplet</i></a>
             </td>
             <td>
               <code>str</code>. MUST start with <code>"#"</code> immediately followed by six case-insensitive hexadecimal<br/> characters as in <code>"#08c0ff"</code>
             </td>
            </tr>
          </tbody></table>
        </td>
    </tr>
</tbody></table>

### default_embedding

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>default_embedding</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The value MUST match a key to an embedding in <code>obsm</code> for the embedding to be displayed by default in any portal.
        </td>
    </tr>
</tbody></table>

### X_approximate_distribution

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>X_approximate_distribution</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This field enables the data submitter or curator to specify the data distribution explicitly and not relying on portal automatic detection of the type of data (raw counts, or normalized).<br/><br/>
          The value MUST be <code>"count"</code> (for data whose distributions are best approximated by counting distributions like Poisson, Binomial, or Negative Binomial) or <code>"normal"</code> (for data whose distributions are best approximated by the Gaussian distribution.)
        </td>
    </tr>
</tbody></table>

---

## Appendix A. Changelog

### Schema v7.1.0
This is the first fork of CELLxGENE schema. So, here are recorded the differences with CZI CELLxGENE schema v7.1.0

* [Schema versioning](#schema-versioning): the version is the CELLxGENE version followed by `+scfair` and the scFAIR release number (`7.1.0+scfair1.0`). Semantic Versioning ignores this suffix (build metadata) when ordering versions, so scFAIR releases are told apart by the full version string and by the Git tag of the same name, which freezes the text of each release
* **Required ontologies**
  * Moved the **Required Ontologies** table of the CELLxGENE *Integration Metadata* section to [Appendix B. Relevant ontologies](#appendix-b-relevant-ontologies). Its *Release* column now gives a reference release instead of a release pinned to the schema version: later releases MAY be used, and terms that are obsolete in the release used MUST NOT be used
  * Made the [Uberon collected metazoan ontology] (`collected-metazoan`) of the [Uberon multi-species anatomy ontology] the validation source for anatomy, cell types, and developmental and life stages; the [Uberon composite metazoan ontology] MAY be used for search and roll-up only, because it drops merged taxon-specific identifiers (e.g. `FBbt:00000015`)
  * Defined in [General Requirements](#general-requirements) what a *descendant* is (transitive `is_a` closure, counting the genus of logical definitions, computed in `collected-metazoan` or, for a standalone ontology, in the ontology itself; the term itself only where stated) and what a *cross-referenced* term is
  * Added plants (PO, PSO, TO, PECO), other invertebrate ontologies (HAO, CTENO, CEPH, PORO), and the Xenopus Anatomy Ontology (XAO), a vertebrate ontology that also carries the Xenopus stage terms
  * Added [Appendix B.1](#b1-taxon-neutral-core-and-clade-specific-ontologies), which gives for each ontology its clade, the fields it applies to, its validation root and whether it is in `collected-metazoan`. The prefixes allowed in a field are those of the taxon-neutral core and of the organism's clade; `UBERON:`, `CL:` and `MONDO:` cover Metazoa only; Cellosaurus, HANCESTRO/AfPO, NCBITaxon, EFO and UniProt have their own rows; `ZFS:` is standalone (in no Uberon product) and `HsapDv:` is in `collected-metazoan`
  * The rule requiring OBO-format identifiers now names its exceptions: Cellosaurus and the `uniprot:` / `anti-uniprot:` identifiers
  * UniProt identifiers are checked against the current UniProtKB release (Swiss-Prot and TrEMBL) instead of the pinned Swiss-Prot 2026_01 file: the accession MUST be the primary accession of an active entry (not a secondary or deleted one), isoform accessions MAY be used, and the label is the UniProtKB entry name (of the canonical entry for an isoform)
  * Defined "ascending lexical order", used by every multi-term field, as Unicode code-point order (uppercase letters before lowercase letters)
* Expanded the **Note on types** of [General Requirements](#general-requirements) into an **Important note on types**, on the difference between reported Python types and HDF5 inner typing
* Added two paragraphs to [General Requirements](#general-requirements):
  * **Special values stand alone**: where a field allows `"unknown"` or `"na"` and also several terms, the special value MUST be the whole value, never combined with a term or with another special value
  * **Missing values**: every observation MUST have a value in each REQUIRED `obs` column, and in each conditionally REQUIRED `obs` column whose condition is met; `NaN`, null, a categorical code of `-1`, the empty string and a string of only whitespace are not values
* **Required Gene Annotations**
  * This section was removed, but its content was moved to the [`index`](#index-1) subsection of [`var` and `raw.var`](#var-and-rawvar-gene-metadata) section where it immediately applies
  * CZI CELLxGENE schema only handles certain Taxons, and specify a fixed Ensembl release for each species that they "attach" to the schema version as fixed. scFAIR allows gene annotations from any Ensembl species, and any release present in the [Ensembl database](https://www.ensembl.org/index.html). You can check available species from [species.json](https://ftp.ebi.ac.uk/pub/ensemblorganisms/species.json)
  * Removed GENCODE from authorized gene names. Only Ensembl is allowed
* [`X` (Matrix layers)](#x-matrix-layers)
  * Moved the scATAC-seq part (and requirement table) to scATAC-specific schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md)
* [`obs`](#obs-cell-metadata) (Cell metadata)
  * Reordered the fields to organize them better semantically-speaking
  * Removed `observation_joinid` as it is specific for CELLxGENE
  * Moved `array_row`, `array_col`, and `in_tissue` to spatial-specific schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#array_row)
  * Moved `genetic_perturbation_id`, `genetic_perturbation_strategy` to perturbation-specific schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md#genetic_perturbation_id)
  * Added `strain_or_genetic_background_term_id` and `strain_or_genetic_background` to describe strain, genotype,etc.. The term identifier SHOULD be a controlled value (suggested sources: EFO strain terms, strain or stock identifiers of the organism's model organism database or stock centre); the free-text field is the fallback
  * Modified `tissue_ontology_term_id` and `tissue` to allow for multiple terms with a separator ` || `
  * Modified `cell_type_ontology_term_id` and `cell_type` to allow for multiple terms with a separator ` || `
  * Modified `development_stage_ontology_term_id` and `development_stage` to allow for multiple terms with a separator ` || `
  * Modified `sex_ontology_term_id` and `sex` to allow multiple terms with a separator ` || ` for samples pooling individuals of different sexes (e.g. `"PATO:0000383 || PATO:0000384"`), for every organism (*Viridiplantae*, *Porifera*, *Ctenophora* and *Caenorhabditis elegans* included) and with PATO sex terms only (`"na"` and `"unknown"` are never part of a combination), to use `"na"` for any organism without an applicable sex phenotype, and to allow `"unknown"` for *Caenorhabditis elegans* when the sex was not recorded
  * `tissue_ontology_term_id`, `cell_type_ontology_term_id`, `development_stage_ontology_term_id`, `sex_ontology_term_id`, `self_reported_ethnicity_ontology_term_id` and `experimental_condition_ontology_term_id`, and `genetic_perturbation_id` of the perturb schema: the special values `"unknown"` and `"na"` MUST be the whole value and MUST NOT be combined with terms or with each other in a multi-term value (stated once in [General Requirements](#general-requirements), and in each field)
  * Stated the requirement of `experimental_condition_ontology_term_id` as REQUIRED if any observation was exposed to an experimental condition covered by the field, and MUST NOT be present otherwise (the CELLxGENE rule that the field is absent when all values are `"na"` is kept)
  * `development_stage_ontology_term_id`: the per-species validation roots are alternatives to `UBERON:0000105` rather than replacements (CELLxGENE: replacements), so a taxon-neutral `UBERON:` term remains valid when no more precise taxon-specific term exists. The per-species roots of this schema are `ZFS:0100000` excluding `ZFS:0000000`; `FBdv:00007014` or `FBdv:00005259` excluding `FBdv:00007012`, for any dipteran (with the three nuclear-cycle roots added below); and `WBls:0000075`, which replaces the three CELLxGENE *Caenorhabditis elegans* roots `WBls:0000669`, `WBls:0000803` and `WBls:0000804` (see below). For *Homo sapiens* and *Mus musculus* the value is the most accurate descendant of `HsapDv:0000000` and `MmusDv:0000000` *life cycle stage* (the root itself excluded), instead of the CELLxGENE `HsapDv:0000001` and `MmusDv:0000001` *life cycle*, which have no `is_a` descendants (their stages are attached to them by `part_of` only)
  * `development_stage_ontology_term_id`: allowed the stage terms of `CEPH:` and `PORO:` for their clades, and those of Uberon's species-specific life-stage ontologies (e.g. `RnorDv:`, `GgalDv:`), each for its own species; an organism with no row in the table uses such an ontology if one exists for its species, otherwise `UBERON:`
  * `development_stage_ontology_term_id`: replaced the *Caenorhabditis elegans* roots `WBls:0000669`, `WBls:0000803` and `WBls:0000804` by `WBls:0000075` *worm life stage*, and allowed `WBls:` for `NCBITaxon:6231` for *Nematoda* and `NCBITaxon:6157` for *Platyhelminthes*, or any of their descendants (CELLxGENE: *C. elegans* only), see [Appendix B.1](#b1-taxon-neutral-core-and-clade-specific-ontologies)
  * `development_stage_ontology_term_id`: added the *Diptera* roots `FBdv:00007011` *embryonic cycle*, `FBdv:00007022` *embryonic cycle interphase* and `FBdv:00007023` *embryonic cycle M-phase*, so that the nuclear cycles used to stage early embryos (e.g. `FBdv:00005292` *embryonic cycle 1*), which have no `is_a` path to the other roots, are valid
  * `development_stage_ontology_term_id`: excluded the descendants of `UBERON:0000071` *death stage* together with the term, and the roots of the species stage ontologies that `collected-metazoan` defines as `UBERON:0000105` restricted to a taxon (e.g. `HsapDv:0000000`, `RnorDv:0000000`, `XAO:1000000`; full list in [Appendix B.1](#b1-taxon-neutral-core-and-clade-specific-ontologies)), which are the root itself rather than one of its descendants
  * `tissue_ontology_term_id`: limited the prefixes to those listed in Appendix B.1 for the organism's clade, so that `GO:`, `NCBITaxon:`, `COB:`, the Allen brain atlases, `EMAPA:`, `MA:` and `EHDAA2:` terms merged into `collected-metazoan` are not allowed (human and mouse tissues use `UBERON:`, as in CELLxGENE)
  * `tissue_ontology_term_id`: extended the exclusions with `CL:0000000` *cell* and its descendants (CELLxGENE excludes only the cross-referenced cell terms of fly, zebrafish and worm), `UBERON:0003100` *female organism*, `UBERON:0003101` *male organism*, `UBERON:0007197` *hermaphroditic organism*, `HAO:0000013` *cell* and `HAO:0000014` *cell component*, and their descendants
  * `tissue_ontology_term_id`, `cell_type_ontology_term_id`, `development_stage_ontology_term_id`: a taxon-restricted equivalent or subclass of a taxon-neutral term (e.g. `FBbt:00000001` *organism* for `UBERON:0000468`) counts as more precise and MUST be used; the whole-fly example now recommends `FBbt:00000001`
  * `tissue`: added the `"unknown"` case (reachable through the `"primary cell culture"` branch)
  * `tissue_ontology_term_id`: when `tissue_type` is `"cell line"`, the value MAY combine several Cellosaurus terms with `" || "`, as Note 2 allows for the other branches (CELLxGENE: a single Cellosaurus term)
  * `cell_type_ontology_term_id`: dropped `CL:0000548` *animal cell* from the excluded terms, as it is obsolete in the pinned CL release
  * Updated `sex_ontology_term_id`, `tissue_ontology_term_id`, `cell_type_ontology_term_id`, `development_stage_ontology_term_id`, `experimental_condition_ontology_term_id`, `perturbation_types`, and `disease_ontology_term_id` to handle plants and new species such as invertebrates which were not handled before
  * `tissue_type`: added the rules for plants (callus is `"tissue"`; a cell suspension from a catalogued line is `"cell line"`, one established from a primary explant is `"primary cell culture"`; protoplast isolation is a dissociation method, so the value describes the source material)
  * Plants: allowed `PECO:` terms are descendants of `PECO:0001001` *plant exposure*; for Viridiplantae a matching `PECO:` term satisfies the chemical, diet and temperature requirements of `experimental_condition_ontology_term_id` (the `CHEBI:` or `EFO:` term MAY then be added); applied stresses (e.g. drought) are recorded as `PECO:` terms in `experimental_condition_ontology_term_id`, and `PSO:` terms in `disease_ontology_term_id` only for an observed disease or damage phenotype
  * `perturbation_types`: `"protein"` MUST also be added for an `"anti-uniprot:"` identifier, and `"genetic"` is added whenever `genetic_perturbation_id` is not `"na"`, even if all the perturbations of the observation have the role `"control"` (as in CELLxGENE, now stated explicitly)
  * `donor_id`: made `"pooled"` and `"unknown"` explicit exceptions to the rule that the value identifies a unique individual
  * `is_primary_data`: the rule that it MUST be `False` when `uns['spatial']['is_single']` is `False` now applies only to Visium spot-based and bead-based assays; a multi-library dataset of another spatial assay MAY be primary data
  * `suspension_type`: every spatial assay, as defined in the [spatial schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope) (descendants of `EFO:0008994`, `EFO:0920105` or `EFO:0009918`), MUST be `"na"`
  * `suspension_type`: added *sci-RNA-seq* (`EFO:0010550`, the term itself) with `"cell"` or `"nucleus"`, a row that CELLxGENE removed in schema 7.0.0; its descendants *sci-Plex* (`EFO:0030026`, `"nucleus"`) and *sci-RNA-seq3* (`EFO:0030028`, `"cell"` or `"nucleus"`) keep their own rows
  * `assay_ontology_term_id`: excluded *Visium HD* (`EFO:0920058` and its descendants) from the CELLxGENE Visium rules (assay uniformity, `cell_type_ontology_term_id` `"unknown"` outside the tissue), which now refer to the *Visium spot-based* family of the spatial schema
  * `assay_ontology_term_id`: mass-spectrometry and region-of-interest spatial assays (e.g. `EFO:0920114` *MS-spatial*, `EFO:0920109` *GeoMx*) are out of scope of this version
  * `assay_ontology_term_id`: spatial molecular profiling assays (descendants of `EFO:0920105`, e.g. *Xenium*) are exempt from the SHOULD on descendants of `EFO:0008995` *10x technology*
* [`obsm`](#obsm-embeddings) (Embeddings)
  * Modified [`X_{suffix}`](#x_suffix) section and related comments throughout the document to make the embedding optional for visualization (it was CELLxGENE-specific for its visualization portal)
  * Moved `spatial` to the spatial-specific schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#spatial).
  * The introduction now requires `m >= 2` columns, as in the [`X_{suffix}`](#x_suffix) table
* [`var` and `raw.var`](#var-and-rawvar-gene-metadata) (Gene metadata)
  * Modified [`index`](#index-1) subsection, as detailed above: identifiers are Ensembl gene IDs (or ERCC IDs for spike-ins), and the CELLxGENE clause allowing gene IDs from the Ensembl annotation of `NCBITaxon:2697049` *SARS-CoV-2* is kept
  * We think [`feature_type`](#feature_type) and [`feature_biotype`](#feature_biotype) are probably intertwined in CxG definition but for now we keep them as is for compatibility purpose
  * [`feature_length`](#feature_length): the median of the isoform lengths (GTFtools calculation) is now a SHOULD, as the value is supplied by the submitter (CELLxGENE Discover computes it)
  * Added [`feature_chromosome`](#feature_chromosome) to provide chromosome information for each feature. Useful for MT QC plot. Chromosome names are the Ensembl sequence names, verbatim from the Ensembl assembly FASTA of the feature's organism, with only a `"chr"` prefix removed (e.g. `"MT"` for human, `"mitochondrion_genome"` for *Drosophila melanogaster*, `"MtDNA"` for *Caenorhabditis elegans*)
  * Modified [`feature_reference`](#feature_reference) to allow other species. Only kept some examples.
* [`uns`](#uns-dataset-metadata) (Dataset Metadata)
  * Moved this entire section after [`var` and `raw.var`](#var-and-rawvar-gene-metadata), I think it was misplaced before.
  * Added [`ensembl_release`](#ensembl_release) to inform on the Ensembl release used for gene annotation, since scFAIR allows all available species in Ensembl. It is a release number, as an `int` or a `str` of digits (release of ftp.ensembl.org, or of the Ensembl Plants / Ensembl Metazoa division, whose numbering differs), or, for species only on the new Ensembl platform (no release number), the genebuild date `"YYYY_MM"` as a `str`, with [`ensembl_assembly`](#ensembl_assembly) then the GCA/GCF assembly accession
  * Added, then removed `ensembl_database` to inform on the Ensembl database used for gene annotation, since scFAIR allows all available species in Ensembl. Since the new Ensembl database does not separate the species as before.
  * Added [`ensembl_assembly`](#ensembl_assembly) to inform on the Ensembl assembly used for gene annotation, since scFAIR allows all available species in Ensembl
  * Added [`analysis_pipeline`](#analysis_pipeline) entry to store the analysis and annotation pipeline, as a JSON. The JSON schema itself is described in ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md)
  * Removed `is_pre_analysis` as it is specific for CELLxGENE collection handling
  * Moved <code>genetic_perturbations</code>, <code>genetic_perturbations[<i>id</i>]</code>, <code>genetic_perturbations[<i>id</i>]['role']</code>, <code>genetic_perturbations[<i>id</i>]['protospacer_sequence']</code>, <code>genetic_perturbations[<i>id</i>]['protospacer_adjacent_motif']</code>, <code>genetic_perturbations[<i>id</i>]['derived_genomic_regions']</code>, <code>genetic_perturbations[<i>id</i>]['derived_features']</code>, and <code>genetic_perturbations[<i>id</i>]['derived_features'][<i>feature_id</i>]</code> to perturb-specific schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md#genetic_perturbations)
  * Moved <code>spatial</code>, <code>spatial[<i>library_id</i>]</code>, <code>spatial['is_single']</code>, <code>spatial[<i>library_id</i>]['images']</code>, <code>spatial[<i>library_id</i>]['images']['fullres']</code>, <code>spatial[<i>library_id</i>]['images']['hires']</code>, <code>spatial[<i>library_id</i>]['scalefactors']</code>, <code>spatial[<i>library_id</i>]['scalefactors']['spot_diameter_fullres']</code>, and <code>spatial[<i>library_id</i>]['scalefactors']['tissue_hires_scalef']</code> to spatial-specific schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#spatial-1)
  * Modified `{column}_colors` so that anything can be edited by the data submitter or curator, and everything is thus optional.
  * Modified `organism_ontology_term_id` to allow any species of Metazoa or Viridiplantae (`NCBITaxon:33208`, `NCBITaxon:33090` or a descendant of either); other kingdoms may be requested from the maintainers
  * `organism` is typed `str` (CELLxGENE: categorical, which does not apply to `uns`)
  * Modified `citation` so that it contains only the DOI URL of the publication (instead of the full citation text generated by CELLxGENE). Made this field OPTIONAL
  * [`schema_reference`](#schema_reference) and [`schema_version`](#schema_version) MUST be a valid schema URL and version, e.g. the current ones `"https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md"` and `"7.1.0+scfair1.0"` (CELLxGENE: fixed values pointing to the CELLxGENE schema)
  * [`schema_reference`](#schema_reference): the URL of the release tag, `"https://github.com/scFAIR/scFAIR_schema/blob/7.1.0+scfair1.0/schema/7.1.0/schema.md"`, is valid, and the values written by earlier drafts of this schema remain valid: `"https://github.com/scFAIR/scFAIR/blob/main/schema/7.1.0/schema.md"` (former repository name) and `"https://github.com/scFAIR/scFAIR/edit/main/schema/7.1.0/schema.md"`; [`schema_version`](#schema_version): the draft value `"7.1.0_scfair"` remains valid
* Move scTAC-seq assets to atac-specific schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#scatac-seq-assets)
* Created the analysis-specific schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) in JSON, for storing the analysis and annotation pipeline. The JSON entry itself is stored in uns/[`analysis_pipeline`](#analysis_pipeline)
* Changed the format of the tables, specifically Annotator -> Requirement, and created a specific field for the type, instead of merging with Value
* Fields that CELLxGENE Discover fills in automatically, and that CELLxGENE curators MUST NOT annotate, MUST be supplied by the data submitter or curator in scFAIR: the human-readable labels in `obs` (`assay`, `cell_type`, `development_stage`, `disease`, `experimental_condition`, `self_reported_ethnicity`, `sex`, `tissue`), `perturbation_types`, `feature_biotype`, `feature_length`, `feature_name`, `feature_reference` and `feature_type` in `var`, and `organism`, `schema_reference` and `schema_version` in `uns` (`citation`, also auto-filled by CELLxGENE, is OPTIONAL in scFAIR)
* Restored CELLxGENE rules that had been lost when splitting the schema:
  * The assay-specific [`X` (Matrix layers)](#x-matrix-layers) requirements for scRNA-seq (UMI and non-UMI) assays
  * The `tissue_ontology_term_id` exclusions of the cross-referenced cell terms (`FBbt:00007002`, `ZFA:0009000`, `WBbt:0004017` and their descendants), `WBbt:0006803` *Nucleus*, the WBbt sex terms and `ZFA:0001093` *unspecified*
  * The `cell_type_ontology_term_id` exclusion of `WBbt:0006803` *Nucleus* and its descendants for *Caenorhabditis elegans*
  * The `development_stage_ontology_term_id` exclusions of `UBERON:0000071` *death stage* and `ZFS:0000000` *unknown*, and the per-species validation roots of `ZFS:`, `FBdv:` and `WBls:` (as alternatives to `UBERON:0000105`, see above)
  * The `var` index clause allowing *SARS-CoV-2* gene IDs
  * The `uns` rule allowing `True`, `False` and `None` values
* Synchronized with the final (approved) CELLxGENE schema v7.1.0:
  * Spatial rules now accept `EFO:0920001` for *bead-based spatial transcriptomics* or any of its descendants (e.g. *Slide-seqV2*, *Curio Seeker*) instead of an exact match on `EFO:0030062` for *Slide-seqV2*
  * Diet perturbations now also accept `EFO:0002756` for *fasting*, which maps to `"diet"` in `perturbation_types`
  * Updated the ontology releases in [Appendix B](#appendix-b-relevant-ontologies) to those pinned by CELLxGENE v7.1.0 (CL, Cellosaurus, CHEBI, EFO, FBbt, FBdv, HANCESTRO, MONDO, NCBITaxon, Uberon and its multi-species products, UniProt, ZFA)
* Fixed typos, broken links, malformed HTML and incorrect examples (ontology IDs and labels), and made `cell_type` REQUIRED like `cell_type_ontology_term_id`
* Used RFC 2119 keywords only where normative (e.g. "Datasets MAY have additional metadata", lowercase "only" in `donor_id`), and made every clade or organism condition state whether the clade term itself is included (organism clade conditions include it)
* Allowed `FBbt:` and `FBdv:` terms for `NCBITaxon:7147` for *Diptera* or any of its descendants (CELLxGENE: *Drosophila melanogaster* only)
* File formats (see [General Requirements](#general-requirements)):
  * Spatial datasets MAY be submitted as AnnData-Zarr stores, with the same content as `.h5ad` files (['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#file-formats))
  * It is STRONGLY RECOMMENDED to submit paired RNA + ATAC datasets as `.h5mu` (MuData) files, described in the new multiome schema (['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md))
* `assay_ontology_term_id` now also accepts descendants of `EFO:0920105` for *spatial molecular profiling assay* (e.g. *Xenium*), which EFO does not place under *assay by molecule*
* atac schema (['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md)):
  * The scope root is `EFO:0920117` *sc/snATAC-seq*, the parent of `EFO:0010891` *scATAC-seq* in EFO, so that *sciATAC-seq* (`EFO:0920119`), which EFO places outside `EFO:0010891`, is covered
  * The schema applies as soon as one observation has an scATAC-seq assay; its assays MUST then be all paired or all unpaired, so a dataset that mixes scATAC-seq and other assays is not valid
  * A fragments file is now REQUIRED for all scATAC-seq datasets, paired or unpaired, for any organism
  * Unpaired scATAC-seq `.h5ad` files now store peak or tile counts (instead of a gene activity matrix), with new `var` rules for genomic-region features
  * Unpaired scATAC-seq: the raw count matrix is now REQUIRED and the normalized matrix RECOMMENDED (CELLxGENE: normalized matrix REQUIRED)
  * Chromosome names and lengths are now taken from the Ensembl assembly declared in `uns['ensembl_assembly']`, replacing the GENCODE human and mouse chromosome tables. Names are the Ensembl sequence names verbatim, with only a `"chr"` prefix removed (e.g. `"1"` and `"MT"` for human, `"mitochondrion_genome"` for *Drosophila melanogaster*); there is no general rule renaming the mitochondrial genome to `"MT"`, and a 10x reference's `"chrM"` maps to the Ensembl name of the declared assembly
  * Stated explicitly that `var` genomic-region coordinates are 0-based and half-open (unlike the 1-based, fully closed `derived_genomic_regions` of the perturb schema)
  * `feature_name`, `feature_reference`, `feature_length` and `feature_type` MAY be present in `var`; if present, the core gene-centric rules do not apply to them (e.g. `feature_name` may hold a nearest-gene annotation)
  * The fragments file MUST be position-sorted and bgzip-compressed by the submitter (previously generated by CELLxGENE Discover): the rows of each chromosome are contiguous and sorted by start, the chromosomes in any order (what tabix needs), and the file SHOULD end with the BGZF end-of-file block
* spatial schema (['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md)):
  * Added a [Scope](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md#scope): spatial assays are descendants of `EFO:0008994`, `EFO:0920105` or `EFO:0009918`, in three families (Visium spot-based, bead-based, other spatial assays); this version covers transcriptomic spatial assays only, mass-spectrometry and region-of-interest assays (e.g. `EFO:0920114` *MS-spatial*, `EFO:0920109` *GeoMx*) being out of scope; `suspension_type` MUST be `"na"` for every spatial assay
  * A dataset MUST NOT mix spatial and non-spatial assays
  * Excluded *Visium HD* (`EFO:0920058` and its descendants) from the CELLxGENE Visium rules: it follows the rules for other spatial assays
  * Restored the CELLxGENE `X` requirements for Visium, and made the bead-based row explicit (same values as scRNA-seq with UMIs)
  * Added an `X` rule for other spatial assays: the raw matrix holds de-duplicated transcript counts per observation (segmented cell, bin or spot), and negative control probes, control codewords and blank codewords MUST NOT be included as features
  * For Visium spot-based assays, `assay_ontology_term_id` MUST be the slide-specific CytAssist term (`EFO:0022859` 6.5 mm or `EFO:0022860` 11 mm), not the parent `EFO:0022858`
  * Added requirements for spatial assays other than Visium spot-based and bead-based assays (e.g. Visium HD, Xenium, MERFISH, CosMx, Stereo-seq): `obs['spatial_library_id']`, `uns['spatial']['coordinate_unit']`, multiple libraries, `scalefactors['microns_per_pixel']`
  * `obs['spatial_library_id']` is REQUIRED for other spatial assays; otherwise it MAY be present only if `uns['spatial'][library_id]` is present, and MUST NOT be present otherwise
  * For other spatial assays, `uns['spatial']['is_single']` being `False` only means several libraries and does not make the data non-primary (see [`is_primary_data`](#is_primary_data))
  * The CELLxGENE rule that `tissue_hires_scalef` is the value from `scalefactors_json.json` applies to Visium spot-based assays only
  * For other spatial assays, `uns['spatial'][library_id]` MAY be an empty `dict` (its keys are all OPTIONAL), an exception to the rule that a `uns` value MUST NOT have a size of zero
  * Added cell segmentation polygons in `uns['spatial'][library_id]['segmentation']` (GeoArrow offsets layout with interleaved coordinates, offsets as half-open index ranges, each ring closed with at least 4 vertices), linked to observations by `obs['segment_id']`; additional keys MAY be present in a compartment dictionary and in its `metadata`
  * Specified the column order of `obsm['spatial']` (x, then y)
* perturb schema (['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md)):
  * Added a Scope: the perturb schema applies to datasets in which any observation received a CRISPR perturbation with a Cas9-type guide. `obs['genetic_perturbation_id']` and `uns['genetic_perturbations']` are both REQUIRED for such datasets and MUST NOT be present otherwise. Datasets with only other genetic perturbations (Cas12a, RNAi, ORF) are out of scope, do not use these fields, and do not list `"genetic"` in `perturbation_types`
  * Allowed any organism, with `derived_genomic_regions` and `derived_features` computed against the Ensembl release and assembly of the dataset, and made them OPTIONAL
  * `derived_genomic_regions` use 1-based, fully closed coordinates (e.g. `"1:12345-12364(+)"`), with the Ensembl sequence name verbatim as sequence identifier (only a `"chr"` prefix carried by the Ensembl name may be removed) and END at most the length of that sequence; the protospacer adjacent motif is matched immediately 3' of the protospacer in the target DNA
  * If every perturbation referenced by an observation has the role `"control"`, `genetic_perturbation_strategy` MUST be `"control"` (`perturbation_types` still contains `"genetic"`)
  * `genetic_perturbation_strategy` is categorical (CELLxGENE: `str`)
  * Added `intended_features` from the final CELLxGENE schema v7.1.0, RECOMMENDED for targeting perturbations (CELLxGENE: curators MAY annotate)
* multiome schema (['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md)):
  * Every core `uns` key, required or optional (e.g. `default_embedding`, `citation`, `batch_condition`, `analysis_pipeline`), MUST be in the global `uns` and MUST NOT be in `mod[...].uns`, except `X_approximate_distribution`, which describes the `X` of one modality and MUST be in `mod[...].uns` of that modality, and `{column}_colors`, which MUST be in the `uns` of the object that holds the column (global or modality)
* analysis_json schema (['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md)), specific to scFAIR:
  * A Docker image or a conda environment (`conda_env_url` or `conda_env_file`) SHOULD be provided; both MAY be provided
  * `docker_image_name` has the format `[<registry>/]<repository>/<image>:<tag>`, with an optional registry host
  * Added the step categories `"Cell Segmentation"` and `"Neighborhood Graph"`, and a precedence rule for overlapping categories (the most specific category applies)
  * Normative "should" statements are now written SHOULD, and `pipeline_version` examples follow Semantic Versioning (e.g. `"5.0.0"`)

## Appendix B. Relevant ontologies

The *Release* column gives the reference release of each ontology, against which this schema version was written. Later releases MAY be used. Terms that are obsolete in the release used MUST NOT be used.

| Ontology | Prefix | Release | Download |
|:--|:--|:--|:--|
| [C. elegans Development Ontology] | WBls: |  [2025-08-12 WS298](https://github.com/obophenotype/c-elegans-development-ontology/releases/tag/v2025-08-12) | [wbls.owl](https://github.com/obophenotype/c-elegans-development-ontology/blob/v2025-08-12/wbls.owl) |
| [C. elegans Gross Anatomy Ontology] | WBbt: | [2025-08-18 WS298](https://github.com/obophenotype/c-elegans-gross-anatomy-ontology/releases/tag/v2025-08-18) | [wbbt.owl](https://github.com/obophenotype/c-elegans-gross-anatomy-ontology/blob/v2025-08-18/wbbt.owl) |
| [Cell Ontology] | CL: |  [2026-03-26](https://github.com/obophenotype/cell-ontology/releases/tag/v2026-03-26) | [cl.owl](https://github.com/obophenotype/cell-ontology/releases/download/v2026-03-26/cl.owl)|
| [Cellosaurus] | CVCL_ | 55.0 | [cellosaurus.obo ](https://ftp.expasy.org/databases/cellosaurus/cellosaurus.obo)_(Cellosaurus may replace this download with a newer release. Previous releases are <b>unavailable</b>. )_  |
| [Cephalopod Ontology] | CEPH: | [2016-01-12](https://github.com/obophenotype/cephalopod-ontology/releases/tag/v2016-01-12) _(OBO Foundry status: **inactive**)_ | [ceph.owl](http://purl.obolibrary.org/obo/ceph.owl) |
| [Chemical Entities of Biological Interest] | CHEBI: | [2026-05-01](https://ftp.ebi.ac.uk/pub/databases/chebi/ontology/) | [chebi-lite.owl](https://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl.gz) _(CHEBI may replace this download with a newer release. Previous releases are [available](https://ftp.ebi.ac.uk/pub/databases/chebi/archive/). )_ |
| [Ctenophore Ontology] | CTENO: | [2016-10-19](https://github.com/obophenotype/ctenophore-ontology/releases/tag/v2016-10-19) | [cteno.owl](http://purl.obolibrary.org/obo/cteno.owl) |
| [Drosophila Anatomy Ontology] | FBbt: | [2026-04-03](https://github.com/FlyBase/drosophila-anatomy-developmental-ontology/releases/tag/v2026-04-03)| [fbbt.owl](https://github.com/FlyBase/drosophila-anatomy-developmental-ontology/releases/download/v2026-04-03/fbbt.owl) |
| [Drosophila Development Ontology] | FBdv: | [2026-04-02](https://github.com/FlyBase/drosophila-developmental-ontology/releases/tag/v2026-04-02) | [fbdv.owl](https://github.com/FlyBase/drosophila-developmental-ontology/releases/download/v2026-04-02/fbdv.owl) |
| [Experimental Factor Ontology] | EFO: | [2026-05-18 EFO 3.90.0](https://github.com/EBISPOT/efo/releases/tag/v3.90.0) | [efo.owl](https://github.com/EBISPOT/efo/releases/download/v3.90.0/efo.owl) |
| [Human Ancestry Ontology] | AfPO:<br/>HANCESTRO: | [2025-10-14](https://github.com/EBISPOT/hancestro/releases/tag/v2025-10-14) | [hancestro.owl](https://github.com/EBISPOT/hancestro/blob/v2025-10-14/hancestro.owl) |
| [Human Developmental Stages] |  HsapDv: | [2025-01-23](https://github.com/obophenotype/developmental-stage-ontologies/releases/tag/v2025-01-23) | [hsapdv.owl](https://github.com/obophenotype/developmental-stage-ontologies/releases/download/v2025-01-23/hsapdv.owl) |
| [Hymenoptera Anatomy Ontology] | HAO: | [2023-06-01](https://github.com/hymao/hao/releases/tag/v2023-06-01) | [hao.owl](http://purl.obolibrary.org/obo/hao.owl) |
| [Mondo Disease Ontology] | MONDO: | [2026-05-05](https://github.com/monarch-initiative/mondo/releases/tag/v2026-05-05) | [mondo.owl](https://github.com/monarch-initiative/mondo/releases/download/v2026-05-05/mondo.owl) |
| [Mouse Developmental Stages]| MmusDv: | [2025-01-23](https://github.com/obophenotype/developmental-stage-ontologies/releases/tag/v2025-01-23) | [mmusdv.owl](https://github.com/obophenotype/developmental-stage-ontologies/releases/download/v2025-01-23/mmusdv.owl) |
| [NCBI organismal classification] |  NCBITaxon: | [2026-05-13](https://github.com/obophenotype/ncbitaxon/releases/tag/v2026-05-13) | [ncbitaxon.owl](https://github.com/obophenotype/ncbitaxon/releases/download/v2026-05-13/ncbitaxon.owl.gz) |
| [Phenotype And Trait Ontology] | PATO: | [2025-05-14](https://github.com/pato-ontology/pato/releases/tag/v2025-05-14) | [pato.owl](https://github.com/pato-ontology/pato/blob/v2025-05-14/pato.owl)  |
| [Plant Experimental Conditions Ontology] | PECO: | [2025-12-02](https://github.com/Planteome/plant-experimental-conditions-ontology/releases/tag/v2025-12-02) | [peco.owl](https://github.com/Planteome/plant-experimental-conditions-ontology/blob/v2025-12-02/peco.owl) |
| [Plant Ontology] | PO: | [2026-01-09](https://github.com/Planteome/plant-ontology/releases/tag/v2026-01-09) | [po.owl](https://github.com/Planteome/plant-ontology/blob/v2026-01-09/po.owl) |
| [Plant Stress Ontology] | PSO: | [2026-01-08](https://github.com/Planteome/plant-stress-ontology/releases/tag/v2026-01-08) | [pso.owl](https://github.com/Planteome/plant-stress-ontology/blob/v2026-01-08/pso.owl) |
| [Plant Trait Ontology] | TO: | [2026-01-14](https://github.com/Planteome/plant-trait-ontology/releases/tag/v2026-01-14) | [to.owl](https://github.com/Planteome/plant-trait-ontology/blob/v2026-01-14/to.owl) |
| [Porifera Ontology] | PORO: | [2016-10-06](https://github.com/obophenotype/porifera-ontology/releases/tag/v2016-10-06) | [poro.owl](http://purl.obolibrary.org/obo/poro.owl) |
| [Uberon multi-species anatomy ontology] |  UBERON: | [2026-04-01](https://github.com/obophenotype/uberon/releases/tag/v2026-04-01) | [uberon.owl](https://github.com/obophenotype/uberon/releases/download/v2026-04-01/uberon.owl) |
| [Uberon composite metazoan ontology] | UBERON:, CL:, and taxon-specific prefixes from imported ontologies | [2026-04-01](https://github.com/obophenotype/uberon/releases/tag/v2026-04-01) | [composite-metazoan.owl](https://github.com/obophenotype/uberon/releases/download/v2026-04-01/composite-metazoan.owl) |
| [Uberon collected metazoan ontology] | UBERON:, CL:, and taxon-specific prefixes from imported ontologies | [2026-04-01](https://github.com/obophenotype/uberon/releases/tag/v2026-04-01) | [collected-metazoan.owl](https://github.com/obophenotype/uberon/releases/download/v2026-04-01/collected-metazoan.owl) |
| [UniProt Knowledgebase] | uniprot: | the current release, Swiss-Prot and TrEMBL (accessions are looked up at [rest.uniprot.org](https://rest.uniprot.org/)) | [current release](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/) _(Previous releases are [available](https://ftp.uniprot.org/pub/databases/uniprot/previous_major_releases/).)_ | 
| [Xenopus Anatomy Ontology] | XAO: | [2024-09-03](https://github.com/xenopus-anatomy/xao/releases/tag/v2024-09-03) | [xenopus_anatomy.owl](https://github.com/xenopus-anatomy/xao/blob/v2024-09-03/xenopus_anatomy.owl) |
| [Zebrafish Anatomy Ontology] | ZFA:<br/>ZFS: | [2026-03-31](https://github.com/ZFIN/zebrafish-anatomical-ontology/releases/tag/v2026-03-31) | [zfa.owl](https://github.com/ZFIN/zebrafish-anatomical-ontology/blob/v2026-03-31/zfa.owl) |

[C. elegans Development Ontology]: https://obofoundry.org/ontology/wbls.html

[C. elegans Gross Anatomy Ontology]: https://obofoundry.org/ontology/wbbt.html

[Cell Ontology]: https://obofoundry.org/ontology/cl.html

[Cellosaurus]: https://www.cellosaurus.org/description.html

[Chemical Entities of Biological Interest]: https://www.ebi.ac.uk/chebi/

[Drosophila Anatomy Ontology]: https://obofoundry.org/ontology/fbbt.html

[Drosophila Development Ontology]: https://obofoundry.org/ontology/fbdv.html

[Experimental Factor Ontology]: https://www.ebi.ac.uk/efo

[Human Ancestry Ontology]: https://www.obofoundry.org/ontology/hancestro.html

[Human Developmental Stages]: https://obofoundry.org/ontology/hsapdv.html

[Mondo Disease Ontology]: https://obofoundry.org/ontology/mondo.html

[Mouse Developmental Stages]: https://obofoundry.org/ontology/mmusdv.html

[NCBI organismal classification]: https://obofoundry.org/ontology/ncbitaxon.html

[Phenotype And Trait Ontology]: https://www.obofoundry.org/ontology/pato.html

[Uberon multi-species anatomy ontology]: https://www.obofoundry.org/ontology/uberon.html

[Uberon collected metazoan ontology]: https://obophenotype.github.io/uberon/combined_multispecies/#collected-ontologies

[Uberon composite metazoan ontology]: https://obophenotype.github.io/uberon/combined_multispecies/#composite-ontologies

[UniProt Knowledgebase]: https://uniprot.org

[Zebrafish Anatomy Ontology]: https://obofoundry.org/ontology/zfa.html

[Xenopus Anatomy Ontology]: https://obofoundry.org/ontology/xao.html

[Cephalopod Ontology]: https://obofoundry.org/ontology/ceph.html

[Ctenophore Ontology]: https://obofoundry.org/ontology/cteno.html

[Hymenoptera Anatomy Ontology]: https://obofoundry.org/ontology/hao.html

[Plant Experimental Conditions Ontology]: https://obofoundry.org/ontology/peco.html

[Plant Ontology]: https://obofoundry.org/ontology/po.html

[Plant Stress Ontology]: https://obofoundry.org/ontology/pso.html

[Plant Trait Ontology]: https://obofoundry.org/ontology/to.html

[Porifera Ontology]: https://obofoundry.org/ontology/poro.html

### B.1 Taxon-neutral core and clade-specific ontologies

The ontologies above fall into two layers.

A **taxon-neutral core** applies to every organism for which it provides an adequate description: [Uberon](https://obophenotype.github.io/uberon/) for anatomical entities and life cycle stages, the [Cell Ontology](https://obophenotype.github.io/cell-ontology/) for cell types, MONDO and PATO for disease and normal/healthy, EFO, CHEBI and UniProt for experimental conditions (EFO also for assays), NCBITaxon for organisms and Cellosaurus for cell lines. Uberon, CL and MONDO cover Metazoa only. A taxon-neutral term SHOULD be preferred wherever it is adequate, because it maximises cross-species comparability and searchability.

A set of **clade-specific ontologies** MUST be used where one provides a more precise term than the core for the taxon under study, or where the core does not cover the clade at all. The latter is the case for <a href="https://www.ebi.ac.uk/ols4/ontologies/ncbitaxon/classes?obo_id=NCBITaxon%3A33090"><code>NCBITaxon:33090</code></a> for <i>Viridiplantae</i>, which is outside the scope of both Uberon and CL.

Most metazoan clade-specific ontologies are merged into `collected-metazoan`, the single Uberon product used for validation. Uberon builds it from Uberon and CL plus `collected-vertebrate` (which includes `EHDAA2`, `EMAPA`, `MA`, the Allen brain atlases, `HsapDv`, `MmusDv`, `ZFA` and `XAO`), `collected-drosophila` (`FBbt`, `FBdv`), `collected-worm` (`WBbt`, `WBls`), Uberon's species-specific life-stage ontologies (e.g. `RnorDv`, `GgalDv`, `SscrDv`, `BtauDv`), `CEPH`, `CTENO` and `PORO`. Ontologies marked **standalone** below, including `ZFS:`, are in no Uberon product at all: their terms MUST be validated against the root in the *Validation root* column, with descendants computed in the ontology itself.

Terms from a clade-specific ontology MUST NOT be used for an organism outside the clade that ontology covers. For each field, the allowed prefixes are those of the taxon-neutral core rows and of the rows of the organism's clade that list this field; other ontologies merged into `collected-metazoan` (e.g. `GO:`, `NCBITaxon:`, `COB:`, the Allen brain atlases, `EMAPA:`, `MA:`, `EHDAA2:`) MUST NOT be used for tissue, cell type or development stage. Each row applies to the taxon in the `organism_ontology_term_id` column and to its descendants, unless a field definition restricts a rule to the taxon itself (e.g. `self_reported_ethnicity_ontology_term_id` for `NCBITaxon:9606`). For an organism in a clade not listed below, a taxon-neutral term MUST be used, and an addition to this table MAY be requested from the schema maintainers.

| Scope | Clade / organism | `organism_ontology_term_id` | Prefix | Applies to | Validation root | In Uberon metazoan product |
|:--|:--|:--|:--|:--|:--|:--|
| Taxon-neutral core | Metazoa | `NCBITaxon:33208` | `UBERON:` | `tissue_ontology_term_id`, `development_stage_ontology_term_id` | `UBERON:0001062`, `UBERON:0000105` | core |
| Taxon-neutral core | Metazoa | `NCBITaxon:33208` | `CL:` | `cell_type_ontology_term_id` | `CL:0000000` | core |
| Taxon-neutral core | Metazoa | `NCBITaxon:33208` | `MONDO:` | `disease_ontology_term_id` | `MONDO:0000001`, `MONDO:0021178` | n/a |
| Taxon-neutral core | *any* | — | `PATO:` | `disease_ontology_term_id`, `sex_ontology_term_id` | `PATO:0000461` (disease); see field (sex) | n/a |
| Taxon-neutral core | *any* | — | `EFO:` | `assay_ontology_term_id`, `experimental_condition_ontology_term_id`; suggested for `strain_or_genetic_background_term_id` | `EFO:0002772`, `EFO:0010183`, `EFO:0920105` (assay); see field (experimental condition) | n/a |
| Taxon-neutral core | *any* | — | `CHEBI:` | `experimental_condition_ontology_term_id` | `CHEBI:24431` (see field) | n/a |
| Taxon-neutral core | *any* | — | `uniprot:`, `anti-uniprot:` (UniProt) | `experimental_condition_ontology_term_id` (protein perturbations) | a UniProtKB accession (see field) | n/a |
| Taxon-neutral core | *any* | — | `CVCL_` (Cellosaurus) | `tissue_ontology_term_id` when `tissue_type` is `"cell line"` | any Cellosaurus accession | n/a |
| Taxon-neutral core | *any* | — | `NCBITaxon:` | `organism_ontology_term_id`, `feature_reference` | `NCBITaxon:33208` or `NCBITaxon:33090`, or a descendant (organism); see field (`feature_reference`) | n/a |
| Metazoa | *Homo sapiens* | `NCBITaxon:9606` | `HsapDv:` | development stage | `HsapDv:0000000` | yes |
| Metazoa | *Homo sapiens* | `NCBITaxon:9606` | `HANCESTRO:`, `AfPO:` | `self_reported_ethnicity_ontology_term_id` (human only) | `HANCESTRO:0601`, `HANCESTRO:0602` | n/a |
| Metazoa | *Mus musculus* | `NCBITaxon:10090` |  `MmusDv:` | development stage | `MmusDv:0000000` | yes |
| Metazoa | *Danio rerio* | `NCBITaxon:7955` | `ZFA:` | tissue, cell type | `UBERON:0001062`, `CL:0000000` | yes |
| Metazoa | *Danio rerio* | `NCBITaxon:7955` | `ZFS:` | development stage | `ZFS:0100000` (excluding `ZFS:0000000`) | **standalone** |
| Metazoa | *Xenopus* | `NCBITaxon:8353` | `XAO:` | tissue, cell type, development stage | `UBERON:0001062`, `CL:0000000`, `UBERON:0000105` | yes |
| Metazoa | *Diptera* (true flies) | `NCBITaxon:7147` | `FBbt:` | tissue, cell type | `UBERON:0001062`, `CL:0000000` | yes |
| Metazoa | *Diptera* (true flies) | `NCBITaxon:7147` | `FBdv:` | development stage | `FBdv:00007014`, `FBdv:00005259` (excluding `FBdv:00007012`), `FBdv:00007011`, `FBdv:00007022`, `FBdv:00007023` | yes |
| Metazoa | *Caenorhabditis elegans* | `NCBITaxon:6239` | `WBbt:` | tissue, cell type | `UBERON:0001062`, `CL:0000000` | yes |
| Metazoa | *Nematoda* (roundworms), *Platyhelminthes* (flatworms) | `NCBITaxon:6231`, `NCBITaxon:6157` | `WBls:` | life stage | `WBls:0000075` | yes |
| Metazoa | *Cephalopoda* | `NCBITaxon:6605` | `CEPH:` | tissue, cell type, development stage | `UBERON:0001062`, `CL:0000000`, `UBERON:0000105` | yes |
| Metazoa | *Ctenophora* (comb jellies) | `NCBITaxon:10197` | `CTENO:` | tissue, cell type, development stage | `UBERON:0001062`, `CL:0000000`, `UBERON:0000105` | yes |
| Metazoa | *Porifera* (sponges) | `NCBITaxon:6040` | `PORO:` | tissue, cell type, development stage | `UBERON:0001062`, `CL:0000000`, `UBERON:0000105` | yes |
| Metazoa | *Anolis carolinensis* | `NCBITaxon:28377` | `AcarDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Bos taurus* | `NCBITaxon:9913` | `BtauDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Canis lupus familiaris* | `NCBITaxon:9615` | `CfamDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Capra hircus* | `NCBITaxon:9925` | `ChirDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Cavia porcellus* | `NCBITaxon:10141` | `CporDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Drosophila pseudoobscura* | `NCBITaxon:7237` | `DpseDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Drosophila simulans* | `NCBITaxon:7240` | `DsimDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Equus caballus* | `NCBITaxon:9796` | `EcabDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Felis catus* | `NCBITaxon:9685` | `FcatDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Gallus gallus* | `NCBITaxon:9031` | `GgalDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Gorilla gorilla* | `NCBITaxon:9593` | `GgorDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Monodelphis domestica* | `NCBITaxon:13616` | `MdomDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Macaca mulatta* | `NCBITaxon:9544` | `MmulDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Ornithorhynchus anatinus* | `NCBITaxon:9258` | `OanaDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Ovis aries* | `NCBITaxon:9940` | `OariDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Oryctolagus cuniculus* | `NCBITaxon:9986` | `OcunDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Pan paniscus* | `NCBITaxon:9597` | `PpanDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Pan troglodytes* | `NCBITaxon:9598` | `PtroDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Rattus norvegicus* | `NCBITaxon:10116` | `RnorDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Sus scrofa* | `NCBITaxon:9823` | `SscrDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Salmo salar* | `NCBITaxon:8030` | `SsalDv:` | development stage | `UBERON:0000105` | yes |
| Metazoa | *Hymenoptera* | `NCBITaxon:7399` | `HAO:` | tissue | `HAO:0000000` | **standalone** (rooted in CARO) |
| Viridiplantae | *Viridiplantae* | `NCBITaxon:33090` | `PO:` | tissue, cell type, development stage | `PO:0025131`, `PO:0009002`, `PO:0009012` | **standalone** |
| Viridiplantae | *Viridiplantae* | `NCBITaxon:33090` | `TO:` | plant trait (author-defined `obs` column, not validated) | `TO:0000387` | **standalone** |
| Viridiplantae | *Viridiplantae* | `NCBITaxon:33090` | `PECO:` | experimental condition | `PECO:0001001` | **standalone** |
| Viridiplantae | *Viridiplantae* | `NCBITaxon:33090` | `PSO:` | disease | `PSO:0000001` | **standalone** |

A taxon-specific development stage root (`HsapDv:`, `MmusDv:`, `ZFS:`, `FBdv:`, `WBls:`) is an alternative to `UBERON:0000105`, not a replacement: see [`development_stage_ontology_term_id`](#development_stage_ontology_term_id).

**Roots of the species stage ontologies.** `collected-metazoan` defines the root of each species stage ontology as `UBERON:0000105` *life cycle stage* restricted to that taxon (a logical definition with the genus `UBERON:0000105`). Such a term is the root itself, not one of its descendants, and MUST NOT be used as a `development_stage_ontology_term_id`: `AcarDv:0000000`, `BtauDv:0000000`, `CfamDv:0000000`, `ChirDv:0000000`, `CporDv:0000000`, `DpseDv:0000000`, `DsimDv:0000000`, `EcabDv:0000000`, `FBdv:00007012`, `FcatDv:0000000`, `GgalDv:0000000`, `GgorDv:0000000`, `HsapDv:0000000`, `MdomDv:0000000`, `MmulDv:0000000`, `MmusDv:0000000`, `OanaDv:0000000`, `OariDv:0000000`, `OcunDv:0000000`, `PpanDv:0000000`, `PtroDv:0000000`, `RnorDv:0000000`, `SsalDv:0000000`, `SscrDv:0000000`, `WBls:0000002` and `XAO:1000000`. Their descendants remain valid.

**Diptera.** `FBbt:` and `FBdv:` are developed by FlyBase for *Drosophila melanogaster* (`NCBITaxon:7227`), but MAY be used for `NCBITaxon:7147` for *Diptera* or any of its descendants (e.g. *Aedes aegypti*, *Anopheles gambiae*). For these species they act as a proxy, given how well dipteran anatomy and developmental stages are conserved. For a dipteran other than *Drosophila*, a `FBbt:` or `FBdv:` term SHOULD only be used if the structure, cell type or stage it describes exists in the species under study. Otherwise, the closest taxon-neutral `UBERON:` or `CL:` term SHOULD be used.

**Nematoda and Platyhelminthes.** `WBls:` is developed by WormBase for *Caenorhabditis elegans* (`NCBITaxon:6239`), but it also holds the life stages of other nematodes and of flatworms (e.g. *Brugia*, *Onchocerca*, *Strongyloides*, *Schistosoma*, cestodes). It MAY be used for `NCBITaxon:6231` for *Nematoda* and `NCBITaxon:6157` for *Platyhelminthes*, or any of their descendants. A `WBls:` term SHOULD only be used if the stage it describes exists in the species under study (e.g. not a *Brugia* stage for *Schistosoma mansoni*); otherwise the closest taxon-neutral `UBERON:` term SHOULD be used. `WBbt:` remains restricted to *Caenorhabditis elegans*.

