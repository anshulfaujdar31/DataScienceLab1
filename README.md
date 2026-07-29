
# Diabetes Data Preprocessing

## Overview
This project demonstrates basic data preprocessing using the Diabetes dataset in Python. The objective is to inspect the dataset, identify missing or invalid values, and clean the data for further analysis or machine learning.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
The project uses the **diabetes.csv** dataset.

## Steps Performed
1. Imported required libraries.
2. Loaded the dataset using Pandas.
3. Displayed the first and last few records.
4. Checked column names and dataset information.
5. Identified missing values.
6. Checked the distribution of the `Outcome` column.
7. Replaced invalid zero values in the following columns with `NaN`:
   - Glucose
   - BloodPressure
   - SkinThickness
   - Insulin
   - BMI
8. Filled missing values using the median of each respective column.
9. Verified that the dataset no longer contains missing values.

## Learning Outcomes
- Reading CSV files with Pandas.
- Exploring datasets using basic Pandas functions.
- Handling missing and invalid values.
- Data cleaning using median imputation.
- Preparing data for machine learning.

## Author
**Anshul**
