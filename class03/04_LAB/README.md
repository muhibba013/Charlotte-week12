# Week 12 Class 3 — Investigation

## Analytical question

How do selected chemical properties of wine relate to one another, and how do these relationships vary across the three wine classes?

## Data source, version and licence

This investigation uses `wine_UCI_sklearn_PUBLIC_unmodified.csv`, containing 178 observations from the public Wine dataset provided by `sklearn.datasets.load_wine`.

The dataset contains 13 numeric chemical predictors and one `class_label` column. The class label identifies the wine class; it is not a continuous chemical measurement.

Source: https://scikit-learn.org/stable/datasets/toy_dataset.html

The dataset is used for educational analysis. Refer to the source documentation for dataset details and licensing information.

The accompanying `retail_multivariate_SYNTHETIC.csv` is a Charlotte Project instructional dataset containing 120 simulated transactions. It is not genuine sales data.

## Steps to reproduce

1. Open a terminal in the repository.
2. Install the required packages:

   `python -m pip install -r requirements.txt`

3. Open `Class3_Multivariate_Lab_COMPLETED.ipynb` in Jupyter.
4. Run the notebook cells in order from the `class03/04_LAB` directory.
5. Ensure the Wine dataset is available at `class03/03_DATA/wine_UCI_sklearn_PUBLIC_unmodified.csv`.

## Evidence-backed findings

1. The strongest correlation among the selected features was between flavanoids and total phenols, with a Pearson correlation of approximately **0.865**, indicating a strong positive linear association.
2. Alcohol and color intensity showed a moderate positive correlation of approximately **0.546** across all observations.
3. The relationships varied when examined within individual wine classes. For example, the flavanoids–total phenols correlation was approximately 0.804 in class 0, 0.771 in class 1, and 0.239 in class 2. This shows why overall patterns should also be examined by group.

The dataset contained 178 rows, no missing values, and no duplicate rows. The class distribution was 59 observations in class 0, 71 in class 1, and 48 in class 2.

## Limitations and alternative explanations

- Correlation does not establish causation.
- The dataset is relatively small and is used here for educational exploratory analysis.
- The class labels represent categories, not measured chemical quantities.
- Overall correlations can differ from within-class correlations because the groups have different distributions.
- The findings may not generalise to other wine samples or populations.
- Measurement conditions, sampling, and other variables may influence the observed relationships.

## AWS scenario reflection

In a real data analytics workflow, the original dataset and processed outputs could be stored in Amazon S3 as part of a data lake. Separate folders or prefixes could organise raw, processed, and analysis-ready data.

Versioning and appropriate access controls would help protect source data and support reproducibility. Lifecycle policies could move older data to lower-cost storage classes where appropriate. These are proposed design considerations; no AWS deployment was performed as part of this notebook investigation.

## GitHub Pull Request URL

To be added after PR creation.
