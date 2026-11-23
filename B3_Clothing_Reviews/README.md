# Task B3: Multi-Class Star Rating Prediction on Women's Clothing E-Commerce Reviews

## Overview
This project builds and evaluates supervised multi-class classification pipelines to predict **1–5 star customer ratings** on the **Women's Clothing E-Commerce Reviews** dataset. Because customer reviews combine unstructured text (titles and review bodies) with structured product and demographic metadata, the pipeline integrates TF-IDF text representations with categorical and numerical features, addresses severe class imbalance toward 4- and 5-star ratings, and compares linear, ensemble, and gradient-boosted classifiers alongside a 3-class sentiment collapse.

---

## Dataset & Splits
- **Source:** `Womens Clothing E-Commerce Reviews.csv` (`22,641` valid rows after cleaning)
- **Target Variable:** `Rating` (`1`, `2`, `3`, `4`, `5` stars)
- **Stratified Splits (70% / 15% / 15%):**
  - **Train:** `15,848` reviews
  - **Validation:** `3,396` reviews
  - **Test:** `3,397` reviews

---

## Feature Engineering & Preprocessing
A unified `ColumnTransformer` preprocessing pipeline combines:
1. **Text Features (`Title` + `Review Text`):**
   - Concatenated and vectorized with **TF-IDF** (unigrams/bigrams) to capture sentiment-bearing phrases and product feedback.
2. **Categorical Metadata (`Division Name`, `Department Name`, `Class Name`):**
   - Imputed and **One-Hot Encoded** (`handle_unknown="ignore"`).
3. **Numerical Metadata (`Age`, `Positive Feedback Count`):**
   - Median-imputed and standardized (`StandardScaler`).

---

## Models Evaluated & Tuning
Models are tuned on the validation split (`3,396` samples) optimizing for **Macro-F1**, comparing unweighted (`class_weight=None`) and class-balanced (`class_weight="balanced"`) configurations to counteract majority-class skew:
- **Logistic Regression (`LogReg`):** Regularization parameter $C \in \{0.1, 1.0, 3.0\}$
- **Linear Support Vector Classifier (`LinearSVC`):** Regularization parameter $C \in \{0.1, 1.0\}$
- **Random Forest (`RandomForest`):** Leaf size `min_samples_leaf` $\in \{1, 3\}$
- **LightGBM (`LGBMClassifier`):** Tree complexity `num_leaves` $\in \{15, 31\}$

---

## Evaluation, Ablation & Outputs
- **Primary 5-Class Metrics (Test Set):** Accuracy, Macro-F1, Weighted-F1, Ordinal Mean Absolute Error (MAE), and per-class recall (1–5 stars).
- **Feature Ablation:** Evaluates performance drops when removing text vs. structured metadata features.
- **3-Class Sentiment Collapse:** Maps ratings `{1, 2} -> Negative`, `{3} -> Neutral`, `{4, 5} -> Positive` to compare coarse sentiment separability against fine-grained 5-star prediction.

### Generated Artifacts
```text
├── B3_notebook.ipynb            # Complete 6-cell classification & ablation pipeline
├── figures/
│   ├── B3_eda.png               # Rating distribution & exploratory data plots
│   └── B3_confusion.png         # Best 5-class test set confusion matrix
└── outputs/
    └── B3_results.json          # Validation table, test metrics, ablation & 3-class results
