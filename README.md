Student Performance Analysis: Data Cleaning & Preprocessing
📖 Project Overview
This project focuses on implementing a complete data cleaning and preprocessing pipeline for a student performance dataset. The initial raw data contained numerous issues, including inconsistencies in categorical data, missing values in critical score columns, and unrealistic outliers. The primary objective was to systematically address these problems to produce a clean, reliable, and analysis-ready dataset suitable for exploratory data analysis (EDA) and the development of predictive machine learning models.

🗂️ Table of Contents
Dataset Description

Methodology & Workflow

Tools and Technologies Used

How to Run the Project

Project Deliverables

📊 Dataset Description
The dataset, bi.csv, contains demographic and academic information for a group of students. Key features include:

Demographics: Age, gender, country, residence.

Academic Background: entryEXAM, prevEducation.

Performance Metrics: studyHOURS, Python score, DB (Database) score.

⚙️ Methodology & Workflow
The data cleaning process was structured into three main stages to ensure a thorough and systematic approach:

Handling Inconsistencies & Duplicates:

Standardizing Categories: Standardized categorical data in the gender, country, and prevEducation columns by correcting typos and unifying mixed formats (e.g., "M" vs. "Male").

Removing Duplicates: Identified and removed all completely duplicate rows to prevent data redundancy and ensure the integrity of the analysis.

Imputing Missing Values:

Problem: Detected a number of missing values in the Python and DB score columns.

Solution: Imputed the missing scores using the median of each respective column. The median was chosen over the mean as it is a more robust statistic and less sensitive to outliers.

Treating Outliers:

Detection: Identified outliers in numerical columns (Python, DB) using both visual methods (Boxplots) and statistical summaries (.describe()).

Treatment: Removed rows containing unrealistic scores (e.g., scores greater than 100), as these were considered data entry errors.

🛠️ Tools and Technologies Used
Python 3.10: The primary language used for the project.

Pandas: For data manipulation and analysis.

NumPy: For numerical operations.

Matplotlib & Seaborn: For data visualization, especially for detecting outliers.

Jupyter Notebook: As the primary environment for interactive analysis.

Git & GitHub: For version control and project hosting.

🚀 How to Run the Project
To replicate the cleaning process, follow these steps:

Clone this repository:

git clone [https://github.com/S123AM/Student-Data-Cleaning-Project.git](https://github.com/S123AM/Student-Data-Cleaning-Project.git)

Ensure you have the required libraries listed above installed in your Python environment.

Place the raw dataset bi.csv in the project's root directory.

Open and run the Data_analysis.ipynb file cell by cell.

deliverables Project Deliverables
The key deliverables of this project are:

cleaned_students.csv: The final, cleaned version of the dataset, ready for analysis.

Data_analysis.ipynb: The Jupyter Notebook containing the entire code and workflow for the cleaning process.