## HR Employee Attrition Analysis 

## Project Overview
This project analyzes employee attrition using Python and Machine Learning. The objective is to identify factors associated with employees leaving an organization and understand employee attrition patterns.

## Problem Statement
What factors are most associated with employee attrition in this dataset?

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Loaded the HR Employee Attrition dataset using Pandas.
2. Explored the dataset using head(), info(), shape and dtypes.
3. Checked missing values and duplicate records.
4. Performed Exploratory Data Analysis (EDA).
5. Analyzed overtime and monthly income in relation to attrition.
6. Removed unnecessary columns.
7. Applied One-Hot Encoding to categorical variables.
8. Divided the dataset into training and testing sets (80:20).
9. Built Logistic Regression and Random Forest models.
10. Evaluated models using accuracy, precision, recall, F1-score and classification reports.
11. Analyzed feature importance using Random Forest.

## Dataset Information
- Total Records: 1,470
- Original Features: 35
- Missing Values: 0
- Duplicate Records: 0
- Target Variable: Attrition

## Machine Learning Models & Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 87.76% |
| Random Forest | 87.76% |

Logistic Regression achieved 44% recall for attrition cases, while Random Forest achieved 10% recall.

## Key Findings

- Employees working overtime had a higher attrition rate (30.53%) compared with employees not working overtime (10.44%).
- Employees who left had a lower average monthly income (₹4,787) than employees who stayed (₹6,833).
- MonthlyIncome, OverTime, Age, DailyRate and MonthlyRate were among the important features identified by Random Forest.

## Project Files
- HR Employee Attrition Analysis Notebook (.ipynb)
- HR Employee Attrition Dataset (.csv)

## Conclusion
This project helped identify patterns and factors associated with employee attrition using Exploratory Data Analysis and Machine Learning. Both models achieved approximately 88% accuracy, but Logistic Regression performed better at identifying actual attrition cases based on recall.

## Author
Shrushti Kulkarni
