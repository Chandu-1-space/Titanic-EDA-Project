# Titanic Dataset — Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset to understand passenger characteristics, identify missing values, analyze survival patterns, and discover relationships between different variables.

## Objectives
- Understand the structure of the Titanic dataset.
- Identify and handle missing values.
- Perform statistical analysis.
- Analyze passenger survival patterns.
- Detect possible outliers.
- Create meaningful visualizations.
- Generate an automated HTML profiling report.

## Technologies Used
- Python 3.11
- Pandas
- NumPy
- Matplotlib
- Seaborn
- YData Profiling
- Jupyter Notebook
- Visual Studio Code

## Project Structure

```text
Titanic-EDA-Project/
├── dataset/
│   └── train.csv
├── insights/
│   └── insights_summary.md
├── notebooks/
│   └── Titanic_EDA.ipynb
├── reports/
│   └── report.html
├── requirements.txt
└── README.md
```

## Dataset
The Titanic dataset contains 891 passenger records and 12 original columns.

## Data Cleaning
- Filled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Removed Cabin because it contained a high percentage of missing values.
- Created additional features: AgeGroup, FamilySize, and FamilyCategory.

## Analysis Performed
1. Dataset overview and structure.
2. Missing-value analysis.
3. Descriptive statistics.
4. Survival analysis.
5. Gender-based survival analysis.
6. Passenger-class analysis.
7. Age distribution and survival analysis.
8. Family-size analysis.
9. Fare distribution and outlier detection.
10. Correlation analysis.
11. Combined gender and passenger-class analysis.

## Key Findings
- Overall survival rate was 38.38%.
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than third-class passengers.
- Small-family passengers had a higher survival rate than passengers travelling alone or in large families.
- Fare analysis identified 116 possible outliers.

## Project Deliverables
- Jupyter Notebook: `notebooks/Titanic_EDA.ipynb`
- HTML Profiling Report: `reports/report.html`
- Insights Summary: `insights/insights_summary.md`

## How to Run

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Create and activate a Python virtual environment.
4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Open the notebook:

```bash
jupyter notebook
```

6. Select `notebooks/Titanic_EDA.ipynb` and run the cells.

## Conclusion
This project demonstrates how EDA techniques can be used to clean, analyze, visualize, and understand a real-world dataset using Python.

**Note:** The findings describe associations in the Titanic dataset and do not establish causation.

## Author
B.Tech — Artificial Intelligence and Data Science
