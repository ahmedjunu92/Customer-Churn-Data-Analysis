Customer Churn – Data Quality and Exploratory Analysis

1. Project Objective

The objective of this project is to inspect, clean and analyse customer churn data and prepare a reliable dataset for further analysis.

2. Dataset Description

The IBM Telco Customer Churn dataset contains customer details, services, contract information, monthly charges and customer churn status.

3. Data Quality Checks

The following checks were performed:

- Column names and data types.
- Missing values.
- Duplicate records.
- Outlier detection.
- Invalid and negative values.

4. Data Cleaning

The following cleaning operations were performed:

1. Removed unnecessary spaces from text columns.
2. Converted TotalCharges into numeric format.
3. Removed 11 records with missing TotalCharges.
4. Checked and removed exact duplicate records, if found.
5. Detected outliers using the IQR method.
6. Retained genuine outliers instead of deleting them.

5. Exploratory Data Analysis

Five graphs were created:

1. Customer Churn Distribution.
2. Monthly Charges Distribution.
3. Customer Churn by Contract Type.
4. Customer Tenure vs Churn.
5. Customer Churn by Payment Method.

6. Data Quality Decisions

Missing TotalCharges values were removed because the actual payment amounts were unavailable. Outliers were retained because they may represent genuine customer information.

7. Conclusion

The customer churn dataset was inspected, cleaned and analysed using Python. Missing values were handled, data types were checked, outliers were investigated and exploratory graphs were created.

The cleaned dataset is ready for further customer churn analysis.

8. Project Deliverables

- Python Jupyter Notebook.
- Cleaned Customer Churn CSV.
- Data Quality Report.
