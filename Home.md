# Project Overview

This project focuses on classifying Higgs boson signal events versus background noise using open data from the [HiggsML Challenge](https://www.kaggle.com/c/higgs-boson). Our goal is to build a reliable machine learning model that can distinguish rare particle collision signals (signal events) from typical background events using physicochemical features derived from CERN experiments.

## Objective

To train a classification model that predicts whether a given event is:
- `Signal` (1): a possible Higgs boson event
- `Background` (0): standard model background noise

We aim for high performance in terms of:
- **AUC (Area Under the Curve)**
- **Accuracy**
- **Class balance sensitivity**, especially since the dataset is imbalanced.

## Model Summary

- Algorithm: Gradient Boosting Classifier
- Performance: Achieved over 0.84 accuracy and ~0.91 AUC
- Evaluation: ROC curve, confusion matrix, and cross-validation used
- Dataset: 250,000 events with 30 numerical features, weighted labels

## Dataset Source

This dataset was originally part of a CERN collaboration challenge and is publicly available via Kaggle. It simulates proton-proton collision events based on real experimental parameters.

[See Dataset Description →](./Dataset-Description)

## Repository Contents

- `notebooks/` — Jupyter notebook with full pipeline  
- `data/` — Contains the original CSV file  
- `models/` — Trained model saved in `.joblib` format  
- `README.md` — Project summary and setup  
- `requirements.txt` — All Python dependencies  

---

Next: [Dataset Description →](./Dataset-Description)
