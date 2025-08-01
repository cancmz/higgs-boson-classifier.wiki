# Model Training

The classification model was developed using the `GradientBoostingClassifier` from `scikit-learn`, which is well-suited for handling structured data and imbalanced class distributions, as in this case.

## Hyperparameter Tuning

To find the optimal configuration, **16 different combinations** of the following hyperparameters were evaluated:

- `learning_rate`: Controls the contribution of each tree to the final model  
- `max_depth`: Limits the depth of each decision tree to prevent overfitting  
- `n_estimators`: Determines the number of boosting stages  
- `subsample`: Specifies the fraction of samples used for training each base learner

Each configuration was trained and evaluated using the **AUC (Area Under Curve)** metric on a held-out validation set.  
This metric was chosen because it captures the trade-off between true positives and false positives, which is critical in high-energy physics applications where class imbalance is present.

### Best Model Configuration

```python
GradientBoostingClassifier(
    learning_rate=0.1,
    max_depth=5,
    n_estimators=200,
    subsample=0.8,
    random_state=42
)
```

This configuration provided a strong balance between complexity and generalization, achieving high accuracy and AUC without overfitting.

## Training Setup

- **Input**: 30 normalized numerical features  
- **Target**: Binary label (`1` for signal, `0` for background)  
- **Scaler**: `StandardScaler` was applied to ensure all features have zero mean and unit variance  
- **Train-Test Split**: 80% training, 20% testing, stratified on the target variable

## Output

The trained model was serialized using the `joblib` library and saved to the `models/` directory as:

```
models/higgs_classifier.joblib
```

This ensures reproducibility and enables the model to be reused for future inference or integration.

Next: [Modeling Pipeline →](./Modeling-Pipeline)
