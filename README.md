# Recorded Gun Violence Across U.S. States (2014–2023)

## Project Overview

This project explores patterns of recorded gun violence across the 50 U.S. states from 2014 to 2023. The analysis examines yearly trends, regional differences, and relationships between recorded gun violence incident rates and socioeconomic factors such as poverty and median household income.

## Data Sources

Two datasets were used:

- **Gun Violence Archive:** Contains information on individual recorded gun violence incidents.
- **U.S. Census State-Level Data:** Provides population and socioeconomic information for each state and year.

The datasets were merged by state and year. Incident rates were calculated per 100,000 residents to allow comparisons across states with different population sizes.

## Methods

The analysis included:

- Data cleaning and preparation
- Data merging and missing-value analysis
- Descriptive statistics and data visualizations
- Analysis of yearly and regional patterns
- Correlation analysis
- Permutation testing and bootstrap confidence intervals

## Main Findings

- Recorded gun violence incident rates varied across states and regions.
- The South generally had higher recorded incident rates than other U.S. regions.
- States with higher poverty rates tended to have higher recorded incident rates.
- A permutation test found a statistically significant difference in average incident rates between states with higher and lower poverty rates in 2023.

These findings describe statistical relationships and do not establish causation.

## Limitations

The analysis relies on recorded incidents, which may not capture all gun violence events. Additionally, Census observations for 2020 were unavailable, so the missing values were estimated using 2019 and 2021 data.
