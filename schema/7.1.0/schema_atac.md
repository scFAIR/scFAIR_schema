# Schema

Maintainer: vincent.gardeux@epfl.ch

Document Status: _Drafting_

Version: 7.1.0+scfair1.0

Current schema: **atac**

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED" "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14), [RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt), and [RFC8174](https://www.rfc-editor.org/rfc/rfc8174.txt) when, and only when, they appear in all capitals, as shown here. "STRONGLY RECOMMENDED" is to be interpreted as a stronger form of "RECOMMENDED" (i.e. "SHOULD"): it is not enforced by validation, but deviations require a strong justification.

## Schema split

The scFAIR schema is split into multiple parts, to differentiate the metadata specific to certain modalities:
- The **core** schema ['schema.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) is the main schema for all types of single-cell data (scRNA-seq, scATAC-seq, multiome, perturbation, spatial, ...). It describes the core metadata shared by all modalities.
- The **analysis_json** schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) describes the analysis pipeline, including software and versioning (cellranger, seurat, scanpy, ...), methods and parameters (umap, louvain, ...), and Docker/conda environments.
- The **spatial** schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md) describes the additional metadata that are specific to spatial datasets (Visium, bead-based, imaging-based, ...), including the AnnData-Zarr format and cell segmentation.
- The **perturb** schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md) describes the additional metadata that are specific to perturbation datasets (CRISPR screens, perturb-seq, ...).
- This **atac** schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md) describes the additional and modified metadata that are specific to scATAC-seq datasets, including the REQUIRED fragments file.
- The **multiome** schema ['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) describes how paired RNA + ATAC datasets are stored in the `.h5mu` (MuData) format.

## Scope and file formats

This schema applies when any value of `assay_ontology_term_id` is <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920117"><code>"EFO:0920117"</code></a> for <i>sc/snATAC-seq</i> or one of its descendants, which include <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0010891"><code>"EFO:0010891"</code></a> for <i>scATAC-seq</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920119"><code>"EFO:0920119"</code></a> for <i>sciATAC-seq</i>. Unless stated otherwise below, all the requirements of the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) apply.

<b>paired assay</b>. `assay_ontology_term_id` is a descendant of both <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920117"><code>"EFO:0920117"</code></a> for <i>sc/snATAC-seq</i> and <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008913"><code>"EFO:0008913"</code></a> for <i>single-cell RNA sequencing</i>, e.g. <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0030059"><code>"EFO:0030059"</code></a> for <i>10x multiome</i>.

<b>unpaired assay</b>. `assay_ontology_term_id` is <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0920117"><code>"EFO:0920117"</code></a> for <i>sc/snATAC-seq</i> or a descendant and is not a descendant of <a href="https://www.ebi.ac.uk/ols4/ontologies/efo/classes?obo_id=EFO%3A0008913"><code>"EFO:0008913"</code></a> for <i>single-cell RNA sequencing</i>.

A dataset MUST be submitted in one of the following forms, and in all cases together with a [fragments file](#scatac-seq-asset-fragments-file):

| Assay | File format | Content of the matrix layers |
|:--|:--|:--|
| unpaired assay | `.h5ad` | ATAC features (peak or tile counts), see [`X` (Matrix Layers)](#x-matrix-layers) and [`var` for ATAC features](#var-for-atac-features). |
| paired assay | `.h5mu` (STRONGLY RECOMMENDED) | Both modalities, see the [multiome schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md). |
| paired assay | `.h5ad` (CZI CELLxGENE-compatible) | Gene expression (RNA) only, following the core rules for scRNA-seq. The ATAC modality is carried by the fragments file only. |

## `X` (Matrix Layers)

The general requirements for matrix layers are described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#x-matrix-layers). The following table describes the **assay-specific** requirements. If an entry in the table is empty, the schema does not have any other requirements on data in those layers beyond the ones listed in the core schema.

| Assay | "raw" required? | "raw" location | "normalized" required? | "normalized" location |
|-|-|-|-|-|
| paired assay stored as `.h5ad` (e.g. 10x multiome) | REQUIRED. Gene expression values MUST be de-duplicated molecule counts. Each cell MUST contain at least one non-zero value. All non-zero values MUST be positive integers stored as `numpy.float32`. Any two cells MUST NOT contain identical values for all their features. | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | STRONGLY RECOMMENDED | `AnnData.X` |
| unpaired assay (e.g. scATAC-seq) | REQUIRED. Values MUST be counts of fragments (or of Tn5 insertion sites) overlapping each [ATAC feature](#var-for-atac-features). Each cell MUST contain at least one non-zero value. All non-zero values MUST be positive integers stored as `numpy.float32`. The counting method SHOULD be described in [`analysis_pipeline`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#analysis_pipeline). | `AnnData.raw.X` unless no "normalized" is provided, then `AnnData.X` | RECOMMENDED (e.g. TF-IDF) | `AnnData.X` |
| paired assay stored as `.h5mu` | See the [multiome schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md). | | | |

For unpaired assays, the matrix MUST NOT be a gene activity matrix. Gene activity scores MAY be stored in addition, e.g. in a separate `.h5ad` file, but are not part of this schema.

## `var` for ATAC features

These requirements apply to the `var` and `raw.var` dataframes of an unpaired assay stored as `.h5ad`, and to `mod['atac'].var` of a [multiome](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) `.h5mu` file. They **replace** the gene-centric requirements of the core schema ([`index`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#index-1), [`feature_biotype`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#feature_biotype), [`feature_chromosome`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#feature_chromosome)). The core columns `feature_name`, `feature_reference`, `feature_length` and `feature_type` are not required for ATAC features. They MAY be present; if present, the gene-centric rules of the core schema do not apply to them (e.g. `feature_name` can hold the name of the nearest gene). [`feature_is_filtered`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#feature_is_filtered) applies unchanged.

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
          Each value MUST be a unique genomic region formatted as <code>"CHROM:START-END"</code> with <i>0-based, half-open</i> coordinates, e.g. <code>"1:9768-10660"</code>. If present, the index of <code>raw.var</code> MUST be identical to the index of <code>var</code>.<br/><br/>
          <b>CHROM</b> MUST follow the rules of the <a href="#first-column">first column</a> of the fragments file (Ensembl sequence names).<br/><br/>
          <b>START</b> and <b>END</b> MUST be unsigned integers without leading zeros, using the same <i>0-based, half-open</i> convention as the <a href="#second-column">second</a> and <a href="#third-column">third</a> columns of the fragments file (i.e. the BED convention, also used by 10x Genomics peak names). <b>END</b> MUST be greater than <b>START</b> and less than or equal to the length of <b>CHROM</b> (see <a href="#chromosome-names-and-lengths">Chromosome names and lengths</a>).<br/><br/>
          Note that the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md#genetic_perturbationsidderived_genomic_regions"><code>derived_genomic_regions</code></a> of the perturb schema use <i>1-based, fully closed</i> coordinates instead.
        </td>
    </tr>
</tbody></table>
<br/>

### feature_biotype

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
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be <code>"peak"</code> if the features are called peaks (e.g. from MACS2/MACS3 or Cell Ranger ARC), or <code>"tile"</code> if the features are fixed-width genomic bins (e.g. ArchR or SnapATAC2 tile matrices). All features of a dataset MUST have the same value.
        </td>
    </tr>
</tbody></table>
<br/>

### feature_chromosome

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
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          This MUST be the <b>CHROM</b> part of the <a href="#index">index</a> of the same feature.
        </td>
    </tr>
</tbody></table>
<br/>

## scATAC-seq assets

### Requirements

A dataset MUST meet all of the following requirements:
* <code>assay_ontology_term_id</code> values MUST be either all <i>paired assays</i> or all <i>unpaired assays</i>. A dataset that mixes scATAC-seq and other assays is therefore not valid.
* <code>is_primary_data</code> values MUST be all <code>True</code>.
* <code>organism_ontology_term_id</code> MAY be any organism allowed by the core <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#organism_ontology_term_id"><code>organism_ontology_term_id</code></a> (Metazoa or Viridiplantae). Together with <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#ensembl_release"><code>uns['ensembl_release']</code></a> and <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#ensembl_assembly"><code>uns['ensembl_assembly']</code></a>, it determines the valid [chromosome names and lengths](#chromosome-names-and-lengths).
* Exactly one fragments file MUST be submitted with the dataset, whether the assay is paired or unpaired, and whether the dataset is stored as `.h5ad` or `.h5mu`.

## scATAC-seq Asset: Fragments File

This MUST be a tab-separated values (TSV) file in which the rows of each chromosome are contiguous and sorted by the second column (numerically); the chromosomes MAY come in any order. It MUST be compressed with <a href="https://www.htslib.org/doc/bgzip.html">bgzip</a> so that it can be indexed with <a href="https://www.htslib.org/doc/tabix.html">tabix</a>, and SHOULD end with the BGZF end-of-file block that bgzip writes (a file without it is likely truncated). A tabix index (`.tbi`) of the file SHOULD be submitted alongside it, and repositories MAY regenerate it.

The curator MUST annotate the following header-less columns. Additional columns and header lines beginning with `#` MUST NOT be included. Each row MUST represent a unique fragment.

### first column

<table><tbody>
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
          This MUST be the reference genome chromosome (or scaffold) the fragment is located on. It MUST be one of the sequence names of the Ensembl assembly declared in <code>uns['ensembl_assembly']</code>, as described in <a href="#chromosome-names-and-lengths">Chromosome names and lengths</a>. For example, <code>"1"</code>, <code>"X"</code> or <code>"MT"</code> for <i>Homo sapiens</i>, and not <code>"chr1"</code>, <code>"chrX"</code> or <code>"chrM"</code>; <code>"mitochondrion_genome"</code> for the mitochondrial genome of <i>Drosophila melanogaster</i>. The only change allowed is the removal of a <code>"chr"</code> prefix that the Ensembl sequence name itself carries, as for the core <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#feature_chromosome"><code>feature_chromosome</code></a>.
        </td>
    </tr>
</tbody></table>
<br/>

### second column

<table><tbody>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the 0-based start coordinate of the fragment.
        </td>
    </tr>
</tbody></table>
<br/>

### third column

<table><tbody>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the 0-based end coordinate of the fragment. The end position is exclusive, representing the position immediately following the fragment interval. The value MUST be greater than the start coordinate specified in the second column and less than or equal to the length of the chromosome specified in the first column (see <a href="#chromosome-names-and-lengths">Chromosome names and lengths</a>).
        </td>
    </tr>
</tbody></table>
<br/>

### fourth column

<table><tbody>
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
        <td>This MUST be an observation identifier from the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#index"><code>obs</code> index</a> of the associated dataset (for a <code>.h5mu</code> file, the global <code>obs</code> index). Every <code>obs</code> index value of the associated dataset MUST appear at least once in this column.
        </td>
    </tr>
</tbody></table>
<br/>

### fifth column

<table><tbody>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>int</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>This MUST be the total number of read pairs associated with this fragment. The value MUST be <code>1</code> or greater.
        </td>
    </tr>
</tbody></table>
<br/>

## Chromosome names and lengths

The valid chromosome names and their lengths are those of the Ensembl assembly declared in <code>uns['ensembl_assembly']</code>, for the release declared in <code>uns['ensembl_release']</code> and the species declared in <code>uns['organism_ontology_term_id']</code>. They are the sequence names and lengths of the Ensembl genome FASTA: the <code>dna.primary_assembly</code> FASTA if Ensembl provides one for this species, otherwise the <code>dna.toplevel</code> FASTA. For example, for <i>Homo sapiens</i>, release 115: <a href="https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/">Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz</a>. For species hosted by <a href="https://ensemblgenomes.org/">Ensembl Genomes</a> (e.g. Ensembl Plants, Ensembl Metazoa), the equivalent FASTA of that division and release applies. For species available only on the new Ensembl platform (<code>uns['ensembl_release']</code> given as a genebuild date <code>"YYYY_MM"</code> and <code>uns['ensembl_assembly']</code> as a GCA/GCF accession), the genome FASTA published there for that assembly accession and genebuild date apply.

This is the same naming convention as the core [`feature_chromosome`](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#feature_chromosome) column: the Ensembl sequence names are used verbatim. The only change allowed is the removal of a `"chr"` prefix that an Ensembl name itself carries; a `"chr"` prefix MUST NOT be added (UCSC style). For example, the mitochondrial genome is `"MT"` for *Homo sapiens* (GRCh38) and `"mitochondrion_genome"` for *Drosophila melanogaster* (BDGP6).

**Note on 10x Genomics outputs.** The fragments files produced by Cell Ranger ATAC and Cell Ranger ARC with the 10x GRCh38/GRCm39 references use UCSC-style names (`chr1`, `chrM`) and start with `#` header lines. They MUST be converted before submission. The example below (removing the `chr` prefix and renaming `chrM` to `MT`) applies to these human and mouse references; for other references, each name MUST be mapped to the Ensembl sequence name of the declared assembly.

```bash
zcat atac_fragments.tsv.gz \
  | grep -v '^#' \
  | sed -e 's/^chrM\t/MT\t/' -e 's/^chr//' \
  | sort -k1,1 -k2,2n \
  | bgzip > fragments.tsv.gz
tabix -p bed fragments.tsv.gz
```

The barcodes in the fourth column MUST also be renamed if the `obs` index was modified (e.g. sample prefixes added when merging libraries). Fragments whose chromosome is not part of the Ensembl assembly, or whose barcode is not in the `obs` index, MUST be removed.
