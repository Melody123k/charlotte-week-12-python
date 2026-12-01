# Week 12 Class 2 EDA

## Questions
- **Univariate 1:** How are BMI values distributed across the dataset?
- **Univariate 2:** How are target values distributed across the dataset?
- **Bivariate 1:** What relationship exists between BMI and target?
- **Bivariate 2:** What relationship exists between blood pressure (bp) and target?

## Dataset
Source: scikit-learn diabetes (`load_diabetes`), public educational research data, predictors already standardised.

The dataset contains 442 records and 11 columns. The analysis uses the original dataset without modifying it. No causal or clinical interpretation is made.

## Findings with evidence
1. BMI and target have a positive Pearson correlation of approximately **0.586**, indicating a moderate positive association.
2. Blood pressure and target have a positive Pearson correlation of approximately **0.441**, indicating a positive association.
3. BMI has a stronger positive correlation with target than blood pressure does in this dataset.

## Limitations
1. Correlation shows association, not cause and effect.
2. The findings are limited to this dataset and may not represent every population or situation.

## How to run
Run `python -m pip install -r requirements.txt`, then open the notebook in VS Code/Jupyter using the kernel from the project environment. Run all cells from top to bottom.

## Pull request
Paste your PR link here after creating your pull request.