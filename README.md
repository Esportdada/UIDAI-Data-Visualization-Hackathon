# UIDAI Aadhaar Enrollment – Data Visualization & Insight Analysis
This repository contains a data visualization–driven analysis of Aadhaar enrollment patterns in India using UIDAI open data for the year 2025. The project focuses on understanding state-wise distribution, age-group trends, and temporal enrollment behavior to assess coverage maturity, public awareness, and system stability. The analysis is designed to support interpretation from a policy and operational perspective rather than raw statistical reporting.
# UIDAI Aadhaar Enrollment Data Visualization

## Overview
This project analyzes Aadhaar enrollment patterns across Indian states, age groups, and time using UIDAI open datasets. The focus is on deriving visualization-driven insights that reflect enrollment maturity, demographic coverage, and system stability.

## Dataset
- Source: UIDAI Open Data
- Time Period: 2025
- Fields: State, District, Date, Age Group, Enrollment Count

## Tools Used
- R Programming
- ggplot2
- dplyr
- lubridate

## Key Visualizations
- State-wise enrollment distribution
- Top 10 states by enrollment
- Monthly and cumulative enrollment trends
- Age-group-wise heatmap and distribution

## Key Insight
Lower enrollment in the 18+ age group reflects Aadhaar saturation and public awareness, reducing risks related to re-enrollment and identity rejection.

## How to Run
1. Clone the repository
2. Open `scripts/uidai_analysis.R` in RStudio
3. Install required libraries
4. Run the script top to bottom