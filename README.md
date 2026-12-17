<!-- SCREENSHOT: paste the dashboard screenshot here, e.g. ![HR Analytics Dashboard](hr-dashboard.png) -->

# HR Analytics Dashboard (Power BI)

A single-page Power BI dashboard on an employee dataset. It puts the workforce numbers on one screen - headcount by gender, who is due for promotion, who has left, total service years - and breaks each headline down by service years, job level and distance from the office.

## What this project does

Headcount questions usually arrive as one number. This dashboard keeps the headline cards at the top of the page and puts the breakdowns underneath them, so the same figures can be read overall or split by how long someone has served, their job level, or how far they live from the office.

## Data

- Employee records with department, job level, service years, distance from office, gender, promotion status and retrenchment status.
- The report reads from a single table, `HR Analytics Data`. The source file is not included in this repository, so the data stored inside the .pbix is what the report opens with.

## How it was built

All work is in `Dashboard Hr Analytics.pbix` (Power BI):

1. Loaded the employee records and set up the data model behind the report.
2. Wrote the DAX measures in a separate measures table (`All Measure`), so every figure on the page recalculates with the dashboard's filters: Total Employees, Male and Female with their percentages, Due for Promotion and Not Due with percentages, Retrenchment and its percentage, and Service with its percentage.
3. Laid the page out with the KPI cards across the top, the gender split as icons, and three breakdown charts underneath.

## What the dashboard shows

- **KPI cards:** total employees; male and female counts with percentages; due for promotion and not due, each with a percentage; retrenchment count with its percentage; total service years with its percentage.
- **Total employees by service years** (bar chart): how the workforce is distributed by length of service.
- **Total employees by job level** (column chart): headcount at each job level.
- **Total employees by distance from office** (donut chart): how staff split by how far they live from the office.

## Tools

Power BI: data model, DAX measures, KPI cards, bar, column and donut charts.

## Files

- `Dashboard Hr Analytics.pbix`: Power BI report (open with Power BI Desktop).
