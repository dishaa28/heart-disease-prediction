# Heart Disease Prediction — Clinical ML

Binary classification of heart-disease risk from clinical features, built as a
full model-selection study rather than a single-model demo.

## Approach

- EDA with clinical-feature distributions split by outcome and explicit
  missing-value decisions
- **Seven models compared** under cross-validation: Logistic Regression, KNN,
  SVM, Decision Tree, Random Forest, XGBoost, and Naive Bayes
- Hyperparameter tuning on the leaders; evaluation centered on ROC-AUC
  (class balance and clinical cost of false negatives make accuracy
  insufficient)
- **SHAP explainability** to surface which clinical factors drive high-risk
  predictions — turning the model into patient-profile insight

## Result

**Best model: 94.84% ROC-AUC**, with SHAP identifying the dominant risk
drivers among the clinical features.

## Contents

| File | Description |
|---|---|
| `heart_disease_prediction.ipynb` | Full notebook with rendered outputs (EDA, model comparison, SHAP plots) |

> Dataset: public, anonymized clinical dataset; source and loading steps are
> stated in the notebook.

## Tools

Python · pandas · scikit-learn · XGBoost · SHAP · matplotlib/seaborn
