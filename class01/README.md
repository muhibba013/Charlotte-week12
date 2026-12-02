# Week 12 Class 1 — Independent EDA: Wine Chemistry

## Project Overview

This project investigates chemical measurements from 178 wine samples using Exploratory Data Analysis (EDA).

The objective is to understand the distribution of selected measurements, explore relationships between variables, and compare flavanoids measurements across three wine target classes.

This is a descriptive investigation. No predictive modelling or causal claims are made.

## Research Questions

1. What is the distribution of alcohol measurements across the 178 wine samples?
2. Is there an observable relationship between alcohol and malic acid measurements?
3. How does the distribution of flavanoids measurements differ across the three target classes?

## Dataset and Provenance

- Source: UCI Wine dataset.
- Original source: https://archive.ics.uci.edu/dataset/109/wine
- Records: 178 wine samples.
- Columns: 15.
- Unit of observation: One wine sample.
- `sample_id` is a generated identifier.
- The analytical measurements were not numerically edited.

## Data Quality Audit

The investigation checked:

- Dataset dimensions and data types.
- Missing values.
- Duplicate sample IDs and complete rows.
- Negative measurement values.
- Target class distribution.
- Potential outliers using the IQR method.

No missing values, duplicate sample IDs, duplicate complete rows or negative measurement values were found.

Potential IQR outliers were identified in some measurement columns. They were retained because an IQR flag does not automatically indicate an error.

## Key Findings

### 1. Alcohol distribution

- Mean: 13.001
- Median: 13.050
- Standard deviation: 0.812
- Range: 11.03–14.83

### 2. Alcohol and malic acid

The Pearson correlation coefficient was 0.094, indicating a very weak positive linear association.

### 3. Flavanoids across wine classes

- Class 0 mean: 2.982
- Class 1 mean: 2.081
- Class 2 mean: 0.781

These are descriptive differences within the available dataset.

## Visualisations

Three plots were produced:

1. Histogram of alcohol measurements.
2. Scatter plot of alcohol and malic acid.
3. Box plot of flavanoids across wine classes.

## Tools and Dependencies

- Python 3.11
- pandas
- NumPy
- Matplotlib
- JupyterLab

Install dependencies:

```bash
python -m pip install pandas numpy matplotlib jupyterlab
```

Run the notebook from top to bottom using the Week 12 Python environment.

## Limitations

- Findings describe only the available 178 samples.
- Measurement units are not specified in the supplied provenance document.
- Correlation does not establish causation.
- Target class identities are not interpreted beyond their numeric labels.
- Further investigation and statistical testing would be required to support broader conclusions.

## GitHub Submission

Branch: `feature/week12-class01-eda`

Commit message: `feat: investigate wine data for class 1`

The work will be submitted through a Pull Request to my own `main` branch for review.
