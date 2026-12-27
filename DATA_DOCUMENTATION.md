DATA COLLECTION AND PREPROCESSING

1. Project Title
Bank Marketing Dataset – Data Collection and Preprocessing

2. Objective
The objective of this project is to collect a real-world dataset and perform data cleaning, preprocessing, and feature engineering using Python.

3. Dataset Source
UCI Machine Learning Repository – Bank Marketing Dataset.

Dataset Link: https://archive.ics.uci.edu/dataset/222/bank+marketing

4. Dataset Description
The Bank Marketing dataset contains customer information and details about marketing campaigns conducted by a Portuguese banking institution.

The dataset is used to understand customer responses to bank marketing campaigns.

5. Dataset Information
- Original Records: 45,211
- Original Columns: 17
- Final Records: 45,211
- Final Columns: 19

6. Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

7. Data Preprocessing Steps

1. Collected the dataset from the UCI Machine Learning Repository.
2. Explored the dataset using Pandas.
3. Identified missing values in categorical columns.
4. Replaced missing categorical values with "Unknown".
5. Checked and removed duplicate records, if present.
6. Verified data types.
7. Identified outliers using the Interquartile Range (IQR) method.
8. Created new features using feature engineering.
9. Exported the cleaned dataset into CSV format.

8. Missing Value Handling
Missing values were found in job, education, contact, and poutcome columns.

These missing values were replaced with "Unknown".

9. Outlier Detection
Outliers were identified in age, balance, and duration using the IQR method. The identified records were retained because unusual values may represent genuine customer data.

10. Feature Engineering
Two new columns were created:

- age_group: Categorizes customers into age groups.
- balance_status: Classifies customer balances as Negative or Non-negative.

11. Final Dataset Results
- Total Records: 45,211
- Total Columns: 19
- Missing Values: 0
- Duplicate Records: 0

12. Conclusion
The Bank Marketing dataset was successfully collected and preprocessed using Python. Missing values were handled, duplicate records were checked, outliers were identified, and new features were created. The final cleaned dataset is ready for further data analysis and machine learning applications.
