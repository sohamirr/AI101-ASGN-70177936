# AI101-ASGN-70177936

This repository contains the notebooks and outputs for my Introduction to Artificial Intelligence assignment, organized across three tasks (A1, B3, and C2). Each task has its own notebook and generated artifacts, while this README gives a quick overview of the whole assignment and where the data comes from.

B3 — Data Exploration & Visualization (Women's E-Commerce Dataset): Explores the Women's E-Commerce dataset using summary statistics and visualizations to inspect customer/review fields, ratings, and distributions.

 # A1 (Breast Cancer Dataset):

Source: Loaded dataset (569 rows, 31 columns) in Python and  directly in Python via sklearn.datasets.load_breast_cancer(as_frame=True) (originally from the UCI Breast Cancer Wisconsin diagnostic dataset)—no manual download required. Sets up binary target labels (1 for malignant [212 cases], 0 for benign [357 cases]) for modeling.

 # B3 (Women's E-Commerce Dataset):

Source: Uses the Women's E-Commerce Clothing Reviews dataset. Downloaded the CSV file from Kaggle and passed its Google Colab file path into the notebook to load and use the dataset.

Usage: Used to explore distributions, summary statistics, and visual patterns across the dataset's features and reviews.

 # C2 (BBC XSum Dataset):

Source: Downloaded programmatically from Hugging Face (EdinburghNLP/xsum) when running the notebook, then subsampled (seed = 42) into 20,000 train, 1,000 validation, and 1,000 test articles.

Usage: Used to compute corpus and length/novelty statistics, train and evaluate the Lead-1 baseline, GRU + Bahdanau Attention model, and flan-t5-small model, and save plots, checkpoints, and C2_results.json.

# How to Run
Open the notebook for the task you want to run (A1, B3, or C2) in Jupyter Notebook or VS Code.

Run the cells in order—datasets are loaded/fetched automatically inside the notebooks (scikit-learn for A1/B3 and Hugging Face datasets for C2).

Check each task's folder or output directory for generated charts, checkpoints, and results.
