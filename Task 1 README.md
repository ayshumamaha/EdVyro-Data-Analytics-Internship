# Data Quality and Exploratory Analysis

## Project Overview

This project focuses on assessing and cleaning a fictional customer dataset belonging to AirLoop Broadband, a broadband service provider operating across 18 Indian cities.

The raw dataset contains 3,063 records and 19 columns collected from three different systems. The project identifies data quality issues, documents cleaning decisions and performs exploratory data analysis on the cleaned dataset.

## Objectives

- Inspect the raw dataset.
- Prepare a data dictionary.
- Identify missing values and duplicate records.
- Detect repeated customer IDs.
- Identify inconsistent entries and impossible values.
- Document cleaning decisions in a cleaning log.
- Remove exact duplicate records.
- Retain the newest export record for repeated customer IDs.
- Validate the cleaned dataset using `check_clean.py`.
- Perform exploratory data analysis and generate visualisations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Description

- Business: AirLoop Broadband.
- Number of cities: 18 Indian cities.
- Raw records: 3,063.
- Columns: 19.
- Data sources: Three systems.
- Expected cleaned customer dataset for the dashboard task: 3,000 records.

## Project Workflow

1. Load and inspect the raw dataset.
2. Examine column names, data types and sample records.
3. Identify missing values.
4. Check exact duplicate rows.
5. Identify repeated customer IDs.
6. Inspect inconsistent categories and invalid values.
7. Prepare a data dictionary.
8. Create a cleaning log.
9. Remove exact duplicate rows.
10. Retain the newest export record for repeated customer IDs.
11. Handle impossible values according to documented rules.
12. Standardise categorical values and data formats.
13. Validate the cleaned dataset using `check_clean.py`.
14. Perform exploratory data analysis.

## Exploratory Data Analysis

The analysis includes:

- Customer distribution by city.
- Customer tenure distribution.
- Monthly charges distribution.
- Churn distribution.
- Contract category analysis.
- Payment method analysis.

Charts and descriptive statistics are used to identify patterns and understand the customer dataset.

## Expected Outcome

A cleaned customer dataset, data dictionary, cleaning log, validation results, descriptive statistics and exploratory visualisations.

## Author
M. Ayshwarya
