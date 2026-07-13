# School Performance & Academic Intervention Dashboard

## Project Overview
This interactive Business Intelligence dashboard tracks early-elementary student performance, attendance metrics, and academic risk factors across Kindergarten and 1st-grade cohorts. Designed as a decision-making framework for school administrators and principals, this dashboard enables rapid resource allocation by instantly surfacing classrooms requiring immediate academic intervention.

## Core Features & Analytical Capabilities
* **Data Hierarchy & Drill-Downs:** Engineered a structured data model that allows users to seamlessly drill down from high-level grade cohorts to individual classroom teacher metrics.
* **Automated Exception Handling:** Programmed conditional formatting rules to automatically flag classrooms where average math or foundational literacy (phonics) scores drop below the safety benchmark of 70%.
* **Operational Correlation Analysis:** Built a scatter plot mapping individual student performance against attendance rates, visually isolating the direct operational impact of absenteeism on test scores.
* **Interactive Filtering:** Enabled cross-filtering across visuals, allowing administrators to click a high-risk classroom and instantly pinpoint the exact students driving the data exceptions.

## Visual Preview
![Dashboard Preview](School-Performance-Dashboard.png)

## Data Architecture & Columns
* `StudentID`: Unique student identifier.
* `GradeLevel`: Grade cohort (Kindergarten, 1st Grade).
* `ClassroomTeacher`: Assigned educator.
* `AttendanceRate`: Percentage of school days attended.
* `PhonicsScore`: Foundational literacy metric (0-100).
* `MathScore`: Foundational mathematics metric (0-100).
* `InterventionStatus`: Indication of active academic support.

## Technical Stack
* **Platform:** Power BI Desktop
* **Data Modeling:** Aggregation overrides, hierarchical row structuring
* **UI/UX Design:** Conditional formatting rules, interactive scatter charting, cross-visual filtering
