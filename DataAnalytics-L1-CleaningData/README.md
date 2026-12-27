# Data Cleaning – Cafe Sales Dataset

## Oasis Infobyte Data Analytics Internship
**Level 1 – Task 3**

### Project Overview
This project focuses on cleaning a deliberately messy Cafe Sales dataset using Python and Pandas. The objective is to transform raw data into a clean and analysis-ready dataset.

### Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### Data Cleaning Steps
1. Loaded and inspected the raw dataset.
2. Generated a data quality report.
3. Identified missing and invalid values.
4. Replaced ERROR and UNKNOWN values with missing values.
5. Handled missing numerical values using median imputation.
6. Handled missing categorical values using mode imputation.
7. Recalculated Total Spent using Quantity × Price Per Unit.
8. Converted the transaction date into datetime format.
9. Corrected data types.
10. Checked and removed duplicate records.
11. Detected outliers using the IQR method.
12. Generated a before-and-after data quality report.
13. Exported the cleaned dataset as a CSV file.

### Final Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 10,000 | 9,540 |
| Columns | 8 | 8 |
| Missing Values | 6,826 | 0 |
| Duplicate Rows | 0 | 0 |

### Files Included
- `Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
- `dirty_cafe_sales.csv` – Original raw dataset.
- `cleaned_cafe_sales.csv` – Final cleaned dataset.

### Conclusion
The Cafe Sales dataset was successfully cleaned by handling missing values, correcting data types, identifying invalid records, and detecting outliers. The final dataset contains 9,540 records with no missing values or duplicate rows and is ready for further analysis.