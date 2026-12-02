# AI-based Anticancer Drug Response Prediction for Breast Cancer using Multi-Omics Data

Analysis code for the MSc Data Science thesis of **Yuktha Sankaran Shreenivasan**, Liverpool John Moores University (supervisor: Dr Nitin A Shelke), 2026.

The notebook develops and evaluates an explainable XGBoost framework that predicts drug response (LN-IC50, GDSC2) for breast cancer cell lines **not seen in training**, using gene expression, somatic mutation and copy number data. Separate models are fitted for Triple-Negative (TNBC), HER2-enriched and Luminal cell lines and compared with a single pooled model, per-drug and subtype mean baselines, and drug-only controls. Predictions are explained with TreeSHAP and checked against established drug–target biology, and the expression model is applied to TCGA-BRCA tumours as an exploratory transfer.

The study is preclinical and computational. It uses public data only and does not evaluate clinical treatment selection.

---

## Study at a glance

| Item | Value |
|---|---|
| Training data | GDSC2 drug response (LN-IC50); Cell Model Passports expression, mutation and copy number |
| Cohort | 50 breast cancer cell lines (25 TNBC, 16 Luminal, 9 HER2-enriched), 274 drugs, 12,455 drug–cell line pairs |
| Model | XGBoost regression; TreeSHAP for interpretation |
| Evaluation | Cell-blind five-fold cross-validation (test cell lines never seen in training), hyperparameters tuned within training folds, bootstrap 95% intervals, five fold assignments |
| Baselines | Per-drug mean, subtype mean, drug-only control (no molecular data) |
| Exploratory transfer | TCGA-BRCA (1,095 tumours) |

## Main findings

Metric: share of the per-drug mean's squared error removed on unseen cell lines.

| Analysis | Result |
|---|---|
| Pooled models (Models 1–3) | No improvement over the per-drug mean demonstrated |
| Subtype-specific models (Models 1–3) | 6.2–8.5% of the error removed; positive in all five fold assignments |
| Subtype mean alone / drug-only controls | 6.1% / 4.7–7.6% |
| Mixed-set versus cell-blind testing (matched settings) | Error 41.1–49.4% higher when whole cell lines were held out |
| Biomarker-guided models (exploratory) | HER2 inhibitors with ERBB2: 20.2%; PI3K inhibitors with PIK3CA mutation: 17.9% (means over five fold assignments) |
| Per-drug data type selection, 14-drug panel (exploratory) | 13.1% |

Full results, intervals and caveats are in the thesis (Chapter 5) and in the corresponding notebook sections.

---

## Repository contents

```
.
├── Yuktha_Sankaran_Shreenivasan_LJMU_thesis_notebook.ipynb   # the complete analysis, executed (clean run, 1 Dec 2026)
├── requirements.txt          # package versions recorded in the clean run
├── data/README.md            # where to download each input file, with sizes and SHA-256 checksums
├── results/README.md         # how to obtain and use the saved results folder
├── CITATION.cff
└── LICENSE                   # MIT (code only)
```

The notebook is saved with all outputs, so every table and figure can be read on GitHub without running it. Section numbers in the notebook are mapped to thesis experiment labels in the table near its start ("Thesis labels and notebook sections").

## Data

Raw input files are **not included** in this repository: two exceed GitHub's 100 MB file limit, and all remain subject to their providers' terms. `data/README.md` lists each file, its source and its SHA-256 checksum, so that a downloaded copy can be confirmed identical to the one used.

- **GDSC2 drug response:** https://www.cancerrxgene.org/downloads/bulk_download
- **Cell line annotation, mutation, copy number and expression (Cell Model Passports):** https://cellmodelpassports.sanger.ac.uk/downloads
- **TCGA-BRCA expression, clinical and subtype files:** downloaded automatically by the notebook (Section 20.1)

## How to run

1. Open the notebook in Google Colab and choose a **CPU runtime with high memory** (Runtime > Change runtime type > High-RAM). At least 16 GB of memory is advisable; no GPU is needed.
2. In Google Drive, create the folder `MyDrive/thesis_dataset`.
3. Download the six GDSC2 and Cell Model Passports files listed in `data/README.md` and place them in `MyDrive/thesis_dataset`. File names may differ slightly; Section 1.2 finds each file by pattern and stops with an error unless exactly one file matches.
4. Choose **Runtime > Run all** and allow access to Google Drive when asked.
5. The TCGA-BRCA files are downloaded automatically in Section 20.1, where `lifelines` is also installed.

**Two ways to run**

| Mode | What to do | Approximate time |
|---|---|---|
| Rerun from saved results | Download the results archive (see `results/README.md`), unzip it to `MyDrive/thesis_dataset/thesis_results_clean2` | About 2 hours |
| Clean run (refit everything) | In Section 1, set `RESULTS` to a new, empty folder | 5.65 hours on 8 cores |

To run locally instead of Colab, install the packages in `requirements.txt` (Python 3.13) and change the `DATA` path in Section 1 from `/content/drive/MyDrive/thesis_dataset` to a local folder; skip the `drive.mount` cell.

## Reproducibility record

The saved outputs come from a single clean run (results folder empty at the start):

| Item | Value |
|---|---|
| Date | 1 December 2026, 03:49–09:28 UTC |
| Runtime | 5.65 hours, Google Colab high-memory CPU runtime, 8 cores |
| Python | 3.13.18 |
| Thesis table check | All 99 checked values of Tables 5.9, 5.16 and 5.28 reproduced within tolerance (Section 27) |
| Inputs | Ten files, each recorded with size and SHA-256 checksum (`run_record.json`, Section 27) |

## Citation

Sankaran Shreenivasan, Y. (2026) *AI-based Anticancer Drug Response Prediction for Breast Cancer using Multi-Omics Data*. MSc thesis. Liverpool John Moores University.

## Licence

Code: MIT (see `LICENSE`). Data: not covered by this licence; the terms of GDSC, Cell Model Passports and the GDC (TCGA) apply.

## Acknowledgements

Supervisor: Dr Nitin A Shelke. Data: Genomics of Drug Sensitivity in Cancer (Wellcome Sanger Institute), Cell Model Passports, and The Cancer Genome Atlas Research Network (via the NCI Genomic Data Commons).
