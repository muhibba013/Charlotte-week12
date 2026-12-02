# Week 12 Class 2 – Independent EDA Investigation

## 1. Investigation Questions

### Univariate Analysis
1. How is the BMI (`bmi`) variable distributed across the 442 observations?
2. How does the diabetes progression measure (`target`) vary across the observations?

### Bivariate Analysis
3. Does BMI (`bmi`) appear to have an association with the target variable?
4. Does blood pressure (`bp`) appear to have an association with the target variable?

## 2. Dataset

**Source:** Scikit-learn Diabetes Dataset (`load_diabetes`), supplied as a public educational research dataset.

- Number of observations: 442
- Number of columns: 11
- Predictors: Already standardised
- Target: Quantitative diabetes progression measure
- Missing values: 0
- Duplicate rows: 0

The dataset was loaded from `diabetes_PUBLIC_unmodified.csv`. No modifications were made to the original dataset.

This investigation is exploratory and educational. It does not provide medical advice or establish causal relationships.

## 3. Findings with Evidence

1. **BMI distribution:** BMI had a mean of approximately 0.0000 and a standard deviation of 0.0476. Values ranged from -0.0903 to 0.1706. The histogram and boxplot show the distribution of the standardised BMI values.

2. **Target distribution:** The target variable had a mean of 152.13 and a median of 140.50, with values ranging from 25 to 346. The histogram and boxplot illustrate its distribution and spread.

3. **Bivariate relationships:** BMI had a positive Pearson correlation of 0.5865 with the target, while blood pressure had a positive Pearson correlation of 0.4415. Their Spearman correlations were 0.5614 and 0.4162 respectively. The scatterplots illustrate these positive associations.

## 4. Limitations

1. The dataset contains 442 observations, which may limit how broadly the observed patterns can be generalised.
2. The analysis is exploratory and observational. Correlation does not establish causation, and the findings should not be interpreted as clinical evidence or medical advice.

## 5. How to Run

1. Clone the repository.
2. Install the required dependencies:

   `python -m pip install -r class02/04_LAB/requirements.txt`

3. Open `class02/04_LAB/student_eda_STARTER.ipynb` in VS Code or Jupyter Notebook.
4. Select the appropriate Python environment.
5. Run all notebook cells from top to bottom.

## 6. Pull Request

- Source branch: `feature/week12-class02-distributions`
- Target branch: `main`
- PR link: To be added after submission.
