## Overview
This repo walks you through an end-to-end, class-imbalance aware workflow for credit-card fraud detection on the classic PCA-anonymized dataset (Sept 2013, 2 days of European transactions). It emphasizes Area Under the Precision–Recall Curve (AUPRC), which is preferred over accuracy for extreme imbalance.
## Dataset
Kaggle Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud/data
## Results
- AUPRC vs Baseline:
The dashed baseline on the PR plot equals fraud prevalence (~0.00172). A useful model’s PR curve should sit well above this line.
- AUROC: Can look good even with poor precision at practical thresholds; use it as a secondary metric.
- Threshold selection:
  - Default is max-F1 (balanced precision/recall).
  - In production, pick a threshold by cost (FNs vs FPs), alert budget (e.g., max 200/day), or precision/recall targets.