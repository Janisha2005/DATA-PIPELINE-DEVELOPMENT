# Data Pipeline Development: Credit Data Preprocessing

A data-preparation task demonstrating a reusable Scikit-learn preprocessing workflow on German credit data.

## Objective

Prepare numerical and categorical data consistently so that it can be used for downstream analysis or machine learning.

## Pipeline

- Numerical columns: median imputation followed by standardisation.
- Categorical columns: most-frequent imputation followed by one-hot encoding.
- ColumnTransformer: applies the appropriate transformations to each column group.
- Output: converts the transformed result into a tabular representation and exports the processed data as CSV.

## Tools

Python, Pandas, Scikit-learn, Jupyter Notebook.

## Files

- [Task 1.ipynb](./Task%201.ipynb) — preprocessing workflow.
- [german_credit_data.csv](./german_credit_data.csv) — input dataset.

## Internship Context

CODTECH IT Solutions · Data Science Internship  
Duration recorded in the internship materials: 12 December 2024 – 12 January 2025.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha)
