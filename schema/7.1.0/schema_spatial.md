# Schema

Maintainer: vincent.gardeux@epfl.ch

Document Status: _Drafting_

Version: 7.1.0+scfair1.0

Current schema: **spatial**

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED" "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14), [RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt), and [RFC8174](https://www.rfc-editor.org/rfc/rfc8174.txt) when, and only when, they appear in all capitals, as shown here. "STRONGLY RECOMMENDED" is to be interpreted as a stronger form of "RECOMMENDED" (i.e. "SHOULD"): it is not enforced by validation, but deviations require a strong justification.

## Schema split

The scFAIR schema is split into multiple parts, to differentiate the metadata specific to certain modalities:
- The **core** schema ['schema.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) is the main schema for all types of single-cell data (scRNA-seq, scATAC-seq, multiome, perturbation, spatial, ...). It describes the core metadata shared by all modalities.
- The **analysis_json** schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) describes the analysis pipeline, including software and versioning (cellranger, seurat, scanpy, ...), methods and parameters (umap, louvain, ...), and Docker/conda environments.
- This **spatial** schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md) describes the additional metadata that are specific to spatial datasets (Visium, bead-based, imaging-based, ...), including the AnnData-Zarr format and cell segmentation.
- The **perturb** schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md) describes the additional metadata that are specific to perturbation datasets (CRISPR screens, perturb-seq, ...).
- The **atac** schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md) describes the additional and modified metadata that are specific to scATAC-seq datasets, including the REQUIRED fragments file.
- The **multiome** schema ['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) describes how paired RNA + ATAC datasets are stored in the `.h5mu` (MuData) format.

## Scope

This schema applies to datasets whose `assay_ontology_term_id` is a **spatial assay**, i.e. is, or is a descendant of, one of:
- <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008994"><code>"EFO:0008994"</code></a> for <i>spatial transcriptomics</i>
- <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920105"><code>"EFO:0920105"</code></a> for <i>spatial molecular profiling assay</i> (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920126"><code>"EFO:0920126"</code></a> for <i>Xenium</i>)
- <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0009918"><code>"EFO:0009918"</code></a> for <i>smFISH</i> (e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008992"><code>"EFO:0008992"</code></a> for <i>MERFISH</i>)

Three roots are needed because EFO does not group all spatial platforms under a single term. If any value of `assay_ontology_term_id` is a spatial assay, every value MUST be a spatial assay: a dataset MUST NOT mix spatial and non-spatial assays. Unless stated otherwise below, all the requirements of the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) apply.

This version covers transcriptomic spatial assays only. Mass-spectrometry and region-of-interest assays, e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920114"><code>"EFO:0920114"</code></a> for <i>MS-spatial</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920109"><code>"EFO:0920109"</code></a> for <i>GeoMx</i>, are out of scope.

For every spatial assay, the core [`suspension_type`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#suspension_type) MUST be `"na"`.

Spatial assays are divided into three families, which have different requirements:

| Family | Definition | Examples |
|:--|:--|:--|
| <b>Visium spot-based</b> | A descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010961"><code>"EFO:0010961"</code></a> for <i>Visium Spatial Gene Expression</i>, except <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920058"><code>"EFO:0920058"</code></a> for <i>Visium HD</i> and its descendants. | <i>Visium Spatial Gene Expression V1</i>, <i>Visium CytAssist</i> |
| <b>bead-based</b> | <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920001"><code>"EFO:0920001"</code></a> for <i>bead-based spatial transcriptomics</i> or one of its descendants. | <i>Slide-seqV2</i>, <i>Curio Seeker</i> |
| <b>other spatial assays</b> | Any other spatial assay. | <i>Visium HD</i> (<code>EFO:0920058</code>), <i>Xenium</i> (<code>EFO:0920126</code>), <i>MERFISH</i> (<code>EFO:0008992</code>), <i>CosMx</i> (<code>EFO:0022994</code>), <i>Stereo-seq</i> (<code>EFO:0920125</code>), <i>DBiT-seq</i> (<code>EFO:0920106</code>) |

The requirements for *Visium spot-based* and *bead-based* assays are inherited from the CZI CELLxGENE schema 7.1.0. The requirements for *other spatial assays* are specific to scFAIR.

For *Visium spot-based* assays, `assay_ontology_term_id` MUST be the slide-specific term, e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022857"><code>"EFO:0022857"</code></a> for <i>Visium Spatial Gene Expression V1</i>, <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022859"><code>"EFO:0022859"</code></a> for <i>Visium CytAssist Spatial Gene Expression, 6.5mm</i> or <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>"EFO:0022860"</code></a> for <i>Visium CytAssist Spatial Gene Expression, 11mm</i>. In particular, it MUST NOT be <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022858"><code>"EFO:0022858"</code></a> for <i>Visium CytAssist Spatial Gene Expression V2</i>, the parent of the two CytAssist slide terms, since the size of the matrix and the ranges of <code>array_col</code> and <code>array_row</code> depend on the slide.

## File formats

A spatial dataset MUST be stored either as an `.h5ad` file or as an **AnnData-Zarr** store. Both are encodings of the same [AnnData on-disk format](https://anndata.readthedocs.io/en/latest/fileformat-prose.html) (HDF5 and Zarr backends), so **the content MUST be the same in both cases**: every requirement of the scFAIR schema (core and sub-schemas) applies identically, and a dataset converted from one format to the other (e.g. with `anndata.read_h5ad(...).write_zarr(...)`) MUST remain valid.

An AnnData-Zarr store MUST meet the following requirements:
* It MUST be written by the AnnData library (e.g. `AnnData.write_zarr`), i.e. its root group MUST have the attribute `encoding-type` set to `"anndata"`.
* It MAY use the Zarr format version 2 or 3. Note that Zarr version 3 stores require anndata 0.12 or later to be read.
* Consolidated metadata is RECOMMENDED (default of `AnnData.write_zarr`).
* It MUST be distributed either as a directory with the `.zarr` extension, or as an uncompressed ZIP archive (`ZIP_STORED`) with the `.zarr.zip` extension whose root is the root of the Zarr store (readable with `zarr.storage.ZipStore`).

A [SpatialData](https://spatialdata.scverse.org/) Zarr store is a different container (its AnnData table is only one of its elements) and MUST NOT be submitted in place of an AnnData-Zarr store. It MAY be provided in addition to the scFAIR file.

## `X` (Matrix Layers)

The general requirements for matrix layers are described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x-matrix-layers). The following table describes the **assay-specific** requirements. If an entry in the table is empty, the schema does not have any other requirements on data in those layers beyond the ones listed in the core schema.

| Assay | "raw" required? | "raw" location | "normalized" required? | "normalized" location |
|-|-|-|-|-|
| Visium spot-based (e.g. V1, CytAssist) | REQUIRED. Values MUST be de-duplicated molecule counts. All non-zero values MUST be positive integers stored as `numpy.float32`.<br><br>If <code>uns['spatial']['is_single']</code> is <code>False</code> then each cell MUST contain at least one non-zero value.<br><br>If <code>uns['spatial']['is_single']</code> is <code>True</code> then the unfiltered feature-barcode matrix (<code>raw_feature_bc_matrix</code>) MUST be used. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/space-ranger-feature-barcode-matrices">Space Ranger Feature-Barcode Matrices</a>.<br><br>If <code>assay_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>"EFO:0022860"</code></a> for <i>Visium CytAssist Spatial Gene Expression, 11mm</i>, this matrix MUST contain 14336 rows; otherwise, this matrix MUST contain 4992 rows.<br><br>If the <code>obs['in_tissue']</code> value is <code>1</code>, then the cell MUST contain at least one non-zero value and any two cells MUST NOT contain identical values for all their features.<br><br>If any <code>obs['in_tissue']</code> values are <code>0</code>, then at least one cell corresponding to a <code>obs['in_tissue']</code> with a value of <code>0</code> MUST contain a non-zero value. | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |
| bead-based (e.g. Slide-seqV2) | REQUIRED. Same requirements as scRNA-seq (UMI) in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x-matrix-layers). | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |
| other spatial assays (e.g. Visium HD, Xenium, MERFISH) | REQUIRED. Values MUST be de-duplicated molecule (transcript) counts per observation, where an observation is a segmented cell, a bin or a spot. Each observation MUST contain at least one non-zero value. All non-zero values MUST be positive integers stored as `numpy.float32`. | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |

For *other spatial assays*, features that are not genes, such as negative control probes, negative control codewords or unassigned/blank codewords of targeted panels, MUST NOT be included in `X`, `raw.X` or `var`. Their counts MAY be summarised per observation in `obs` (e.g. `obs['control_probe_counts']`).

## `obs` (Cell Metadata)

`obs` is a [`pandas.DataFrame`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).

**In addition** to the metadata described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obs-cell-metadata), curators MUST annotate the following columns in the `obs` dataframe:

### array_col

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>array_col</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the value of the column coordinate for the corresponding spot from the <code>array_col</code> field in <code>tissue_positions_list.csv</code> or <code>tissue_positions.csv</code>. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>.<br>
        <br>
          <table>
          <thead>
          <tr>
          <th>For Assay</th>
          <th>Value MUST be in<br>the range between</th>
          </tr>
          </thead>
          <tbody>
            <tr>
              <td><i>Visium Spatial Gene Expression V1</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022857"><code>EFO:0022857</code></a>]</td>
              <td><code>0</code> and <code>127</code></td>
           </tr>
            <tr>
              <td><i>Visium CytAssist Spatial Gene Expression, 6.5mm</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022859"><code>EFO:0022859</code></a>]</td>
              <td><code>0</code> and <code>127</code></td>
           </tr>
            <tr>
              <td><i>Visium CytAssist Spatial Gene Expression, 11mm</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>EFO:0022860</code></a>]</td>
              <td><code>0</code> and <code>223</code></td>
           </tr>
          </tbody></table>
        </td>
    </tr>
</tbody></table>
<br>

### array_row

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>array_row</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the value of the row coordinate for the corresponding spot from the <code>array_row</code> field in <code>tissue_positions_list.csv</code> or <code>tissue_positions.csv</code>. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>.<br>
        <br>
          <table>
          <thead>
          <tr>
          <th>For Assay</th>
          <th>Value MUST be in<br>the range between</th>
          </tr>
          </thead>
          <tbody>
            <tr>
              <td><i>Visium Spatial Gene Expression V1</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022857"><code>EFO:0022857</code></a>]</td>
              <td><code>0</code> and <code>77</code></td>
           </tr>
            <tr>
              <td><i>Visium CytAssist Spatial Gene Expression, 6.5mm</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022859"><code>EFO:0022859</code></a>]</td>
              <td><code>0</code> and <code>77</code></td>
           </tr>
            <tr>
              <td><i>Visium CytAssist Spatial Gene Expression, 11mm</i> [<a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>EFO:0022860</code></a>]</td>
              <td><code>0</code> and <code>127</code></td>
           </tr>
          </tbody></table>
        </td>
    </tr>
</tbody></table>
<br>

### in_tissue

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>in_tissue</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the value for the corresponding spot from the <code>in_tissue</code> field in <code>tissue_positions_list.csv</code> or <code>tissue_positions.csv</code> which is either <code>0</code> if the spot falls outside tissue or <code>1</code> if the spot falls inside tissue. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>.
        </td>
    </tr>
</tbody></table>
<br>

### spatial_library_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>spatial_library_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>; otherwise, this key MAY be present only if <a href="#spatiallibrary_id"><code>uns['spatial'][<i>library_id</i>]</code></a> is present, and MUST NOT be present otherwise.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the <i>library_id</i> of the tissue section (or capture area, field of view group, slide region...) the observation was measured in. Each value MUST be a <i>library_id</i> key of <a href="#spatiallibrary_id"><code>uns['spatial'][<i>library_id</i>]</code></a>.
        </td>
    </tr>
</tbody></table>
<br>

### segment_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>segment_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if at least one <a href="#spatiallibrary_idsegmentation"><code>uns['spatial'][<i>library_id</i>]['segmentation']</code></a> is present; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST link the observation to its segmentation polygon(s). It MUST be either <code>"na"</code> if the observation has no polygon (e.g. a bin of a binned output), or a value of <code>uns['spatial'][<i>library_id</i>]['segmentation'][<i>compartment</i>]['segment_id']</code>, where <i>library_id</i> is the value of <code>obs['spatial_library_id']</code> for this observation. The same identifier is used for all the compartments of a cell (e.g. a cell and its nucleus share the same <code>segment_id</code>).<br/><br/>
        Within a <i>library_id</i>, two observations MUST NOT have the same value, except <code>"na"</code>.<br/><br/>
        It is RECOMMENDED to keep the identifiers produced by the segmentation software or vendor pipeline (e.g. the Xenium <code>cell_id</code>, the MERSCOPE <code>EntityID</code>, or the CosMx <code>fov</code> and <code>cell_ID</code> pair, such as <code>"12_345"</code>).
        </td>
    </tr>
</tbody></table>
<br>

## `obsm` (Embeddings)

The value for each `str` key MUST be a `numpy.ndarray` of shape `(n_obs, m)`, where `n_obs` is the number of rows in `X` and `m >= 2`.

**In addition** to the metadata described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obsm-embeddings), curators MUST annotate the following key in `obsm`:

### spatial

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>spatial</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if:
        <ul>
          <li><code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> or a <i>bead-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>, or</li>
          <li><code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>.</li>
        </ul>
        OPTIONAL if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> or a <i>bead-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>False</code>.<br/><br/>
        Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>numpy.ndarray</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>The array MUST meet the following requirements:<br/><br/>
          <ul>
          <li>MUST have the same number of rows as <code>X</code> and MUST include at least two columns</li>
          <li>The first column MUST be the <i>x</i> coordinate (horizontal axis, increasing from left to right on the image) and the second column the <i>y</i> coordinate (vertical axis, increasing from top to bottom). A third column MAY be present for the <i>z</i> coordinate.</li>
          <li>MUST be a <a href="https://numpy.org/doc/stable/reference/generated/numpy.dtype.kind.html"><code>numpy.dtype.kind</code></a> of <code>"f"</code>, <code>"i"</code>, or <code>"u"</code></li>
          <li>MUST NOT contain any <a href="https://numpy.org/devdocs/reference/constants.html#numpy.inf">positive infinity (<code>numpy.inf</code>)</a> or negative infinity (<code>-numpy.inf</code>) values</li>
          <li>MUST NOT contain <a href="https://numpy.org/devdocs/reference/constants.html#numpy.nan">Not a Number (<code>numpy.nan</code>)</a> values</li>
          </ul><br/>
          If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>, the array MUST be created from the <code>pxl_col_in_fullres</code> (first column) and <code>pxl_row_in_fullres</code> (second column) fields of <code>tissue_positions_list.csv</code> or <code>tissue_positions.csv</code> (this is the convention of <code>scanpy</code> and <code>squidpy</code>). See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>.<br/><br/>
          If <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>, the coordinates MUST be expressed in the unit declared in <a href="#spatialcoordinate_unit"><code>uns['spatial']['coordinate_unit']</code></a>, and each observation MUST be positioned at the centroid of its segmented cell, bin or spot. Coordinates of observations from different <i>library_id</i> MAY overlap, since each library has its own coordinate system.
        </td>
    </tr>
</tbody></table>
<br/>

## `uns` (Dataset Metadata)

`uns` is an ordered dictionary with a `str` key. The data stored as a value for a key in `uns` MUST be `True`, `False`, `None`, or its size MUST NOT be zero.

**In addition** to the metadata described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#uns-dataset-metadata), curators MUST annotate the following keys and values in `uns`:

### spatial

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>spatial</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a spatial assay (see <a href="#scope">Scope</a>); otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>The requirements for the key-value pairs are documented in the following sections:
          <ul>
          <li>spatial['is_single']</li>
          <li>spatial['coordinate_unit'] (<i>other spatial assays</i> only)</li>
          <li>spatial[<i>library_id</i>]</li>
          <li>spatial[<i>library_id</i>]['images']</li>
          <li>spatial[<i>library_id</i>]['images']['fullres']</li>
          <li>spatial[<i>library_id</i>]['images']['hires']</li>
          <li>spatial[<i>library_id</i>]['scalefactors']</li>
          <li>spatial[<i>library_id</i>]['scalefactors']['spot_diameter_fullres']</li>
          <li>spatial[<i>library_id</i>]['scalefactors']['tissue_hires_scalef']</li>
          <li>spatial[<i>library_id</i>]['scalefactors']['microns_per_pixel'] (<i>other spatial assays</i> only)</li>
          <li>spatial[<i>library_id</i>]['segmentation'] (<i>other spatial assays</i> only)</li>
         </ul><br/>If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> or a <i>bead-based</i> assay, additional key-value pairs MUST NOT be present.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial['is_single']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>is_single</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>uns['spatial']</code> is present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>bool</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be <code>True</code>:
        <ul>
        <li>if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and the dataset represents one Space Ranger output for a single tissue section</li>
        <li>if <code>assay_ontology_term_id</code> is a <i>bead-based</i> assay and the dataset represents the output for a single array on a puck</li>
        <li>if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and the dataset contains exactly one <i>library_id</i></li>
        </ul>
        Otherwise, this MUST be <code>False</code>.<br/><br/>
        For <i>other spatial assays</i>, <code>False</code> only means that the dataset contains several libraries; it does not make the data non-primary (see <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#is_primary_data"><code>is_primary_data</code></a>).
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial['coordinate_unit']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>coordinate_unit</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the unit of the coordinates in <code>obsm['spatial']</code> and in all <code>uns['spatial'][<i>library_id</i>]['segmentation']</code> polygons. It MUST be either <code>"micrometer"</code> (STRONGLY RECOMMENDED, e.g. Xenium, MERSCOPE) or <code>"pixel"</code> (e.g. Visium HD full-resolution image pixels, CosMx global pixels).
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]

<table><tbody>
    <tr>
      <th>Key</th>
      <td>Identifier for the library (tissue section, capture area, ...). It MUST NOT be <code>"is_single"</code> or <code>"coordinate_unit"</code>.</td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if:
        <ul>
          <li><code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>, or</li>
          <li><code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>.</li>
        </ul>
        Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay, there MUST be only one <code><i>library_id</i></code>.<br/><br/>
        If <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>, there MUST be one <code><i>library_id</i></code> per value of <code>obs['spatial_library_id']</code>, and no other. Since <code>images</code>, <code>scalefactors</code> and <code>segmentation</code> are all OPTIONAL for these assays, the <code>dict</code> MAY be empty: this is an exception to the rule that a value stored in <code>uns</code> MUST NOT have a size of zero.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['images']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>images</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>.<br/><br/>
      OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>.<br/><br/>
      Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>If <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>, the keys MUST be <code>"hires"</code> and/or <code>"fullres"</code>, with the requirements below. Large images (e.g. full-resolution morphology or DAPI images of imaging-based assays) SHOULD NOT be embedded; they MAY be distributed as separate OME-TIFF or OME-Zarr files.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['images']['fullres']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>fullres</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL if <code>uns['spatial'][<i>library_id</i>]['images']</code> is present; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>numpy.ndarray</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The full resolution image MUST be converted to a <code>numpy.ndarray</code> with the following requirements:<br/><br/>
          <ul>
          <li>The length of <code>numpy.ndarray.shape</code> MUST be <code>3</code></li>
          <li>The <code>numpy.ndarray.dtype</code> MUST be <code>numpy.uint8</code></li>
          <li>The <code>numpy.ndarray.shape[2]</code> MUST be either <code>3</code> (RGB color model for example) or <code>4</code> (RGBA color model for example)</li>
          </ul>
          If <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>, the pixel coordinates of this image MUST be <code>obsm['spatial'] / scalefactors['microns_per_pixel']</code> if <code>uns['spatial']['coordinate_unit']</code> is <code>"micrometer"</code>, or identical to <code>obsm['spatial']</code> if it is <code>"pixel"</code>.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['images']['hires']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>hires</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>.<br/><br/>
      OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and <code>uns['spatial'][<i>library_id</i>]['images']</code> is present.<br/><br/>
      Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>numpy.ndarray</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The high resolution image (<code>tissue_hires_image.png</code> for Visium and Visium HD) MUST be converted to a <code>numpy.ndarray</code> with the following requirements:<br/><br/>
          <ul>
          <li>The length of <code>numpy.ndarray.shape</code> MUST be <code>3</code></li>
          <li>The <code>numpy.ndarray.dtype</code> MUST be <code>numpy.uint8</code></li>
          <li>If <code>assay_ontology_term_id</code> is <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0022860"><code>"EFO:0022860"</code></a> for <i>Visium CytAssist Spatial Gene Expression, 11mm</i>, the largest dimension in <code>numpy.ndarray.shape[:2]</code> MUST be <code>4000</code> pixels; if it is any other <i>Visium spot-based</i> assay, the largest dimension in <code>numpy.ndarray.shape[:2]</code> MUST be <code>2000</code> pixels. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>. For <i>other spatial assays</i>, the largest dimension SHOULD NOT exceed <code>6000</code> pixels.</li>
          <li>The <code>numpy.ndarray.shape[2]</code> MUST be either <code>3</code> (RGB color model for example) or <code>4</code> (RGBA color model for example)</li>
          </ul>
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['scalefactors']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>scalefactors</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if:
        <ul>
          <li><code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>, or</li>
          <li><code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and either <code>uns['spatial']['coordinate_unit']</code> is <code>"pixel"</code> or <code>uns['spatial'][<i>library_id</i>]['images']</code> is present.</li>
        </ul>
        OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>.<br/><br/>
        Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The keys follow the <code>scalefactors_json.json</code> output of Space Ranger, also used by <code>scanpy</code> and <code>squidpy</code>.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['scalefactors']['spot_diameter_fullres']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>spot_diameter_fullres</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay and <code>uns['spatial']['is_single']</code> is <code>True</code>.<br/><br/>
      OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and <code>uns['spatial'][<i>library_id</i>]['scalefactors']</code> is present.<br/><br/>
      Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>float</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the value of the <code>spot_diameter_fullres</code> field from <code>scalefactors_json.json</code>. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>. For binned outputs of <i>other spatial assays</i> (e.g. Visium HD), it is the bin size, in full-resolution pixels.</td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['scalefactors']['tissue_hires_scalef']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>tissue_hires_scalef</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>uns['spatial'][<i>library_id</i>]['images']['hires']</code> is present; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>float</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If <code>assay_ontology_term_id</code> is a <i>Visium spot-based</i> assay, this MUST be the value of the <code>tissue_hires_scalef</code> field from <code>scalefactors_json.json</code>. See <a href="https://www.10xgenomics.com/support/software/space-ranger/analysis/outputs/spatial-outputs">Space Ranger Spatial Outputs</a>.<br/><br/>
          For <i>other spatial assays</i>, this MUST be the factor that converts the coordinates of <code>obsm['spatial']</code> to pixel coordinates of the <code>hires</code> image (i.e. <code>hires_pixel = obsm['spatial'] * tissue_hires_scalef</code>).
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['scalefactors']['microns_per_pixel']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>microns_per_pixel</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and either <code>uns['spatial']['coordinate_unit']</code> is <code>"pixel"</code> or <code>uns['spatial'][<i>library_id</i>]['images']['fullres']</code> is present.<br/><br/>
      OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i> and <code>uns['spatial'][<i>library_id</i>]['scalefactors']</code> is present.<br/><br/>
      Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>float</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the physical size, in micrometers, of one pixel of the full-resolution image of this library (e.g. the <code>microns_per_pixel</code> field of the Visium HD <code>scalefactors_json.json</code>, or <code>0.2125</code> for Xenium morphology images). The value MUST be greater than <code>0</code>.
        </td>
    </tr>
</tbody></table>
<br/>

#### spatial[_library_id_]['segmentation']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>segmentation</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL if <code>assay_ontology_term_id</code> is one of the <i>other spatial assays</i>; otherwise, this key MUST NOT be present. It is STRONGLY RECOMMENDED when the observations are segmented cells.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The segmentation polygons of this library, as described in <a href="#cell-segmentation">Cell segmentation</a>. Each key is a <i>compartment</i>, which MUST be one of <code>"cell"</code>, <code>"nucleus"</code>, <code>"cytoplasm"</code> or <code>"membrane"</code>. Each value is a <code>dict</code> with the keys <code>geometry_type</code>, <code>segment_id</code>, <code>coords</code>, <code>ring_offsets</code>, <code>polygon_offsets</code> (MultiPolygon only), <code>geometry_offsets</code> and <code>metadata</code>.
        </td>
    </tr>
</tbody></table>
<br/>

## Cell segmentation

Existing cell or nucleus segmentations (e.g. the cell boundaries produced by Xenium Onboard Analysis, Space Ranger for Visium HD, Vizgen MERSCOPE, or a custom Cellpose/Baysor/StarDist run) MAY be stored inside the `.h5ad` or AnnData-Zarr file, under `uns['spatial'][library_id]['segmentation'][compartment]`.

The polygons are stored as plain numeric arrays following the [GeoArrow](https://geoarrow.org/format.html) offsets layout with interleaved coordinates, i.e. the layout produced by [`shapely.to_ragged_array`](https://shapely.readthedocs.io/en/stable/reference/shapely.to_ragged_array.html) and used by GeoParquet and SpatialData. Plain arrays are encoded identically in HDF5 and Zarr, so the segmentation is the same in both file formats, and it can be converted to a `geopandas.GeoDataFrame`, a SpatialData `shapes` element or a GeoParquet file without loss.

### Segmentation arrays

| Key | Requirement | Type | Value |
|:--|:--|:--|:--|
| `geometry_type` | REQUIRED | `str` | MUST be `"Polygon"` or `"MultiPolygon"`. |
| `segment_id` | REQUIRED | `numpy.ndarray` of `str`, shape `(n_segments,)` | The identifier of each polygon, in the same order as the polygons. Values MUST be unique and MUST NOT be `"na"`. They are referenced by [`obs['segment_id']`](#segment_id). Segments without a corresponding observation (e.g. cells removed by quality control) MAY be kept. |
| `coords` | REQUIRED | `numpy.ndarray` of `float32` or `float64`, shape `(n_vertices, 2)` | The *x* and *y* coordinates of all vertices, in the same coordinate system and unit as `obsm['spatial']` for this library (see [`uns['spatial']['coordinate_unit']`](#spatialcoordinate_unit)). Values MUST be finite. Each ring MUST have at least 4 vertices and MUST be closed (its last vertex equals its first vertex). The exterior ring of a polygon MUST come first, followed by its holes, if any. |
| `ring_offsets` | REQUIRED | `numpy.ndarray` of `int32` or `int64`, shape `(n_rings + 1,)` | Ring *i* is made of the vertices `coords[k]` with `ring_offsets[i] <= k < ring_offsets[i+1]` (half-open range). MUST start with `0`, be non-decreasing, and end with `n_vertices`. |
| `polygon_offsets` | REQUIRED if `geometry_type` is `"MultiPolygon"`; otherwise MUST NOT be present | `numpy.ndarray` of `int32` or `int64`, shape `(n_polygons + 1,)` | Polygon *j* is made of the rings *i* with `polygon_offsets[j] <= i < polygon_offsets[j+1]` (half-open range). MUST start with `0`, be non-decreasing, and end with `n_rings`. |
| `geometry_offsets` | REQUIRED | `numpy.ndarray` of `int32` or `int64`, shape `(n_segments + 1,)` | Segment *s* is made of the rings (Polygon) or of the polygons (MultiPolygon) *j* with `geometry_offsets[s] <= j < geometry_offsets[s+1]` (half-open range). MUST start with `0`, be non-decreasing, and end with `n_rings` (Polygon) or `n_polygons` (MultiPolygon). |
| `metadata` | REQUIRED | `dict` | See [Segmentation metadata](#segmentation-metadata). |

Additional keys MAY be present in each compartment dictionary.

Polygons SHOULD be valid geometries (no self-intersection), as defined by the [OGC Simple Features](https://www.ogc.org/standard/sfa/) specification.

### Segmentation metadata

The `metadata` dictionary describes how the segmentation was obtained. The segmentation step SHOULD also be described in [`analysis_pipeline`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#analysis_pipeline).

| Key | Requirement | Type | Value |
|:--|:--|:--|:--|
| `method` | REQUIRED | `str` | The segmentation method, e.g. `"Cellpose"`, `"Baysor"`, `"StarDist"`, `"nucleus expansion (5 µm)"`, `"Xenium multimodal cell segmentation"`. |
| `software` | REQUIRED | `str` | The software that produced the polygons, e.g. `"Xenium Onboard Analysis"`, `"Space Ranger"`, `"Vizgen Post-processing Tool"`, `"cellpose"`. |
| `software_version` | REQUIRED | `str` | The version of `software`, e.g. `"3.0.0.15"`, or `"unknown"`. |
| `reference_image` | OPTIONAL | `str` | The image the segmentation was computed on, e.g. `"DAPI"`, `"morphology_focus"`, `"H&E"`. |
| `parameters` | OPTIONAL | `str` | The parameters of the segmentation, as a JSON-encoded string. |

Additional keys MAY be present in `metadata`.

### Reading and writing segmentation

The following Python example shows how to convert polygons (e.g. read from a vendor GeoParquet, GeoJSON or Parquet boundary file into a `geopandas.GeoDataFrame` named `gdf`, indexed by cell identifier) to this layout and back:

```python
import numpy as np, shapely, geopandas as gpd

# GeoDataFrame -> scFAIR
geom_type, coords, offsets = shapely.to_ragged_array(gdf.geometry, include_z=False)  # coords: (n_vertices, 2)
seg = {"geometry_type": "Polygon" if geom_type == shapely.GeometryType.POLYGON else "MultiPolygon",
       "segment_id": gdf.index.astype(str).to_numpy(),
       "coords": coords,
       "metadata": {"method": "Cellpose", "software": "cellpose", "software_version": "3.1.1"}}
if geom_type == shapely.GeometryType.POLYGON:
    seg["ring_offsets"], seg["geometry_offsets"] = offsets
else:
    seg["ring_offsets"], seg["polygon_offsets"], seg["geometry_offsets"] = offsets
adata.uns["spatial"][library_id]["segmentation"] = {"cell": seg}

# scFAIR -> GeoDataFrame
seg = adata.uns["spatial"][library_id]["segmentation"]["cell"]
if seg["geometry_type"] == "Polygon":
    geoms = shapely.from_ragged_array(shapely.GeometryType.POLYGON, seg["coords"], (seg["ring_offsets"], seg["geometry_offsets"]))
else:
    geoms = shapely.from_ragged_array(shapely.GeometryType.MULTIPOLYGON, seg["coords"], (seg["ring_offsets"], seg["polygon_offsets"], seg["geometry_offsets"]))
gdf = gpd.GeoDataFrame(geometry=geoms, index=seg["segment_id"])
```

For vendor outputs that list one vertex per row (e.g. Xenium `cell_boundaries.parquet` with columns `cell_id`, `vertex_x`, `vertex_y`), the vertices of each cell are first grouped into one polygon per `cell_id`. The units of the vendor files MUST be checked against `uns['spatial']['coordinate_unit']` (e.g. Xenium boundaries are in micrometers, Visium HD `cell_segmentations.geojson` in full-resolution pixels).
