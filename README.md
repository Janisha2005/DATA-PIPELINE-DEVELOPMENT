# German Credit Data — Preprocessing Pipeline

A data-preparation project that demonstrates numerical and categorical preprocessing with Scikit-learn. The notebook uses the German Credit dataset and exports a transformed table for downstream analysis or modelling.

## Objective

Build a repeatable preprocessing workflow for mixed-type tabular data, including missing-value imputation, numerical scaling, and categorical encoding.

## Dataset

- File: `german_credit_data.csv`
- Target column: `Risk`
- Numerical features: `Age`, `Credit amount`, and `Duration`
- Categorical features: `Sex`, `Housing`, `Saving accounts`, `Checking account`, and `Purpose`

The source CSV is included in this repository.

## Preprocessing design

The notebook defines a Scikit-learn `ColumnTransformer` with two pipelines:

**Numerical columns**
- Median imputation using `SimpleImputer`.
- Standardisation using `StandardScaler`.

**Categorical columns**
- Most-frequent-value imputation.
- One-hot encoding with `handle_unknown='ignore'`.

The transformed features are assembled into a DataFrame, the `Risk` target is appended, and the output is written to `cleaned_german_credit_data.csv`.

## Important validation note

The notebook currently fits the preprocessing transformer on the full feature dataset before exporting the transformed table. It does not create a train/test split before fitting the imputer, scaler, and encoder. If this output is later used to evaluate a predictive model, preprocessing statistics can leak information from the eventual test set.

For model evaluation, split the data first and fit the preprocessing pipeline only on the training partition; use the fitted transformer to transform validation/test data. The exported file should therefore be treated as a preprocessing demonstration, not a leakage-safe model-evaluation dataset.

## Run locally

```bash
git clone https://github.com/Janisha2005/DATA-PIPELINE-DEVELOPMENT.git
cd DATA-PIPELINE-DEVELOPMENT
python -m venv .venv
# Activate the environment, then:
pip install pandas scikit-learn jupyter
jupyter notebook
```

Open `Task 1.ipynb` and run the cells in order. The notebook reads `german_credit_data.csv` from the repository root.

## Technology

Python, Pandas, Scikit-learn, SimpleImputer, StandardScaler, OneHotEncoder, ColumnTransformer, Pipeline, and Jupyter Notebook.

## Limitations

- The notebook is a preprocessing exercise; it does not train or evaluate a classification model.
- The current full-dataset fitting order must be changed before using the transformed data for unbiased holdout evaluation.
- One-hot encoded feature columns depend on the categories present when the transformer is fitted.
- The output CSV is generated when the notebook is run; it is not a separately maintained source of truth.

## Internship context

CODTECH IT Solutions · Data Science Internship.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha)
