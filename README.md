# CleanSight
### Automated Data Cleaning & Quality Analysis

![Python](https://img.shields.io/badge/Python-3-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-013243?logo=numpy)
![Tests](https://img.shields.io/badge/Tests-6%20Passed-brightgreen)

## Overview

CleanSight is a Python-based data cleaning and quality analysis
application designed to transform raw CSV datasets into
structured, consistent, and analysis-ready data.

The project was developed as a final project for Harvard's
CS50 Introduction to Programming with Python (CS50P).


## Key Features

- CSV Data Import
- Exploratory Data Analysis
- Missing Values Detection and Imputation
- Duplicate Record Removal
- Text Normalization
- Outlier Detection using IQR
- Date Standardization
- Automated Data Visualization
- PDF Report Generation
- Cleaned Dataset Export

## Data Quality Results

| Metric | Before Cleaning | After Cleaning |
|--------|-----------------|----------------|
| Total Rows | 7 | 6 |
| Missing Values | 2 | 0 |
| Duplicate Rows | 1 | 0 |
| Data Completeness | 95.24% | 100% |

## Data Cleaning Techniques

| Technique | Application |
|-----------|-------------|
| Mean Imputation | Missing Age Values |
| Median Imputation | Missing Salary Values |
| IQR Method | Outlier Detection |
| Regex | Text Normalization |
| Pandas Datetime | Date Standardization |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- FPDF2
- Pytest

## Testing

All six automated unit tests passed successfully.

## Future Improvements

- Interactive Streamlit Dashboard
- Excel File Support
- SQL Database Integration
- Advanced Statistical Analysis

## Academic Context

This repository showcases the project's features,
methodology, and results without publishing the
original course submission source code.

## Author

**Asim Adel Almatrafi**

Data Science Student

[GitHub Profile](https://github.com/AsimALmatrafi)
