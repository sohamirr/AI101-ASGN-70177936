# A1 - Breast Cancer Diagnosis

Where the data came from: Loaded programmatically in Python via sklearn.datasets.load_breast_cancer(as_frame=True), originating from the classic UCI Machine Learning Repository / scikit-learn Breast Cancer Wisconsin diagnostic dataset, containing 569 rows and 31 columns. no separate manual download step needed.

Usage: Loaded into a pandas DataFrame to inspect the dataset structure and remap the target column (0 → 1 for malignant [212 cases] and 1 → 0 for benign [357 cases]) so the positive/negative class labels match the modeling setup.
