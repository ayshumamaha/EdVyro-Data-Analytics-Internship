# Customer Churn KPI Dashboard

## Project Overview

This project involves developing a customer churn KPI dashboard for AirLoop Broadband using a cleaned customer dataset containing 3,000 records and a monthly customer snapshot.

The dashboard provides an overview of customer churn, retention, revenue at risk and tenure. It also includes interactive filters to analyse customer segments.

## Objectives

- Understand the cleaned customer dataset and monthly snapshot.
- Calculate important customer churn KPIs.
- Analyse customer retention and revenue at risk.
- Segment customers by tenure.
- Compare churn by contract type and payment method.
- Develop an interactive dashboard.
- Validate KPI calculations.
- Ensure dashboard filters update the relevant visualisations.

## Tools and Technologies

The dashboard can be developed using:

- Power BI
- Tableau
- Looker Studio
- Spreadsheet software

Data preparation can be performed using Python and Pandas where required.

## Dataset Description

The project uses:

- Cleaned customer dataset: 3,000 records.
- Monthly customer snapshot.
- Customer identifiers.
- Contract type.
- Payment method.
- Tenure.
- Monthly charges.
- Churn status.

## Key Performance Indicators

### Churn Rate

$$
\text{Churn Rate} =
\frac{\text{Churned Customers}}{\text{Total Customers}}
\times 100
$$

### Retention Rate

$$
\text{Retention Rate} =
\frac{\text{Retained Customers}}{\text{Total Customers}}
\times 100
$$

### Revenue at Risk

Revenue at risk is calculated as:

$$
\text{Revenue at Risk} =
\sum \text{Monthly Charges of Churned Customers}
$$

### Customer Tenure

The duration for which customers have remained subscribed.

## Customer Segmentation

Customers are divided into the following tenure bands:

- 0–6 months.
- 7–12 months.
- 13–24 months.
- 25–48 months.
- 49+ months.

Additional comparisons are made using contract type and payment method.

## Dashboard Components

- KPI summary cards.
- Churn and retention visualisation.
- Churn by tenure chart.
- Churn by contract type chart.
- Churn by payment method chart.
- Revenue-at-risk visualisation.

## Interactive Filters

The dashboard includes filters for:

- Contract type.
- Customer tenure.
- Payment method.

The filters should update the relevant KPIs and charts.

## Validation

The following checks are performed:

- Verify total customer counts.
- Recalculate churn and retention rates from counts.
- Validate revenue-at-risk calculations.
- Check tenure band assignments.
- Verify contract and payment categories.
- Test dashboard filters.
- Avoid averaging precomputed percentages when calculating overall KPIs.

## Expected Outcome

An interactive customer churn dashboard containing validated KPIs, customer segmentation charts and revenue-at-risk analysis.

## Author
M. Ayshwarya
