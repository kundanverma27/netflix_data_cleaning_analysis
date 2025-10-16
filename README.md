# Netflix Data Cleaning and Analysis Project

This project demonstrates an end-to-end ELT (Extract, Load, Transform) pipeline using Netflix movies and TV shows data. It showcases skills in Python data extraction, SQL Server data loading, and advanced SQL-based data cleaning, transformation, and analysis.

---

## Project Overview

- **Data Extraction:** Downloaded Netflix dataset directly and loaded it into Python using pandas.
- **Data Loading:** Loaded raw data into SQL Server, handling foreign character issues by adjusting column data types to `nvarchar` with optimized lengths.
- **Data Cleaning & Transformation:** Performed all cleaning and transformation in SQL Server, including:
  - Removing duplicates based on show ID, title, and type.
  - Normalizing multi-valued columns (directors, cast, countries, genres) into separate tables using SQL `CROSS APPLY` and `STRING_SPLIT`.
  - Converting data types (e.g., converting "date added" from string to date).
  - Handling missing values by mapping directors to countries and imputing missing data where possible.
- **Data Modeling:** Created a final clean Netflix table optimized for analysis, with related dimension tables for directors, cast, countries, and genres.
- **Data Analysis:** Solved multiple SQL queries to answer business questions such as:
  - Counting movies and TV shows per director who created both.
  - Identifying the country with the highest number of comedy movies.
  - Finding directors with the maximum number of movies released each year.
  - Calculating average movie duration by genre.
  - Identifying directors who created both horror and comedy movies.

---

## Technologies Used

- Python (pandas) for data extraction and initial exploration.
- Microsoft SQL Server for data loading, cleaning, transformation, and analysis.
- SQL queries leveraging advanced functions like `CROSS APPLY`, `STRING_SPLIT`, window functions (`ROW_NUMBER()`, `PARTITION BY`), and joins.

---

## Key Features

- ELT approach: Extract data with Python, Load raw data into SQL Server, Transform and clean data entirely in SQL.
- Handling of foreign characters and optimization of SQL data types.
- Deduplication strategies considering both show ID and title-type combinations.
- Normalization of multi-valued fields into separate relational tables.
- Imputation of missing values using director-country mappings.
- Comprehensive SQL-based data analysis answering real-world questions.

---

## How to Use

1. Download the Netflix dataset (link provided in the project).
2. Use the provided Python scripts to load data into SQL Server.
3. Run SQL scripts to create normalized tables and perform data cleaning.
4. Execute analysis queries to generate insights.

---

## Project Outcome

- Successfully created a clean, normalized Netflix dataset ready for analysis.
- Demonstrated ability to handle complex data cleaning and transformation tasks in SQL.
- Developed SQL queries to extract meaningful insights from the data.
- Created a portfolio-worthy project suitable for showcasing ELT and SQL skills.
