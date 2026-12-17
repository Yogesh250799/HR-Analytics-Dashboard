![HR Analytics Dashboard](hr-dashboard.jpg)

# HR Analytics Dashboard (Power BI)

A single-page Power BI dashboard on an employee dataset. It puts the workforce numbers on one screen - headcount by gender, who is due for promotion, retrenchment and active headcount - and breaks each headline down by service years, job level and distance from the office.

## What this project does

Headcount questions usually arrive as one number. This dashboard keeps the headline cards at the top of the page and puts the breakdowns underneath them, so the same figures can be read overall or split by how long someone has served, their job level, or how far they live from the office.

## Data

- Employee records with department, job level, service years, distance from office, gender, promotion status and retrenchment status.
- The report reads from a single table, `HR Analytics Data`. The source file is not included in this repository, so the data stored inside the .pbix is what the report opens with.

## How it was built

All work is in `Dashboard Hr Analytics.pbix` (Power BI):

1. Loaded the employee records and set up the data model behind the report.
2. Wrote the DAX measures in a separate measures table (`All Measure`), so every figure on the page recalculates with the dashboard's filters: Total Employees, Male and Female with their percentages, Due for Promotion and Not Due with percentages, Retrenchment and its percentage, and Service - shown on the page as Active Workers - with its percentage.
3. Laid the page out with the KPI cards across the top, the gender split as icons, and three breakdown charts underneath.

## What the dashboard shows

The figures below are the full dataset, with no filter applied.

- **Headline cards:** 1,470 employees; 882 male (60%) and 588 female (40%); 1,398 not due for promotion (95.10%) against 72 due (4.90%); 117 next retrenchment (8.0%); 1,353 active workers (92.0%).
- **Service years** (bar chart): the workforce split by years of service.
- **Job level** (column chart): headcount at each job level, Level 1 to Level 5.
- **Distance from office** (donut chart): 1,026 very close (69.8%), 240 close (16.33%) and 204 very far (13.88%).

## Tools

Power BI: data model, DAX measures, KPI cards, bar, column and donut charts.

## Files

- `Dashboard Hr Analytics.pbix`: Power BI report (open with Power BI Desktop).
