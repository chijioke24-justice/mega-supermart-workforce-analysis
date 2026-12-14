# Mega Supermart Workforce Performance & Absenteeism Analysis

## Project Overview

This project explores workforce composition and employee absenteeism patterns at Mega Supermart using an anonymized employee dataset.

The objective was to understand the organization's workforce structure, examine absence patterns across departments and stores, identify data-quality concerns, and provide evidence-based recommendations for further investigation.

## Business Questions

- What does the workforce look like across departments, stores, and employment types?
- How are employee age and length of service distributed?
- Which departments and locations report higher weighted absence rates?
- Are there workforce groups that may require further investigation or support?
- What data-quality issues should be considered before making management decisions?

## Dataset

- **Records:** 1,200 employee records
- **Distinct employee IDs:** 1,198
- **Measurement year:** 2025
- **Coverage:** 11 stores/cities
- **Organizational scope:** Departments, job titles, business units, divisions, and employment types

The dataset included employee demographics, organizational details, scheduled hours, absent hours, and absence rates.

The raw employee dataset is not included in this public repository.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Visual Studio Code

## Methodology

The analysis followed these stages:

1. **Data inspection:** Reviewed dataset structure, columns, data types, and descriptive statistics.
2. **Data cleaning:** Assessed missing values, repeated employee identifiers, inconsistent department labels, and numerical validity.
3. **Exploratory analysis:** Examined workforce composition, age, and length of service.
4. **Absence analysis:** Compared absence patterns across departments, stores, divisions, and employment types.
5. **Visualization:** Used charts to communicate workforce distributions and absence patterns.
6. **Risk assessment:** Applied project-defined thresholds to identify store-department combinations for further review.

Weighted absence rate was calculated as:

`Total absent hours / Total scheduled hours × 100`

## Key Findings

- The dataset contained 1,200 employee records and 1,198 distinct employee IDs.
- Sales was the largest department, with 445 employees.
- Total absent hours were 55,984 against 2,221,024 scheduled hours, producing a weighted absence rate of **2.52%**.
- Customer Service recorded the highest departmental weighted absence rate at **3.38%**, followed by Sales at **3.08%**.
- Store ST10 recorded a reported absence rate of **5.09%**, based on 30 employees. This should be treated as a signal for validation rather than a definitive ranking.
- Part-time employees recorded a weighted absence rate of 3.76%, compared with 2.23% for full-time employees.

## Data Quality Considerations

The analysis identified:

- Three missing gender values.
- Two missing absent-hours values and two missing absence-rate values.
- Repeated employee identifiers requiring source-system verification.
- Potential outliers in tenure and absence measures.

Missing values were not automatically treated as zero. Repeated identifiers and unusual observations were flagged for investigation rather than automatically deleted.

## Recommendations

1. Investigate the higher reported absence rates in Customer Service and Sales.
2. Review the ST10 result using additional records and operational context.
3. Examine onboarding and support practices for employees with shorter service periods.
4. Monitor absence trends over time before making workforce decisions.
5. Improve employee-record validation and duplicate-identifier controls.

## Limitations

This is a descriptive exploratory analysis. The observed differences do not establish the causes of absenteeism, prove understaffing, or predict individual employee behavior. Small-group findings require additional validation.

## Repository Structure

- `notebooks/` — Jupyter Notebook containing the analysis.
- `reports/` — Detailed workforce EDA report.
- `images/` — Project charts and visualizations, where included.

## Author

**Chijioke Justice**

Aspiring Data Analyst | Python | SQL | Power BI

[GitHub Profile](https://github.com/chijioke24-justice)

