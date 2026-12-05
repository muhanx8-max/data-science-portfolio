# My Data Science Portfolio

**Xu Xiaoyan · CISC7204 Data Science and Data Visualization**

My coursework includes a study of trade and housing prices in Macao and a geospatial visualization exercise on recorded poaching incidents in Tanzania.

## About Me

I am a student interested in data science, data analysis, and visualization. Through practical projects, I am developing my skills in processing real-world datasets, identifying patterns, and communicating findings using Python.

My goal is to improve my ability to transform raw data into meaningful and understandable insights.

## Technical Skills

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Geoplotlib
- **Development Tools:** Jupyter Notebook, GitHub
- **Techniques:** Data preprocessing, exploratory data analysis, geospatial visualization

---

## Semester Project — Trade Structure and Residential Property Prices in Macao

**CISC7204 Class C · Team 02 · Completed semester study**

We asked whether goods trade, gaming service exports, or visitor arrivals showed more stable associations with residential property prices in Macao. The study used 62 calendar quarters from 2011Q1 to 2026Q2. Macao Statistics and Census Service (DSEC) releases supplied the quarterly inputs. World Bank World Development Indicators provided annual background context.

**My role as Project Analyst.** I helped check the quarterly data alignment, compare correlations in levels and changes, and interpret stationarity tests, lead and lag correlations, and regression results. The notebook documents the transformations and the timing used for these comparisons.

The goods exports and residential property price index correlation was **+0.652 in log levels** and **−0.007 after first differencing the logged series**. The strong association in levels did not carry over to quarterly changes. The sample is observational, and some historical DSEC revision vintages are unresolved.

![Correlation and scatter plot panels comparing trade and residential property price relationships in log levels and quarterly log changes](https://raw.githubusercontent.com/muhanx8-max/cisc7204-semester-project/98fee4704024aff3d52e8aeac15736ca3fd00c0f/outputs/figures/core_02_levels_vs_changes.png)

[Project repository and reproduction instructions](https://github.com/muhanx8-max/cisc7204-semester-project) · [Executed Jupyter notebook](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/CISC7204_Macao_Trade_Property_Project_English.ipynb) · [Generated findings](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/outputs/research_conclusions.md) · [Data codebook](https://github.com/muhanx8-max/cisc7204-semester-project/blob/main/CODEBOOK.md)

---

## Coursework

- [Assignment 01 — modules and project proposal](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC647246)
- [Assignment 02 — Data Visualization with Python, modules and pair project proposal](https://github.com/muhanx8-max/CISC7204-MC647246-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC647246)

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
