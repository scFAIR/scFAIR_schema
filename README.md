# scFAIR: an initiative to standardize single-cell genomics data and promote findable, accessible, interoperable, and reusable single-cell data.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294197.svg)](https://doi.org/10.5281/zenodo.25294197)

## Description
This repo contains open metadata schemas for single cell data extending the existing CZI schemas.

You can access [our portal](https://sc-fair.org/) to browse datasets that are compatible with our schemas.

## Validator
We implemented a validator in [ASAP](https://asap-test.epfl.ch/compliance/file-check) where you can submit your dataset for compliance check and correction.

The validator takes a `.h5ad` or `.h5mu` file, or an AnnData-Zarr store as an uncompressed `.zarr.zip` archive, together with the fragments file for scATAC-seq datasets. The spatial schema also allows a `.zarr` directory, but the validator cannot take a directory: zip the store without compression, with the store's root at the root of the archive (e.g. `cd dataset.zarr && zip -r -0 ../dataset.zarr.zip .`), and submit the `.zarr.zip` file.

Of note, for this we implemented the rules of the latest schema in a YAML-formatted configuration file, which you can access [here](https://github.com/DeplanckeLab/asap_web/blob/main/src/config/scfair/7.1.0/rules.yaml).

## Releases
The current release is `7.1.0+scfair1.0`, tagged with the same name; the tag freezes the text of the release, and Zenodo archives it under the DOI [10.5281/zenodo.25294198](https://doi.org/10.5281/zenodo.25294198). See [RELEASE_NOTES.md](RELEASE_NOTES.md) for a summary of the changes from the CZI CELLxGENE schema 7.1.0, and [Appendix A of schema.md](https://github.com/scFAIR/scFAIR_schema/blob/main/schema/7.1.0/schema.md#appendix-a-changelog) for the full list. To cite the schema, use [CITATION.cff](CITATION.cff) or the release DOI; the badge above links to the latest release on Zenodo.

## License
The scFAIR schema is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). It is derived from the [CZI CELLxGENE schema](https://github.com/chanzuckerberg/single-cell-curation), released under the MIT License: the material adapted from it keeps that license, and [NOTICE](NOTICE) says which parts these are and reproduces the license text.

The validator's rules file, [`rules.yaml`](https://github.com/DeplanckeLab/asap_web/blob/main/src/config/scfair/7.1.0/rules.yaml) in DeplanckeLab/asap_web, is also released under CC0 1.0, separately from the rest of ASAP.
