# AIDE2107 Term Project – Job Change of Data Scientists

End-to-end AI pipeline for *Intro. to AI, Data Engineering and Ethics* (Istanbul University, 2026–2027 Fall).

| Name | Student number |
|---|---|
| Efe Hüseyin Albayrak | 5003240016 |
| Efe Aksakal | 5003240015 |

## Task and data
- **Dataset:** [HR Analytics: Job Change of Data Scientists](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists) (Kaggle, CC0: Public Domain)
- **Task:** binary classification – does a candidate look for a job change after the training? (`target`: 1 = yes, 0 = no)
- **Size:** 19,158 rows × 14 columns (`aug_train.csv`)
- **Sensitive columns:** `gender`, `city` (and `city_development_index`, which maps 1:1 to a city)

## Repository structure
```
data/raw/        original files from Kaggle (unchanged, checked with MD5)
data/staging/    cleaned data (fixed types, missing values, duplicates)
data/curated/    final table for the model, train/test split, test predictions
models/          trained random forest (joblib)
notebooks/       Colab notebooks, run them in order
docs/            datasheet.md, model_card.md, threat_map.md, row_log.csv, model_results.csv
prompts.md       AI use log
```

## Report
The 2-page report is submitted separately (Google Classroom). AI use is documented in `prompts.md`.

## How to run
1. Open Google Colab, then run in a cell:
   ```
   !git clone https://github.com/efehsyn/-aide2107-job-change.git
   %cd ./-aide2107-job-change
   ```
2. Run the notebooks in order:
   | Notebook | Task | Output |
   |---|---|---|
   | `01_extract.ipynb` | Task 1 – read raw data, profile | `data/raw/` |
   | `02_transform_load.ipynb` | Task 2 – clean, checks, row log | `data/staging/`, `data/curated/`, `docs/row_log.csv` |
   | `03_model.ipynb` | Task 3 – baseline vs. random forest | `models/`, `data/curated/split.csv`, `test_predictions.csv`, `docs/model_results.csv` |
   | `04_explain.ipynb` | Task 4 – permutation importance, SHAP, 3 single predictions, comment | figures in the notebook |
   | `05_ethics.ipynb` | Task 5 – fairness, k-anonymity, KVKK | `docs/fairness_*.csv`, `docs/k_anonymity.csv`, `docs/anonymisation_effect.csv`, `data/curated/candidates_anonymised_k5.csv` |

The raw CSV files are in the repository (about 2 MB). To download them again, use `kagglehub`
(needs a Kaggle API token) or put Kaggle's `archive.zip` into a `downloads/` folder; see `01_extract.ipynb`.

Requirements: `pip install -r requirements.txt` (Colab already has them).
