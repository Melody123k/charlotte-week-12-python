# Week 12 Class 3 – Multivariate Exploratory Data Analysis

## Project Purpose

This investigation explores relationships between multiple chemical measurements in the Wine dataset. It examines correlations, compares measurements across three wine classes, and checks how relationships change when the data is grouped by class.

## Dataset Source

The dataset is the Wine dataset from the UCI Machine Learning Repository, accessed through scikit-learn. The supplied CSV file is used without modification.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Reproduce

1. Ensure Python and the required libraries are installed.
2. Keep the dataset in the `03_DATA` folder.
3. Open the Class 3 investigation notebook in `04_LAB`.
4. Run the notebook cells from top to bottom.

## Key Findings

1. Alcohol and color intensity showed a moderate positive overall correlation of 0.55. Within-class correlations ranged from 0.27 to 0.41.
2. Flavanoids and total phenols showed a strong overall positive correlation of 0.86. The relationship was weaker in Class 2, with a correlation of 0.24.
3. Class 0 had the highest average alcohol measurement (13.74) and flavanoids (2.98), while Class 2 had the highest average color intensity (7.40).

## Limitations

1. The dataset contains 178 samples and may not represent all wine populations.
2. Correlation indicates association, not causation. Other variables and class differences may influence the observed patterns.

## Next Investigative Question

What other chemical measurements could help explain the differences between the three wine classes?

## Academic Note

This project is an exploratory data analysis exercise. Findings describe patterns in the supplied dataset and should not be interpreted as causal or clinical conclusions.