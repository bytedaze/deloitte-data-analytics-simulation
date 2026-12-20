# Deloitte Australia Data Analytics Job Simulation

Completed on Forage, December 2026.

## Task 1: Telemetry dashboard (Tableau)
- Created an "Unhealthy" calculated field: 10 minutes of potential downtime per unhealthy status message
- Built "Down Time per Factory" and "Down Time per Device Type" bar charts
- Combined them in a dashboard where the factory chart filters the device chart
- Finding: daikibo-factory-seiko had the most downtime

**Live dashboard:** [Deloitte Dashboard on Tableau Public](https://public.tableau.com/app/profile/siddhi.more6939/viz/DeloitteDashboard_17977787155900/Dashboard1)

![Dashboard screenshot](Dashboard.png)

## Task 2: Pay equality classification (Excel)
- Added an "Equality class" column: Fair (within ±10), Unfair (beyond ±10), Highly Discriminative (beyond ±20)
- Formula: `=IF(ABS(C2)>20,"Highly Discriminative",IF(ABS(C2)>10,"Unfair","Fair"))`
- File: [Equality_Table.xlsx](Equality_Table.xlsx)
