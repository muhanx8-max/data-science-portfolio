# My Data Science Portfolio

**Xu Xiaoyan · CISC7204 Data Science and Data Visualization**

My coursework includes a study of trade and housing prices in Macao and a geospatial visualization exercise on recorded poaching incidents in Tanzania.

## About Me

I am a student interested in data science, data analysis, and visualization. Through practical projects, I am developing my skills in processing real-world datasets, identifying patterns, and communicating findings using Python.

My goal is to improve my ability to transform raw data into meaningful and understandable insights.

## Technical Skills

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly, Geoplotlib
- **Development Tools:** Jupyter Notebook, GitHub
- **Techniques:** Data preprocessing, exploratory analysis, geospatial visualization, time-series analysis, model evaluation

---

## Semester Project — Trade Structure and Residential Property Prices in Macao

**CISC7204 Class C · Team 02 · Completed semester study**

We asked which of goods exports, gaming service exports, and visitor arrivals showed the most stable associations with Macao's residential property prices. The primary sample covers 62 quarters from 2011Q1 to 2026Q2. Macao Statistics and Census Service (DSEC) releases supplied the quarterly inputs. World Bank World Development Indicators provided annual background context.

### My contribution as Project Analyst

- **Research scope and data preparation.** I helped refine the research question and select indicators. I reviewed and documented sources, prepared the data, checked the quarterly alignment, and explored the distributions and trends.
- **Statistical analysis.** I compared associations in levels and quarterly changes, interpreted stationarity checks, and contributed to the cross-correlation and regression analyses. I helped explain how the findings changed with the transformation and study period.
- **Team handoff.** I shared cleaned datasets, result tables, and notebook outputs and helped integrate the analysis into the team report and presentation.

### What we found

The correlation between goods exports and the residential property price index was **+0.652 in log levels** and **−0.007 after first differencing the logged series**. The positive relationship in levels did not persist in quarterly changes.

![Correlation and scatter plot panels comparing trade and residential property price relationships in log levels and quarterly log changes](https://raw.githubusercontent.com/muhanx8-max/cisc7204-semester-project/bea5b50aed43b96b4f04388104b2cd54a80ca643/outputs/figures/core_02_levels_vs_changes.png)

On the 14-quarter holdout, the selected AR(1) model had an **RMSE of 2.336**, compared with **2.589** for the zero-growth baseline. Test R² was **−0.559** relative to the observed test-period mean. The observational data support descriptive associations, and some historical DSEC revision vintages remain unresolved.

![Chronological holdout predictions and model error comparison for residential property price changes](https://raw.githubusercontent.com/muhanx8-max/cisc7204-semester-project/bea5b50aed43b96b4f04388104b2cd54a80ca643/outputs/figures/core_06_temporal_evaluation.png)

### Project files

- [Repository and reproduction instructions](https://github.com/muhanx8-max/cisc7204-semester-project) · [Executed Jupyter notebook](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/CISC7204_Macao_Trade_Property_Project_English.ipynb)
- [Primary quarterly dataset (CSV)](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/data/reference/analysis_hpi.csv) · [Transaction-price sensitivity dataset (CSV)](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/data/reference/analysis_price.csv)
- [Data codebook](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/CODEBOOK.md) · [Source catalogue](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/outputs/tables/source_catalogue.csv) · [Research findings](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/outputs/research_conclusions.md) · [Execution summary](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/outputs/execution_summary.json)

---

## Coursework

- **Assignment 01 — Data analysis and model evaluation.** [Coursework folder](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC647246) · [Used-car pricing model evaluation notebook](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/blob/main/cisc7204-Assgn01-2026-MC647246/Module%2005/CISC7204%20Assgn01%20Module%2005%20-%20Lab01%20Model%20Evaluation%20and%20Refinement%20-%20Used%20Car%20Pricing.ipynb)
- **Assignment 02 — Data Visualization with Python.** [Coursework folder](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC647246) · [Module 02 visualization lab notebook](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/blob/main/cisc7204-Assgn02-2026-MC647246/Module%2002/CISC7204%20Assgn02%20Module%2002%20-%20Lab02%20MC647246%20Xu%20Xiaoyan.ipynb) · [Pair 09 traffic and road conditions notebook](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/blob/main/cisc7204-Assgn02-2026-MC647246/Proposal/CISC7204_Traffic_Road_Condition_Project.ipynb) · [Pair 09 revised proposal (PDF)](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/blob/main/cisc7204-Assgn02-2026-MC647246/Proposal/CISC7204-Assgn02-Pair09-RevisedProjectProposal.pdf)

---

## Course Exercise — Mapping Poaching Incident Locations in Tanzania

**Project Status:** Completed (Course Exercise)

### Research Question

How can dot-density, spatial histogram, and Voronoi visualizations reveal geographic patterns in the recorded poaching incidents in Tanzania?

### Project Overview

This project analyzes a dataset containing 268 recorded poaching incidents in Tanzania. Each record includes information about the incident and its geographical coordinates.

Using Python and geospatial visualization techniques, I explored how the recorded incidents are distributed geographically and how different mapping approaches reveal spatial patterns.

### Methods

Three visualization techniques were used:

1. **Dot Density Map:** Displays individual poaching incident locations as geographical points.
2. **Spatial Histogram:** Uses colored grid cells to highlight areas with higher concentrations of recorded incidents.
3. **Voronoi Tessellation:** Illustrates spatial relationships and proximity between recorded locations.


### Data Visualizations

**1. Dot Density Map**

![Poaching Dot Density Map](https://raw.githubusercontent.com/muhanx8-max/data-science-project/main/images/poaching_dot_density.png)

This visualization shows the locations of recorded incidents and illustrates their uneven geographical distribution.

**2. Spatial Histogram Map**

![Poaching Histogram Map](https://raw.githubusercontent.com/muhanx8-max/data-science-project/main/images/poaching_histogram.png)

The histogram helps identify geographical areas containing relatively high concentrations of recorded incidents.

**3. Voronoi Visualization**

![Poaching Voronoi Map](https://raw.githubusercontent.com/muhanx8-max/data-science-project/main/images/poaching_voronoi.png)

The Voronoi visualization highlights spatial proximity relationships between the recorded locations.


### Key Findings

The recorded incidents are not uniformly distributed across the study area. Some locations form visible spatial concentrations, which are easier to recognize using maps than from a table of coordinates.

Different visualization techniques provide complementary perspectives on the same dataset.

### Project Limitations

The available incident records may not represent all poaching events. Spatial clustering alone does not establish the causes of poaching activity. In addition, the older Geoplotlib library can experience compatibility problems with modern map tile services.

### Project Repository

[View the complete project on GitHub](https://github.com/muhanx8-max/data-science-project)

---

## Future Development

I plan to develop my data science skills further by exploring additional datasets, improving visualization methods, and learning more advanced data analysis and machine learning techniques.

I will continue to update this portfolio as I complete new projects.

---

*Created as part of CISC7204 coursework.*
