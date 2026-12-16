# HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard on a 1,470-record employee dataset, built to show why people leave and where workforce risk sits.

## What this project does
Attrition is usually reported as one headline number. This dashboard breaks it apart: what overall attrition is, which department carries the most of it, whether overtime separates leavers from stayers, and whether people who leave were paid differently from the people who stayed.

## Data
- 1,470 employee records.
- The analysis works off department, overtime, monthly salary and attrition status.

## How it was built
All work is in `Dashboard Hr Analytics.pbix` (Power BI):
1. Loaded the employee records and set up the data model behind the report.
2. Wrote DAX measures for attrition rate, salary distribution and department performance, so every figure on the page recalculates with the dashboard filters.
3. Built the dashboard around those measures: attrition overall and by department, attrition split by overtime, and average monthly salary for leavers against stayers.

## Questions answered
1. What is overall attrition, and which department has the highest?
2. Does working overtime change whether someone leaves?
3. Do leavers earn less than the people who stay?

## Findings
- Overall attrition is 16.1%.
- Sales is the highest-attrition department at 20.6%.
- Employees working overtime leave at 30.5%, against 10.4% for those who do not.
- Leavers earned an average of 4,787 a month against 6,833 for those who stayed.

## Impact
The exit profile is overworked and underpaid relative to the people who stay. That points to two specific levers rather than a general retention problem: cut overtime in Sales, and review pay bands for the roles people are leaving.

## Tools
Power BI: data model, DAX measures, interactive dashboard.
