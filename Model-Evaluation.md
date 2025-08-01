# Model Evaluation

After training the `GradientBoostingClassifier` model, we evaluated its performance using several metrics and visualization tools to ensure its reliability in classifying Higgs boson events.

---

## 1. ROC Curve and AUC Score

The **ROC (Receiver Operating Characteristic) curve** was plotted to analyze the trade-off between true positive rate (TPR) and false positive rate (FPR) across different thresholds.

- The model achieved an **AUC (Area Under Curve)** score of approximately **0.908**, indicating strong discriminative power between signal (`1`) and background (`0`) events.

![ROC Curve](images/roc_curve.png)

> AUC close to 1.0 indicates a high-quality model.  
> In our case, the model performs well despite class imbalance in the dataset.

---

## 2. Confusion Matrix

The confusion matrix illustrates the count of true/false positives and negatives:

|               | Predicted: 0 | Predicted: 1 |
|---------------|--------------|--------------|
| **Actual: 0** | True Negative (TN) | False Positive (FP) |
| **Actual: 1** | False Negative (FN) | True Positive (TP) |

![ROC Curve](images/matrix.png)

The matrix is displayed using `ConfusionMatrixDisplay`, with the labels `"Background (0)"` and `"Signal (1)"`.


---

## 3. Accuracy Score

The model achieved an **accuracy** of:

```bash
Accuracy: 0.8411
```

While accuracy is not always reliable in imbalanced datasets, it still supports the ROC/AUC findings in this case.

---

## 4. Class Imbalance Note

Despite the dataset being **imbalanced**, with more background events than signal, the model performs robustly due to:

- Use of appropriate evaluation metrics (AUC)
- Gradient Boosting’s natural handling of skewed distributions
- Proper data preprocessing and scaling

---

## Conclusion

The model demonstrates strong capability in classifying Higgs boson events.  
Its high AUC and reasonable accuracy, combined with thoughtful preprocessing and tuning, support its effectiveness for downstream use or further deployment.

Next: [Future Work →](./Future-Work)