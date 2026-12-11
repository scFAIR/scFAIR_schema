# Schema

Maintainer: vincent.gardeux@epfl.ch

Document Status: _Drafting_

Version: 7.1.0+scfair1.0

Current schema: **perturb**

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED" "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14), [RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt), and [RFC8174](https://www.rfc-editor.org/rfc/rfc8174.txt) when, and only when, they appear in all capitals, as shown here. "STRONGLY RECOMMENDED" is to be interpreted as a stronger form of "RECOMMENDED" (i.e. "SHOULD"): it is not enforced by validation, but deviations require a strong justification.

## Schema split

The scFAIR schema is split into multiple parts, to differentiate the metadata specific to certain modalities:
- The **core** schema ['schema.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) is the main schema for all types of single-cell data (scRNA-seq, scATAC-seq, multiome, perturbation, spatial, ...). It describes the core metadata shared by all modalities.
- The **analysis_json** schema ['schema_analysis_json.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_analysis_json.md) describes the analysis pipeline, including software and versioning (cellranger, seurat, scanpy, ...), methods and parameters (umap, louvain, ...), and Docker/conda environments.
- The **spatial** schema ['schema_spatial.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_spatial.md) describes the additional metadata that are specific to spatial datasets (Visium, bead-based, imaging-based, ...), including the AnnData-Zarr format and cell segmentation.
- This **perturb** schema ['schema_perturb.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_perturb.md) describes the additional metadata that are specific to perturbation datasets (CRISPR screens, perturb-seq, ...).
- The **atac** schema ['schema_atac.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md) describes the additional and modified metadata that are specific to scATAC-seq datasets, including the REQUIRED fragments file.
- The **multiome** schema ['schema_multiome.md'](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_multiome.md) describes how paired RNA + ATAC datasets are stored in the `.h5mu` (MuData) format.

## Scope

This schema applies to datasets in which any observation received a CRISPR perturbation with a Cas9-type guide (a protospacer followed by a 3' protospacer adjacent motif). Other genetic perturbations (Cas12a guides, RNAi, ORF overexpression) are not yet supported: a dataset with only such perturbations is out of the scope of this schema and MUST NOT use its fields, and its `perturbation_types` does not include `"genetic"`, which the core schema adds only through [`obs['genetic_perturbation_id']`](#genetic_perturbation_id). Unless stated otherwise below, all the requirements of the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) apply.

For datasets with a Cas9-type CRISPR perturbation, [`obs['genetic_perturbation_id']`](#genetic_perturbation_id) and [`uns['genetic_perturbations']`](#genetic_perturbations) are both REQUIRED. For other datasets, they MUST NOT be present.

## `obs` (Cell Metadata)

`obs` is a [`pandas.DataFrame`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).

**In addition** to the metadata described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#obs-cell-metadata), curators MUST annotate the following columns in the `obs` dataframe:

### genetic_perturbation_id

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>genetic_perturbation_id</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if any observation of the dataset received a Cas9-type CRISPR perturbation (see <a href="#scope">Scope</a>); otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
         The corresponding <code>organism_ontology_term_id</code> MAY be any organism allowed by the core <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#organism_ontology_term_id"><code>organism_ontology_term_id</code></a> (Metazoa or Viridiplantae).<br><br>
         The value MUST be either <code>"na"</code> or one or more genetic perturbation identifiers in ascending lexical order separated by the delimiter <code>" || "</code> with no duplication of identifiers. <code>"na"</code> MUST NOT be combined with identifiers (see <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#general-requirements">General Requirements</a> of the core schema). Each identifier MUST match a <code>uns['genetic_perturbations'][<i>id</i>]</code>. If the corresponding value of <code>genetic_perturbation_strategy</code> is <code>"control"</code>, then the value of the role in <code>uns['genetic_perturbations'][<i>id</i>]['role']</code> for each matching <code>uns['genetic_perturbations'][<i>id</i>]</code> MUST be <code>"control"</code>.<br><br>At least one observation MUST NOT be <code>"na"</code>.
        </td>
    </tr>
</tbody></table>
<br>

### genetic_perturbation_strategy

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>genetic_perturbation_strategy</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if <code>obs['genetic_perturbation_id']</code> is present; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td>categorical with <code>str</code> categories.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>If the corresponding value of <code>obs['genetic_perturbation_id']</code> is <code>"na"</code>, then the value MUST be <code>"no perturbations"</code>; otherwise, the value MUST be one of:
          <ul>
            <li><code>"control"</code></li>
            <li><code>"CRISPR activation screen"</code></li>
            <li><code>"CRISPR interference screen"</code></li>
            <li><code>"CRISPR knockout mutant"</code> describes F0 (founder generation) samples and does not include subsequent generations of homozygous mutants.</li>
            <li><code>"CRISPR knockout screen"</code></li>
         </ul>
         If every perturbation referenced in the corresponding value of <code>obs['genetic_perturbation_id']</code> has the role <code>"control"</code> in <code>uns['genetic_perturbations'][<i>id</i>]['role']</code>, then the value MUST be <code>"control"</code>. The core <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#perturbation_types"><code>perturbation_types</code></a> of such an observation still contains <code>"genetic"</code>.
        </td>
    </tr>
</tbody></table>
<br>

## `uns` (Dataset Metadata)

`uns` is an ordered dictionary with a `str` key. The data stored as a value for a key in `uns` MUST be `True`, `False`, `None`, or its size MUST NOT be zero.

**In addition** to the metadata described in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#uns-dataset-metadata), curators MUST annotate the following keys and values in `uns`:

### genetic_perturbations

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>genetic_perturbations</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED if any observation of the dataset received a Cas9-type CRISPR perturbation (see <a href="#scope">Scope</a>); otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>The requirements for the key-value pairs are documented in the following sections:
          <ul>
          <li>genetic_perturbations[<i>id</i>]</li>
          <li>genetic_perturbations[<i>id</i>]['role']</li>
          <li>genetic_perturbations[<i>id</i>]['protospacer_sequence']</li>
          <li>genetic_perturbations[<i>id</i>]['protospacer_adjacent_motif']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_genomic_regions']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_features']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_features'][<i>feature_id</i>]</li>
          <li>genetic_perturbations[<i>id</i>]['intended_features']</li>
          <li>genetic_perturbations[<i>id</i>]['intended_features'][<i>feature_id</i>]</li>
         </ul><br/>Additional key-value pairs MUST NOT be present.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]

<table><tbody>
    <tr>
      <th>Key</th>
      <td>
        <i>id</i>. The key is the unique identifier for the genetic perturbation and MUST be an ASCII string, excluding whitespaces, slashes, quotes, or commas. The key MUST NOT be <code>"na"</code>.
      </td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED for each genetic perturbation referenced in <code>obs['genetic_perturbation_id']</code>.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>The requirements for the key-value pairs are documented in the following sections:
          <ul>
          <li>genetic_perturbations[<i>id</i>]['role']</li>
          <li>genetic_perturbations[<i>id</i>]['protospacer_sequence']</li>
          <li>genetic_perturbations[<i>id</i>]['protospacer_adjacent_motif']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_genomic_regions']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_features']</li>
          <li>genetic_perturbations[<i>id</i>]['derived_features'][<i>feature_id</i>]</li>
          <li>genetic_perturbations[<i>id</i>]['intended_features']</li>
          <li>genetic_perturbations[<i>id</i>]['intended_features'][<i>feature_id</i>]</li>
         </ul><br/>Additional key-value pairs MUST NOT be present.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]['role']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>role</code></td>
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
          The value MUST either be <code>"control"</code> or <code>"targeting"</code>.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]['protospacer_sequence']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>protospacer_sequence</code></td>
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
          This MUST be the protospacer sequence for the <code>genetic_perturbations[<i>id</i>]</code>. The value MUST be an ASCII string composed only of the characters 'A', 'C', 'G', or 'T' which represent the primary DNA nucleotide base codes. Its length MUST be 14-22 characters.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]['protospacer_adjacent_motif']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>protospacer_adjacent_motif</code></td>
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
          The protospacer adjacent motif (PAM) MUST be matched immediately 3' of the protospacer (<code>genetic_perturbations[<i>id</i>]['protospacer_sequence']</code>) in the target DNA. Its value MUST be formatted as <code>"3' <b>MOTIF</b>"</code> such as <code>"3' NGG"</code>.<br/><br/><b>MOTIF</b> MUST be the protospacer adjacent motif (PAM) for the <code>genetic_perturbations[<i>id</i>]</code>. Its value MUST be an ASCII string composed only of the characters 'A', 'B', 'C', 'D', 'G', 'H', 'K', 'M', 'N', 'R', 'S', 'T', 'V', 'W', or 'Y' which represent the nucleotide base codes defined in <a href="https://academic.oup.com/nar/article/13/9/3021/2381659">Nomenclature for incompletely specified bases in nucleic acid sequences: recommendations 1984</a>. <b>MOTIF</b> MUST contain at least one character.
        </td>
    </tr>
</tbody></table>
<br/>

#### Reference genome for derived and intended features

The genomic regions and features below MUST be computed against the Ensembl reference declared in the [core schema](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md) by <code>uns['organism_ontology_term_id']</code>, <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#ensembl_release"><code>uns['ensembl_release']</code></a> and <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#ensembl_assembly"><code>uns['ensembl_assembly']</code></a>:
* the genome FASTA is the Ensembl <code>dna.primary_assembly</code> FASTA if Ensembl provides one for this species, otherwise the <code>dna.toplevel</code> FASTA (e.g. <a href="https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/">Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz</a> for <i>Homo sapiens</i>, release 115);
* the gene annotation is the Ensembl GTF of the same species and release (e.g. <a href="https://ftp.ensembl.org/pub/release-115/gtf/homo_sapiens/">Homo_sapiens.GRCh38.115.gtf.gz</a>), i.e. the same annotation as the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#index-1"><code>var</code> index</a>.

For species hosted by <a href="https://ensemblgenomes.org/">Ensembl Genomes</a>, the equivalent files of that division and release apply. For species available only on the new Ensembl platform (<code>uns['ensembl_release']</code> given as a genebuild date <code>"YYYY_MM"</code> and <code>uns['ensembl_assembly']</code> as a GCA/GCF accession), the genome FASTA and gene annotation published there for that assembly accession and genebuild date apply.

#### *genetic_perturbations[<i>id</i>]['derived_genomic_regions']*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>derived_genomic_regions</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL. It MAY be annotated by the curator, or computed by a validator, if <a href="https://genomebiology.biomedcentral.com/articles/10.1186/s13059-025-03488-8">Genome-wide CRISPR guide RNA design and specificity analysis with GuideScan2</a> successfully matched the values of <code>genetic_perturbations[<i>id</i>]['protospacer_sequence']</code> and <code>genetic_perturbations[<i>id</i>]['protospacer_adjacent_motif']</code> to genomic regions in the <a href="#reference-genome-for-derived-and-intended-features">reference genome FASTA</a>. Otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>list[str]</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>Each element in the unordered <code>list</code> MUST be a <b>unique</b> genomic region matched by GuideScan2, formatted as <code>"SEQUENCE_ID:START-END(STRAND)"</code> such as <code>"1:12345-12364(+)"</code> (a 20-nucleotide region, matching a 20-nucleotide protospacer).<br/><br/><b>SEQUENCE_ID</b> MUST be a sequence identifier from the <a href="#reference-genome-for-derived-and-intended-features">reference genome FASTA</a>, i.e. an Ensembl sequence name used verbatim, the only change allowed being the removal of a <code>"chr"</code> prefix that the Ensembl name itself carries (e.g. <code>"MT"</code> for the mitochondrial genome of <i>Homo sapiens</i>, not <code>"chrM"</code>; <code>"mitochondrion_genome"</code> for <i>Drosophila melanogaster</i>), as in the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#chromosome-names-and-lengths">atac schema</a>.<br/><br/><b>START</b> and <b>END</b> MUST be unsigned integers without leading zeros. <b>START</b> MUST be ≥ 1, <b>END</b> MUST be > <b>START</b>, and <b>END</b> MUST NOT exceed the length of <b>SEQUENCE_ID</b> in that FASTA. The <b>START-END</b> coordinates MUST be <i>1-based, fully closed</i> (both <b>START</b> and <b>END</b> are part of the region). See <a href="https://genome-blog.gi.ucsc.edu/blog/2016/12/12/the-ucsc-genome-browser-coordinate-counting-systems/">The UCSC Genome Browser Coordinate Counting Systems</a>. Note that the <a href="https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema_atac.md#index">index of ATAC features</a> uses <i>0-based, half-open</i> coordinates instead.<br/><br/><b>STRAND</b> MUST be either <code>"(+)"</code> (forward) or <code>"(-)"</code> (reverse).
        </td>
    </tr>
</tbody></table>
<br/>

#### *genetic_perturbations[<i>id</i>]['derived_features']*

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>derived_features</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL if <code>genetic_perturbations[<i>id</i>]['derived_genomic_regions']</code> is present and one or more features of the <a href="#reference-genome-for-derived-and-intended-features">gene annotation</a> overlapped a genomic region by at least one nucleotide; otherwise, this key MUST NOT be present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The requirements for the key-value pair are documented in the following section:
          <ul>
          <li>genetic_perturbations[<i>id</i>]['derived_features'][<i>feature_id</i>]</li>
         </ul><br/>Additional key-value pairs MUST NOT be present.
        </td>
    </tr>
</tbody></table>
<br/>

#### *genetic_perturbations[<i>id</i>]['derived_features'][<i>feature_id</i>]*

<table><tbody>
    <tr>
      <th>Key</th>
      <td>
        <i>feature_id</i>. The key MUST be the <code>gene_id</code> attribute from the <a href="#reference-genome-for-derived-and-intended-features">gene annotation</a> for a feature that overlapped a genomic region in <code>genetic_perturbations[<i>id</i>]['derived_genomic_regions']</code> by at least one nucleotide.<br/><br/>Version numbers MUST be removed from the <code>gene_id</code> if it is prefixed with <code>"ENS"</code> for <i>Ensembl stable identifier</i>. See <a href="https://ensembl.org/Help/Faq?id=488">I have an Ensembl ID, what can I tell about it from the ID?</a> For example, if the <code>gene_id</code> is <code>“ENSG00000186092.7”</code>, then the <code><i>feature_id</i></code> MUST be <code>“ENSG00000186092”</code>.
      </td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED for each overlapping feature if <code>genetic_perturbations[<i>id</i>]['derived_features']</code> is present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If a <code>gene_name</code> attribute is assigned to the <code>gene_id</code> attribute in the <a href="#reference-genome-for-derived-and-intended-features">gene annotation</a>, the value MUST be the <code>gene_name</code>. Otherwise, the value MUST be the <code><i>feature_id</i></code> key.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]['intended_features']

<table><tbody>
    <tr>
      <th>Key</th>
      <td><code>intended_features</code></td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>OPTIONAL. It is RECOMMENDED when <code>genetic_perturbations[<i>id</i>]['role']</code> is <code>"targeting"</code>, in particular when <code>derived_features</code> could not be computed.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>dict</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          The features the perturbation was designed to target, as stated by the authors. The requirements for the key-value pair are documented in the following section:
          <ul>
          <li>genetic_perturbations[<i>id</i>]['intended_features'][<i>feature_id</i>]</li>
         </ul><br/>Additional key-value pairs MUST NOT be present.
        </td>
    </tr>
</tbody></table>
<br/>

#### genetic_perturbations[<i>id</i>]['intended_features'][<i>feature_id</i>]

<table><tbody>
    <tr>
      <th>Key</th>
      <td>
        <i>feature_id</i>. The key MUST be the <code>gene_id</code> attribute from the <a href="#reference-genome-for-derived-and-intended-features">gene annotation</a> of the intended target.<br/><br/>Version numbers MUST be removed from the <code>gene_id</code> if it is prefixed with <code>"ENS"</code> for <i>Ensembl stable identifier</i>. For example, if the <code>gene_id</code> is <code>“ENSG00000186092.7”</code>, then the <code><i>feature_id</i></code> MUST be <code>“ENSG00000186092”</code>.
      </td>
    </tr>
    <tr>
      <th>Requirement</th>
      <td>REQUIRED for each intended target if <code>genetic_perturbations[<i>id</i>]['intended_features']</code> is present.</td>
    </tr>
    <tr>
      <th>Type</th>
      <td><code>str</code>.</td>
    </tr>
    <tr>
      <th>Value</th>
        <td>
          If a <code>gene_name</code> attribute is assigned to the <code>gene_id</code> attribute in the <a href="#reference-genome-for-derived-and-intended-features">gene annotation</a>, the value MUST be the <code>gene_name</code>. Otherwise, the value MUST be the <code><i>feature_id</i></code> key.
        </td>
    </tr>
</tbody></table>
<br/>
