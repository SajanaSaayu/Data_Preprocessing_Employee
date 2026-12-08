# Data_Preprocessing_Employee
This project uses Python libraries to clean, transform, explore, and visualize employee data. The cleaned dataset can be used for further statistical analysis and machine learning applications.

Dataset Description

The project uses an Employee dataset containing information about employees.

Dataset: Employee.csv

Original Dataset Dimensions: 148 rows × 6 columns

Features:

Company

Age

Salary

Place

Country

Gender

Technologies and Libraries Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Project Tasks

1. Data Exploration

Loaded and explored the employee dataset.

Identified unique values in each feature.

Calculated the number of unique values.

Performed statistical analysis using describe().

Renamed columns for better readability.

2. Data Cleaning

Identified missing values in each column.

Identified inappropriate values in the dataset.

Replaced zero values in the Age column with NaN.

Corrected inconsistent company names and spelling errors.

Removed duplicate records.

Detected outliers using the Interquartile Range (IQR) method.

Handled missing numerical values using median imputation.

Handled missing categorical values using mode imputation.

3. Data Filtering and Visualization

Filtered employees whose age is greater than 40 and salary is less than 5000.

Visualized employee age and salary using a scatter plot.

Counted the number of employees from each city.

Represented city-wise employee distribution using a bar chart.

4. Categorical Data Encoding

Converted categorical variables into numerical representations.

Applied One-Hot Encoding to categorical features.

Used Label Encoding where appropriate.

Prepared the data for further machine learning analysis.

Key Findings and Insights

The original dataset contained 148 records and 6 columns.

Four duplicate records were removed.

Zero values in the Age column were treated as missing values.

Missing numerical values were handled using median imputation.

Missing categorical values were handled using mode imputation.

The IQR method did not identify any outliers in Age or Salary.

After cleaning, the dataset contained 144 records with no missing values or duplicate rows.

A total of 15 employees satisfied the filtering conditions (Age > 40 and Salary < 5000).

Mumbai had the highest number of employees, followed by Calcutta.

Conclusion

This project demonstrates the importance of data preprocessing in improving data quality and reliability. Missing values, duplicate records, inappropriate values, inconsistent formatting, and outliers were examined and handled using appropriate techniques.

Data visualization and categorical encoding were also performed to make the dataset more suitable for further analysis and machine learning applications.
