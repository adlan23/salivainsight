# SALIVAINSIGHT: A Leakage-Aware and Metadata-Restricted Machine Learning Framework for Auditing Heterogeneous Salivary Biomarker Databases

**Reproducibility package — version 1.0.0.** This repository accompanies the research manuscript and is independent of its eventual publication venue.

This notebook reproduces the computational workflow described in the manuscript when the same data snapshot and compatible dependencies are available. The original notebook recorded Python 3.13.5. Exact package versions from that run were not recorded in the supplied files; requirements.txt lists the required packages and is not a locked environment.

## Source dataset
Download the **Proteins** TSV file from SalivaDB: https://webs.iiitd.edu.in/raghava/salivadb/downloads.php (direct link: https://webs.iiitd.edu.in/raghava/salivadb/protein.tsv).
Citation: Arora A, Kaur D, Patiyal S, et al. (2023) SalivaDB—a comprehensive database for salivary biomarkers in humans. Database 2023: baad002. https://doi.org/10.1093/database/baad002.

The analysed snapshot contained 6,067 rows and 20 columns after the source-database field was added. Check the dataset profile against the reference outputs before interpreting a new run. Raw data are obtained from the source and are not redistributed here.

## Run
1. Install dependencies: `python -m pip install -r requirements.txt`.
2. Save the downloaded data as `data/protein.tsv` relative to the notebook, or set the environment variable `SALIVA_DATA_PATH` to its location.
3. Open `SALIVAINSIGHT.ipynb` using Jupyter and run all cells. Keep FAST_MODE=False for the reported configurations. The nested modelling and LIME stages can take considerable time and memory. New outputs are written to `salivainsight_outputs_nested_cv_final/`.

## Output and interpretation
`reference_outputs/` contains selected aggregate metrics and audit tables supplied with the original analysis. These are preserved outputs, not a fresh execution. The portable dataset path and descriptive evaluation label have been updated; analytical computations were not changed. The disease-by-method concentration file is a supplied post-processing export; the original notebook does not include the code that generated that specific CSV. Its summary is documented in the manuscript. The archived exploratory leakage-probe analysis is not included because the supplied final notebook does not generate it.

The reported split was record-level. Although PMID is present in the Original feature set, it was not part of the group-provenance check and publication-grouped validation was not conducted. Constant-feature filtering used the retained dataset, nested CV used restricted XGBoost parameters while final fitting used the unrestricted configuration, and the calibration comparison reused the held-out partition. These limitations are disclosed in the manuscript.

The notebook passed static Python syntax checks. Full reproduction requires obtaining the original data snapshot and environment; it has not been rerun against a newly downloaded file.

## Citation and licensing

The author-created source code is made available under the MIT License. The source SalivaDB data are third-party data and are not included; retrieval and reuse are subject to the original source terms. Reference outputs are provided to document the analysis. The original output CSVs retain historical field names and text (including legacy claims about held-out test usage); interpret them according to the methodological qualifications above rather than treating those strings as updated conclusions.

See `CITATION.cff` for the software citation. The associated manuscript is not represented as published. The software release [v1.0.0](https://github.com/adlan23/salivainsight/releases/tag/v1.0.0) is permanently archived on Zenodo: [10.5281/zenodo.25568528](https://doi.org/10.5281/zenodo.25568528). Cite that version-specific DOI when using the software.
