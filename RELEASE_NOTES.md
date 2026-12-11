# Release notes

## 7.1.0+scfair1.0

First release of the scFAIR schema. It is a fork of the CZI CELLxGENE schema 7.1.0 (forked from the draft on 14 January 2026, synchronized with the final 7.1.0 release on 6 November 2026). The version string, the Git tag and what they mean are described under [Schema versioning](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#schema-versioning). Every difference from CELLxGENE 7.1.0 is listed in [Appendix A](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#appendix-a-changelog) of the core schema; this page gives the main ones.

### Organisms and ontologies
- Any organism of Metazoa or Viridiplantae (`NCBITaxon:33208`, `NCBITaxon:33090` or a descendant).
- Genes: Ensembl gene IDs from any Ensembl species and release, declared in `uns['ensembl_release']` and `uns['ensembl_assembly']` (CELLxGENE: a fixed release per supported species, GENCODE allowed). Chromosome names are the Ensembl sequence names.
- Uberon `collected-metazoan` is the validation source for anatomy, cell types and stages; *descendant* and *cross-referenced term* are defined.
- Clade-specific ontologies are allowed within their clade only ([Appendix B.1](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#b1-taxon-neutral-core-and-clade-specific-ontologies)): plants (PO, PSO, TO, PECO), invertebrates (FBbt and FBdv for all Diptera, WBls for nematodes and flatworms, HAO, CTENO, CEPH, PORO), XAO for *Xenopus*, and Uberon's species stage ontologies (e.g. `RnorDv:`). Ontology releases are reference releases, not pinned ones.

### Cell metadata (`obs`)
- Tissue, cell type, development stage and sex (pooled samples, any organism) can take several terms joined by `" || "`, as self-reported ethnicity, disease and experimental condition already could in CELLxGENE. Terms are in ascending code-point order; `"unknown"` and `"na"` stand alone.
- Every observation has a value in each REQUIRED column: no `NaN`, null or empty string.
- New optional columns `strain_or_genetic_background_term_id` and `strain_or_genetic_background`.
- Fields that CELLxGENE Discover fills in (human-readable labels, `perturbation_types`, `feature_*` columns, `organism`, `schema_reference`, `schema_version`) are supplied by the submitter.
- `suspension_type`: every spatial assay is `"na"`; sci-RNA-seq (`EFO:0010550`) is back in the table.
- `observation_joinid` removed.

### Gene and dataset metadata (`var`, `uns`)
- New `var` column `feature_chromosome`; `feature_length` SHOULD be the GTFtools median isoform length.
- New `uns` keys `ensembl_release`, `ensembl_assembly` and `analysis_pipeline` (a JSON string, see the analysis_json schema); `citation` is an OPTIONAL DOI URL; `is_pre_analysis` removed.

### Sub-schemas
- **spatial**: scope of three assay families (Visium spot-based, bead-based, other spatial assays such as Visium HD, Xenium, MERFISH, CosMx and Stereo-seq), AnnData-Zarr stores, several libraries per dataset, coordinate units and cell segmentation polygons.
- **perturb**: Cas9-type CRISPR perturbations, in any organism; `derived_genomic_regions` and `derived_features` OPTIONAL; `intended_features` RECOMMENDED.
- **atac**: scope root `EFO:0920117` (*sc/snATAC-seq*); peak or tile counts in `.h5ad`; a fragments file, position-sorted and bgzip-compressed, is REQUIRED for every scATAC-seq dataset.
- **multiome** (new): paired RNA + ATAC stored as `.h5mu` (MuData), STRONGLY RECOMMENDED.
- **analysis_json** (new): JSON description of the analysis pipeline (steps, software versions, parameters, Docker or conda environments).

### Files and validation
- `schema_version` is `"7.1.0+scfair1.0"`. `schema_reference` is the `main` URL of `schema.md` or the URL of the release tag; the values written by earlier drafts remain valid.
- The ASAP validator (see [Validator](README.md#validator)) checks `.h5ad`, `.h5mu` and `.zarr.zip` files against these rules, kept in [`rules.yaml`](https://github.com/DeplanckeLab/asap_web/blob/main/src/config/scfair/7.1.0/rules.yaml).
- License: CC0 1.0 for the scFAIR additions; the text adapted from the CZI CELLxGENE schema keeps its MIT License (see [NOTICE](NOTICE)).
