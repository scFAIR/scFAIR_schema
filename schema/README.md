# Metadata schemas compatible with scFAIR.

## Description
This repo contains all scFAIR schemas for storing single-cell metadata.
In particular, we split the schema into:
- **core**: Main schema, applicable to any single cell modality
- **analysis_json**: JSON schema describing the analysis pipeline (software, versions, parameters, Docker/conda environments), stored in `uns['analysis_pipeline']` of the **core** schema
- **spatial**: Extension of the core schema, for spatial data (Visium, Visium HD, Xenium, MERFISH, ...), stored as `.h5ad` or AnnData-Zarr, with optional cell segmentation
- **perturb**: Extension of the core schema, for perturbation datasets (CRISPR screens, perturb-seq, ...)
- **atac**: Extension of the core schema, for scATAC-seq datasets (with the REQUIRED fragments file)
- **multiome**: Extension of the core schema, for paired RNA + ATAC datasets stored as `.h5mu` (MuData)

Of note, the 7.1.0 schema was forked from the [CZI CELLxGENE schema](https://github.com/chanzuckerberg/single-cell-curation/tree/main/schema) 7.1.0 draft and synchronized with the final 7.1.0 release (see [schema/7.1.0/README.md](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/README.md)).

## Validator
We implemented a validator in [ASAP](https://asap-test.epfl.ch/compliance/file-check) where you can submit your dataset for compliance check and correction.

The validator takes a `.h5ad` or `.h5mu` file, or an AnnData-Zarr store as an uncompressed `.zarr.zip` archive, together with the fragments file for scATAC-seq datasets. The spatial schema also allows a `.zarr` directory, but the validator cannot take a directory: zip the store without compression, with the store's root at the root of the archive (e.g. `cd dataset.zarr && zip -r -0 ../dataset.zarr.zip .`), and submit the `.zarr.zip` file.

Of note, for this we implemented the rules of the latest schema in a YAML-formatted configuration file, which you can access [here](https://github.com/DeplanckeLab/asap_web/blob/main/src/config/scfair/7.1.0/rules.yaml).
