# Impact of COVID-19 Lockdown on Air Quality Across Three Selected Indian Cities

# Project Overview

This project analyses how air pollution levels changed during the COVID-19 lockdown period across three selected Indian cities: "Chennai, Delhi and Hyderabad".

Using air quality monitoring data from 2018–2022, the project compares pollution levels before, during and after the lockdown period, focusing on PM2.5, PM10 and NO2.

The analysis combines Python-based data processing and exploratory analysis with an interactive Power BI dashboard.

# Objectives

- Analyse changes in pollution levels during the 2020 lockdown.
- Compare pollution levels against pre-lockdown baseline years.
- Examine post-lockdown pollution patterns in 2022.
- Compare pollution changes across cities and monitoring stations.
- Explore weekly pollution trends across the study period.

# Dataset

- Source: [India Air Quality Database — XKDR Forum](https://airquality.xkdr.org/)
- Study period: 2018–2022
- Cities: Chennai, Delhi and Hyderabad
- Eligible monitoring stations: 25
- Pollutants: PM2.5, PM10 and NO2

# Methodology

1. Collected hourly air-quality measurements using the XKDR API.
2. Cleaned and validated the collected data.
3. Applied monitoring-station eligibility and daily completeness criteria.
4. Compared the same calendar window (25 March–31 May) across 2018–2022.
5. Used 2018 and 2019 as baseline years.
6. Calculated percentage changes for 2020, 2021 and 2022.
7. Conducted station-level, city-level and sensitivity analyses.

# Key Findings

- All eight eligible city–pollutant combinations recorded lower pollution levels in 2020 compared with their baseline.
- Pollution changes varied across cities and pollutants.
- By 2022, some combinations were close to baseline, while others remained below or exceeded it.
- Station-level analysis revealed differences in pollution patterns across monitoring locations.

"The findings are descriptive and do not establish that lockdown restrictions alone caused the observed changes."


# Power BI Dashboard

The interactive Power BI dashboard presents the key findings across four pages.

# 1. Overview
![Overview Dashboard](images/1_overview.png)

# 2. Weekly Trends
![Weekly Trends Dashboard](images/2_weekly-trends.png)

# 3. Cities and Stations
![Cities and Stations Dashboard](images/3_cities-stations.png)

# 4. About the Study
![About the Study](images/4_About.png)

# Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Power BI
- Git and GitHub

# Limitations

- Selected monitoring stations do not represent entire cities.
- Bengaluru was excluded due to insufficient data completeness.
- The 2021 second-wave period had state-specific restrictions.
- Weather and other external factors may have influenced pollution levels.
- The analysis is observational, not causal.

# Data Attribution

Patnaik, A. (2026). *India Air Quality Database*. XKDR Forum.

[DOI: 10.5281/zenodo.24869180](https://doi.org/10.5281/zenodo.24869180)

Licensed under CC BY 4.0.

