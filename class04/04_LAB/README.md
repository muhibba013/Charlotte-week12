# Week 12 Class 4 — Independent Energy EDA

**Charlotte Project | Time-Series EDA and Project 1 Kickoff**

## 1. Purpose

This investigation explores a simulated energy-production dataset to examine daily production trends, operational status, selected performance indicators, and relationships between operational variables.

The analysis also introduces Project 1, a proposed Well Performance and Non-Productive Time (NPT) Dashboard.

## 2. Analytical Questions

- How does daily oil production change across individual wells?
- What are the recorded RUN and DOWN observation counts?
- How do average RUN-day oil production and water cut differ between wells?
- Is choke percentage associated with oil production?
- What limitations affect the interpretation of these results?

## 3. Data Source and Provenance

The analysis uses:

`../03_DATA/production_operations_case_SYNTHETIC.csv`

The dataset was generated for educational purposes and contains simulated well identifiers, production measurements, and operating statuses.

**It is not authentic Equinor Volve field data.**

The accompanying provenance document provides information about the synthetic data and authentic Volve access.

Authentic source links:

- [Equinor Volve Data Sharing](https://www.equinor.com/energy/volve-data-sharing)
- [Volve standardized production dataset](https://zenodo.org/records/24270845)

The authentic production-only dataset was not bundled with this exercise.

## 4. Steps to Reproduce

### Requirements

Python 3.10 or later is recommended.

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### Run the Notebook

Open the completed notebook from this directory:

`Class4_Energy_EDA_COMPLETED.ipynb`

Run all cells sequentially.

## 5. Methods

The investigation includes:

1. Dataset structure and data-type inspection.
2. Missing-value and duplicate checks.
3. Well-date key validation.
4. Daily production trend visualization by well.
5. RUN versus DOWN observation comparison.
6. Average RUN-day oil production calculation.
7. Mean daily and weighted water cut calculation.
8. Choke percentage and oil production association analysis.
9. Comprehensive per-well operational KPI comparison.

## 6. Evidence-Based Findings

The synthetic dataset contains **120 observations across four wells**, covering 1 February 2026 to 2 March 2026.

### Operating Status

- RUN observations: **116 (96.67%)**
- DOWN observations: **4 (3.33%)**

W-ALPHA and W-CHARLIE recorded no DOWN observations. W-BRAVO and W-DELTA each recorded two DOWN observations.

### Average RUN-Day Oil Production

- Highest: **W-ALPHA — 847.72 bpd**
- Lowest: **W-DELTA — 430.59 bpd**

### Water Cut

- Highest mean daily water cut: **W-DELTA — 23.50%**
- Highest weighted water cut: **W-DELTA — 23.54%**
- Lowest mean daily water cut: **W-ALPHA — 13.80%**

The results demonstrate differences in production and water-cut patterns across the four simulated wells.

The choke percentage and oil production association is explored using Pearson and Spearman correlation in the notebook. These associations do not establish causation.

## 7. Limitations

- The dataset is synthetic and does not represent verified field observations.
- Missing operational measurements may affect comparisons.
- DOWN status represents a simulated shutdown, not a verified equipment failure.
- No independently validated failure taxonomy or root-cause records are supplied.
- Correlation does not establish causation.
- The production-only Volve release does not automatically include all operational variables required for NPT analysis.

The available evidence is insufficient to establish actual Volve production performance or verified operational failures.

## 8. Project 1 Charter

See [Project 1 Charter](PROJECT1_CHARTER.md).

The charter proposes a Well Performance and NPT Dashboard and identifies the proposed data requirements, KPIs, constraints, and milestones.

## 9. AWS Scenario Reflection

A potential cloud-based architecture could use:

- Amazon S3 for storage.
- AWS Glue for data cataloguing.
- Amazon Athena for querying.
- Amazon QuickSight for visualization.

This is a proposed architecture, not a deployed system.

## 10. GitHub Pull Request

To be updated after submission.