# Seismic Bumps Classification

This project builds and evaluates machine learning models for an imbalanced binary classification problem using the **Seismic Bumps** dataset. The goal is to predict hazardous seismic bumps in a mining environment, where the positive class is rare and false negatives are especially important.

## Project Overview

The dataset contains measurements related to seismic activity in mines. The target variable is `class`:

- `0` — no hazardous seismic bump
- `1` — hazardous seismic bump

The main challenge is strong class imbalance: the positive class represents only a small share of all observations. Because of this, the project does not rely only on accuracy. Instead, it focuses on metrics that better reflect minority-class detection.

## Main Objectives

- Explore the dataset using descriptive statistics and visualizations.
- Prepare the data for machine learning using preprocessing pipelines.
- Train and compare several classification models.
- Evaluate model performance on the original and balanced training distributions.
- Compare standard models with cost-sensitive and stronger experimental models.
- Select a final model based on recall, F1-score, false negatives, and overall practical usefulness.

## Models Used

The main models include:

- Logistic Regression
- Random Forest
- Gradient Boosting

Additional experimental models include:

- Extra Trees
- Hist Gradient Boosting
- AdaBoost
- RBF SVM

## Evaluation Metrics

The project uses several metrics because accuracy alone is misleading for imbalanced classification:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- False positives and false negatives
- ROC-AUC
- PR-AUC

Special attention is given to **recall** and **false negatives**, because missing a hazardous seismic event may be more serious than producing a false alarm.

## Final Result

The final selected model is **Balanced Gradient Boosting**. It provides the best practical balance between detecting hazardous cases and keeping false positives at a reasonable level.

The stronger experimental models did not improve the final result. AdaBoost achieved higher recall, but produced too many false positives and had a lower F1-score than the final model.

## Repository Structure

```text
.
├── seismic_bumps_classification(6).ipynb   # Main project notebook
├── README.md                               # Project description
└── requirements.txt                        # Required Python packages
```

## How to Run

1. Clone this repository or download the files.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook "seismic_bumps_classification(6).ipynb"
```

4. Run all cells from top to bottom.

The notebook tries to load the dataset from a local file named `seismic-bumps.csv` first. If the file is not available locally, it loads the dataset from an online source.

## Dataset Source

The project uses the Seismic Bumps dataset available through DataHub / public dataset repositories.

Main dataset URL used in the notebook:

```text
https://datahub.io/core/seismic-bumps/_r/-/data/seismic-bumps.csv
```

## Notes

This project was prepared as a student machine learning classification project. The focus is not only on achieving the highest possible metric, but also on explaining why specific metrics matter in an imbalanced classification setting.
