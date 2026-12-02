# Identifying Key Cellular Features of Breast Tumor Malignancy with Machine Learning

Final project for **BIOL 3340 – Bioinformatics** (UT Arlington, Dr. Jeffrey Demuth) by **Faizah Khan**.

**Research question:** Can machine learning models identify which cellular features best distinguish benign from malignant breast tumors?

**Hypothesis:** Nuclear size (radius, perimeter, area) and contour irregularity (compactness, concavity, concave points) rank highest, and different models broadly agree.

## Summary of findings

- Dataset: Wisconsin Diagnostic Breast Cancer (WDBC), 569 samples, 30 features (357 benign / 212 malignant).
- Four classifiers (Logistic Regression, RBF SVM, Random Forest, KNN) all performed strongly, with no clear winner.
- `concave points_worst` was the only feature in the top 5 of all four models by permutation importance.
- Features are highly correlated (21 of 435 pairs have |r| > 0.9), so rankings differ between models; this does not imply different biology.
- Hypothesis: **partly supported.** Size and contour features carry about 90% of Random Forest importance, but the other methods weight them differently.
- Every model missed 3–4 of the 42 malignant test samples, so recall remains the key weakness.

| Model | CV F1 (5-fold) | Test accuracy | Test recall | Test ROC-AUC | Missed malignant |
|---|---|---|---|---|---|
| Logistic Regression | 0.964 ± 0.021 | 96.5% | 92.9% | 0.996 | 3 |
| SVM (RBF) | 0.961 ± 0.008 | 97.4% | 92.9% | 0.995 | 3 |
| KNN (k=5) | 0.951 ± 0.026 | 95.6% | 90.5% | 0.982 | 4 |
| Random Forest | 0.949 ± 0.021 | 96.5% | 90.5% | 0.994 | 4 |

Held-out test set: 114 samples (42 malignant). One test sample is about 0.9 percentage points of accuracy.

## Repository contents

- `README.md`: this file
- `ai_usage.md`: how AI tools were used
- `requirements.txt`: Python packages
- `data/data.csv`: Kaggle version of the WDBC dataset
- `notebooks/WDBC_Project_Notebook.ipynb`: the full analysis
- `figures/`: figures produced by the notebook
- `report/`: final report and slides

## How to reproduce

1. Open `notebooks/WDBC_Project_Notebook.ipynb` in Google Colab (File > Open notebook > GitHub, or upload it).
2. Upload `data/data.csv` to the Files panel on the left and wait for it to finish.
3. Choose **Runtime > Run all**. Figures are saved to `figures/` and tables to `outputs/`.

The random seed is fixed at 42 for the split, cross-validation, models, and permutation importance. Library versions are printed in Section 1 of the notebook.

## Methods in brief

- 80/20 stratified train/test split (455 train / 114 test).
- `StandardScaler` inside each model pipeline (fit on training data only) for LR, SVM, and KNN.
- Stratified 5-fold cross-validation on the training set, then one final evaluation on the test set. Default hyperparameters, no tuning.
- Metrics: accuracy, precision, recall, F1, ROC-AUC, confusion matrices (malignant = positive class).
- Exploratory PCA fit on training data without labels.
- Feature importance: permutation importance (test set, F1), logistic regression coefficients, Random Forest impurity, rank comparison across models, and feature-family shares.
- Robustness check: the same models with 14 highly correlated features removed (16 features). The list was chosen from feature correlations across the full dataset (labels not used), so it is exploratory.

## Limitations

Small single-source dataset, small test set, strongly correlated features, no external validation, and default hyperparameters. Feature importance shows what the models relied on, not what causes malignancy. These models are not clinically validated and must not be used for diagnosis.

## AI use

ChatGPT, Claude, and Gemini were used for planning, coding help, debugging, and explanation. Public Kaggle notebooks on this dataset were used as references. Details are in [ai_usage.md](ai_usage.md).

## Data and references

- Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
- UCI Machine Learning. (2016). *Breast Cancer Wisconsin (Diagnostic) Data Set* [Data set]. Kaggle. https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data
- Street, W. N., Wolberg, W. H., & Mangasarian, O. L. (1993). Nuclear feature extraction for breast tumor diagnosis. *IS&T/SPIE International Symposium on Electronic Imaging*, 1905, 861–870.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.

The full reference list is in the final report.
