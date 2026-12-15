# Air Pollution Analysis in India Using Tableau

## Project Overview

This project focuses on analyzing Nitrogen Dioxide (NO₂) pollution patterns across Indian cities and states using Tableau.

The objective is to identify geographical pollution hotspots and seasonal trends through interactive data visualizations.

## Dataset Overview

- **Total Records:** 17,681
- **Cities:** 266
- **States:** 30
- **Monitoring Stations:** 495
- **Time Period:** January 2023 – December 2025

## Tools & Technologies

- Tableau Public
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Data Visualization

## Dashboard Visualizations

The interactive dashboard consists of five visualizations:

1. Geographic Map – Spatial distribution of NO₂ concentrations.
2. Ranked Bar Chart – Comparison of pollution levels across states.
3. Heatmap – City-wise monthly pollution patterns.
4. Seasonal Line Chart – Monthly and seasonal trends.
5. Scatter Plot – Relationship between wind speed and NO₂ concentrations.

## Dashboard Preview

![Air Pollution Analysis Dashboard](dashboard/dashboard-screenshot.png)

## Key Features

- Interactive state-level filtering.
- City highlighting across visualizations.
- Top N cities selection.
- Geographic exploration of pollution patterns.
- Tableau calculated fields and Level of Detail (LOD) expressions.

## Key Findings

- Identified geographical variations in NO₂ concentrations across Indian cities.
- Observed seasonal variations, including lower concentrations during monsoon periods.
- Explored the relationship between wind speed and NO₂ concentrations, with an observed city-level correlation of approximately -0.26.

## Limitations

- Significant duplication was identified between 2023 and 2024 records.
- Satellite-derived NO₂ column measurements do not directly represent ground-level exposure.
- Monitoring station coverage varies across cities.

## Repository Structure

- `dashboard/` – Tableau workbook and dashboard screenshot.
- `data/` – Cleaned dataset.
- `report/` – Project documentation.

## Interactive Dashboard

[View Dashboard on Tableau Public](https://public.tableau.com/views/DVind/Dashboard1?:language=en-US&publish=yes)

## Author

**Sampada Thapa**

GitHub: [sampadathapachhetri](https://github.com/sampadathapachhetri)
