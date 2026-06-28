# Job Postings Analysis

## Overview

This project analyzes a dataset of more than 30.000 job postings to identify hiring trends, salary distributions, and the most in-demand technical roles. The analysis includes data cleaning, feature engineering, exploratory data analysis (EDA), and business insights using Python.

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Parquet

---

# Project Structure

### 01_DatasetExploration_Cleaning.ipynb

The first notebook focuses on data exploration, validation, and cleaning.

The following tasks were performed:

* Explored the dataset structure, including rows, columns, and data types.
* Analyzed missing values across all features.
* Converted **Job Posting Date** to the appropriate `datetime` data type.
* Validated the **Pay Rate** column and standardized its values (e.g. `hr` → `Hourly`).
* Verified the minimum and maximum posting dates.
* Removed leading and trailing spaces from all text columns using `str.strip()`.
* Renamed **Job Position Type** to **Contract Type**.
* Split **Job Location** into three new features:

  * Location
  * State
  * Country
* Validated **Min Pay** and **Max Pay** values.
* Created an **Avg Pay** feature based on the average salary.
* Exported the cleaned dataset to **Parquet** format for improved performance and efficient storage.

---

### 02_BusinessAnalysis.ipynb

The second notebook focuses on business analysis and visualization.

The following analyses were performed:

* Identified the most demanded job titles.
* Created Year, Month, and Year-Month dimensions for time-series analysis.
* Analyzed hiring trends over time.
* Compared job postings by seniority level.
* Analyzed salary distributions using boxplots.
* Detected salary outliers using the Interquartile Range (IQR) method.
* Identified the highest-paying roles by seniority level.
* Compared the most in-demand positions across different years.

---

# Key Insights

## Most In-Demand Positions

The five most frequently advertised roles are:

| Rank | Job Title         | Job Postings |
| ---- | ----------------- | -----------: |
| 1    | Software Engineer |        8,112 |
| 2    | Data Engineer     |        3,462 |
| 3    | Business Analyst  |        2,009 |
| 4    | Data Scientist    |        1,999 |
| 5    | Developer         |        1,502 |

Software Engineer is consistently the most requested position across the entire dataset.

---

## Hiring Trends

Hiring activity increased steadily over the analyzed period.

The highest number of job postings occurred in:

* **2020:** 6,305 postings
* **2021:** 8,174 postings

---

## Seniority Distribution

Most published vacancies target experienced professionals.

The largest concentration of postings belongs to:

1. Mid-Senior level
2. Associate
3. Entry level

---

## Salary Analysis

Director positions present the highest salary ranges.

Using the IQR method, salary outliers were identified within each seniority level.

The analysis revealed unusually high salaries for positions such as:

* Machine Learning Engineer
* Software Engineer
* Data Engineer
* Data Scientist
* Product Manager
* Developer
* Compensation Analyst

These salaries were offered by companies including Insight Global, Oxygen, Belcan, Harnham, Storm2, CareerWellness, and others.

---

## Highest-Paid Positions

Machine Learning Engineer appears as the highest-paying position across multiple seniority levels.

Highest-paying positions by seniority:

| Job Level        | Position                  |
| ---------------- | ------------------------- |
| Internship       | Data Scientist            |
| Entry level      | Machine Learning Engineer |
| Associate        | Product Manager           |
| Mid-Senior level | Machine Learning Engineer |
| Director         | Machine Learning Engineer |
| Executive        | Data Scientist            |

---

## Hiring Demand by Year

Software Engineer remained the most demanded position every year, followed by Data Engineer, showing sustained demand for software development and data engineering professionals.
