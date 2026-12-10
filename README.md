# Oasis Infobyte Internship – Task 3: Data Cleaning

## Project Overview
This project focuses on cleaning and preprocessing a dirty Cafe Sales dataset using Python and Pandas. The objective was to improve data quality, handle missing and invalid values, correct inconsistencies, and prepare the dataset for further analysis.

## Dataset
- **Dataset:** Cafe Sales – Dirty Data for Cleaning Training
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **Original Records:** 10,000
- **Original Columns:** 8

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning Steps
1. Loaded and inspected the dataset.
2. Identified missing values and invalid entries (`ERROR`, `UNKNOWN`).
3. Converted numeric columns into appropriate data types.
4. Converted Transaction Date into datetime format.
5. Filled missing Quantity and Price Per Unit values using median imputation.
6. Recovered missing Total Spent values using Quantity × Price Per Unit.
7. Filled missing Item values using the mode.
8. Replaced missing Payment Method and Location values with `Not Provided`.
9. Retained 460 missing transaction dates as `NaT` rather than inventing dates.
10. Checked duplicate records and numeric values.
11. Identified and corrected 733 inconsistent Total Spent records using Quantity × Price Per Unit.
12. Exported the cleaned dataset as a CSV file.

## Visualizations
- Missing Values Before vs After Cleaning
- Distribution of Transaction Quantity
- Payment Method Distribution

## Cleaning Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 10,000 | 10,000 |
| Total Columns | 8 | 8 |
| Missing/Invalid Values | 10,082 | 460 |
| Duplicate Rows | 0 | 0 |
| Inconsistent Total Spent Records | 733 | 0 |

## Important Notes
- The 460 missing transaction dates were intentionally retained because their actual dates could not be determined.
- Missing numeric values were imputed using available data.
- The 733 inconsistent Total Spent values were recalculated. These are calculated corrections, not independently verified receipt amounts.

## Project Files
- `Oasis_Infobyte_Task3_Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process and visualizations.
- `Oasis_Infobyte_Task3_Cleaned_Data.csv` – Cleaned dataset.

## Conclusion
The project improved the overall quality and consistency of the Cafe Sales dataset. The cleaned data is now better prepared for further exploratory data analysis and reporting.

## Author
**Mohammad Nafees**

Data Analytics Intern – Oasis Infobyte
