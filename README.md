# Customer Churn Prediction

A machine-learning learning project that predicts which customers of a subscription streaming service are likely to churn. It covers exploratory data analysis, baseline models, threshold tuning, model comparison and hyperparameter search across seven Jupyter notebooks.

The dataset is a Kaggle churn dataset (see [Dataset](#dataset)). It is **not committed** to the repository: `.gitignore` excludes `*.csv` and `*.joblib`, so you need to download the data and run the notebooks yourself. No trained model artifact is included either.

## What the project does

1. **EDA** (`01_eda.ipynb`) — class balance, distributions, missing values, correlations.
2. **Baseline** (`02_baseline_model.ipynb`) — preprocessing (encoding, scaling) and a first model.
3. **Random Forest threshold tuning** (`03_tuning_threshold_randomForest.ipynb`) — trade-off between churn precision and recall as the decision threshold moves.
4. **XGBoost** (`04_xgboost.ipynb`) — trains an XGBoost classifier and saves it with `joblib`.
5. **XGBoost threshold tuning** (`05_tuning_threshold_xgboost.ipynb`).
6. **Model comparison** (`06_model_comparison.ipynb`) — Random Forest vs XGBoost.
7. **Hyperparameter search** (`07_hyperparameter_tuningXGB.ipynb`) — randomized search with a custom scorer for recall among the top 30% highest-risk customers.

## Repository structure

```text
customer-churn-rate/
├── README.md
├── requirements.txt              # pinned notebook environment
├── data/
│   └── README.md                 # dataset source, columns, target description
├── experiments/
│   └── experiment_log.md         # notebook results 001–005
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_baseline_model.ipynb
│   ├── 03_tuning_threshold_randomForest.ipynb
│   ├── 04_xgboost.ipynb
│   ├── 05_tuning_threshold_xgboost.ipynb
│   ├── 06_model_comparison.ipynb
│   └── 07_hyperparameter_tuningXGB.ipynb
└── src/__init__.py
```

The notebooks expect `data/train.csv` and `data/test.csv`. Some of the later notebooks read `../data/train/train.csv` instead; place or copy the file there too (see [Known issues](#known-issues-and-limitations)).

## Setup and running

Requirements: Python 3 with Jupyter. The pinned `requirements.txt` includes notebook tooling plus `pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib` and `seaborn`.

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

pip install -r requirements.txt

# download the dataset from Kaggle (link in data/README.md) and put train/test CSV files under data/
jupyter notebook
```

Then open the notebooks in numeric order. `notebooks/04_xgboost.ipynb` saves `../models/xgboost.joblib`; `notebooks/06_model_comparison.ipynb` loads saved encoders and both models, so create a `models/` directory first and run notebooks 02–04 before 06.

## Results recorded in the experiment log

The numbers below are copied from `experiments/experiment_log.md`; they were produced by the notebooks on the author's machine and were not re-run in this documentation pass. Churn is the positive class (1).

| Model | Threshold | Accuracy | Churn precision | Churn recall | Churn F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Random Forest, threshold 0.50 (Exp. 001) | 0.50 | 0.810 | 0.450 | 0.300 | 0.360 | — |
| Random Forest (Exp. 004) | 0.35 | 0.701 | 0.329 | 0.625 | 0.431 | 0.738 |
| XGBoost (Exp. 004) | 0.55 | 0.722 | 0.348 | 0.609 | 0.443 | 0.750 |
| XGBoost randomized search (Exp. 005) | 0.50 | 0.680 | 0.32 | 0.70 | 0.44 | 0.753 |

Additional metrics from Experiment 005: PR-AUC 0.406 and best cross-validation recall@top-30% 0.586. Higher accuracy at the default threshold mostly reflects the majority "stayed" class; lowering the threshold raises churn recall at the cost of precision. Overall accuracy and churn-class recall are the numbers to watch together, since the dataset is imbalanced.

## Known issues and limitations

- **Test-set threshold tuning.** The experiment log itself notes that thresholds were explored on the test data. The reported test metrics are therefore optimistically biased; thresholds should be chosen on a validation split and evaluated once on held-out data.
- **Inconsistent data paths.** Notebooks 06 and 07 read `../data/train/train.csv`, while 01–05 use `../data/train.csv` and `../data/test.csv`. The repository does not contain either layout.
- **Missing `models/` directory.** Several notebooks write to or load from `../models/*.joblib`, but the directory is not created automatically and `.joblib` files are gitignored.
- **No saved final model or test artifact.** Experiment 005 notes that the tuned model should still be saved with a timestamped filename.
- **Notebook-only code.** There is no packaged training/inference script, no automated tests and no CI. `src/` is only an empty package marker.
- **Data provenance.** The dataset is from Kaggle (user `safrin03`); check its license and attribution terms on the Kaggle page (also summarised in `data/README.md`).

## Dataset

**Predictive Analytics for Customer Churn Dataset** — Kaggle, Safrin03: <https://www.kaggle.com/datasets/safrin03/predictive-analytics-for-customer-churn-dataset>. Customer-level records from a subscription content-streaming service with account, billing, viewing and support features and a binary `Churn` target. `data/README.md` documents every column.

## Scope and context

This is an academic / self-study ML project focused on the precision–recall trade-off for churn targeting rather than a production service. No license file is included.
