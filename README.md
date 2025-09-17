
Student Performance Analysis: Data Cleaning & Preprocessing
📖 Project Overview
This project focuses on the complete data cleaning and preprocessing pipeline for a student performance dataset. The initial raw data contained numerous issues, including inconsistencies in categorical data, missing values in critical score columns, and unrealistic outliers. The primary objective was to systematically address these problems to produce a clean, reliable, and analysis-ready dataset suitable for exploratory data analysis (EDA) and the development of predictive machine learning models.

📂 Dataset
The dataset, bi.csv, contains demographic and academic information for a group of students. Key features include:

Demographics: Age, gender, country, residence.

Academic Background: entryEXAM, prevEducation.

Performance Metrics: studyHOURS, Python score, DB (Database) score.

🛠️ Methodology & Workflow
The data cleaning process was structured into three main stages to ensure a thorough and systematic approach:

1. Handling Inconsistencies & Duplicates
Inconsistencies: Standardized categorical data in gender, country, and prevEducation columns by correcting typos, unifying mixed formats (e.g., "M" vs. "Male"), and stripping extraneous whitespace.

Duplicates: Identified and removed all completely duplicate rows to prevent data redundancy and ensure the integrity of the analysis.

2. Imputing Missing Values
Problem: Detected a significant number of missing values in the Python and DB score columns.

Solution: Imputed the missing scores using the median of each respective column. The median was chosen over the mean as it is a more robust statistic, less sensitive to outliers, providing a more accurate representation of the central tendency.

3. Treating Outliers
Detection: Identified outliers in numerical columns (Python, DB) using both visual methods (Boxplots) and statistical summaries (.describe()).

Treatment: Removed rows containing unrealistic scores (e.g., scores greater than 100), as these were considered data entry errors. This was achieved by applying a logical filter to the dataset.

deliverables
The key deliverables of this project are:

cleaned_students.csv: The final, cleaned version of the dataset, ready for analysis.

final_data_cleaning_notebook.ipynb: A Jupyter Notebook containing the entire Python code and workflow for the cleaning process.

project_report.md: A detailed report summarizing the findings and actions taken during each cleaning stage.

🔧 Tools and Libraries Used
Python 3.10

Pandas: For data manipulation and analysis.

NumPy: For numerical operations.

Matplotlib & Seaborn: For data visualization, particularly for detecting outliers with boxplots.

Jupyter Notebook: As the primary environment for interactive analysis.

Git & GitHub: For version control and project hosting.

🚀 How to Run the Project
To replicate the cleaning process, follow these steps:

Clone this repository to your local machine.

Ensure you have a Python environment with the libraries listed above installed.

Place the raw dataset bi.csv in the root directory.

Open and run the final_data_cleaning_notebook.ipynb file cell by cell.


