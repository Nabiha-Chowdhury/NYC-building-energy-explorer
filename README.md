# NYC Building Energy Explorer
*An interactive R Shiny dashboard for exploring New York City's Local Law 84 building energy and water benchmarking data.*

## Overview

New York City's Local Law 84 (LL84) requires large buildings to disclose annual energy and water usage data. This publicly available dataset provides an opportunity to examine patterns in building energy performance across the city.

The **NYC Building Energy Explorer** is an interactive Shiny application that allows users to explore and compare building energy and water performance without writing code.

The application provides interactive visualizations and filtering tools for examining relationships between building characteristics and energy-use metrics.

## Key Features

* Explore distributions of building energy and water performance metrics
* Compare building characteristics across property types and NYC boroughs
* Examine relationships between building characteristics and energy use
* Perform univariate and bivariate exploratory data analysis
* Filter observations by reporting year, property type, borough, building age, and floor area
* View and export filtered building-level data through an interactive data table
* Compare relationships using correlation, regression, and smoothing methods

## Application

The dashboard includes several interactive components:

### Introduction

Provides background on Local Law 84, the dataset, and the goals of the analysis.

### Univariate Analysis

Includes histograms, boxplots, quartile summaries, and statistical comparisons of individual variables.

### Bivariate Analysis

Uses scatterplots, linear and nonlinear smoothers, correlation, and regression analysis to examine relationships between variables.

### Data Table

Provides an interactive table for filtering, sorting, and exploring building-level observations.

### Filtering

Users can filter the dataset by characteristics including reporting year, property type, borough, building age, and gross floor area.

## Data

The project uses the **NYC Building Energy and Water Data Disclosure** dataset published through NYC Open Data under Local Law 84.

Key variables include:

* Site Energy Use Intensity (Site EUI)
* Electricity Grid Usage
* Gross Floor Area
* Property Type
* Borough
* Year Built
* Reporting Year

The dataset covers NYC building energy and water benchmarking data from 2022 onward.


## Technologies

**Language**

* R

**Libraries**

* Shiny
* tidyverse
* broom
* DT
* bslib
* thematic
* showtext

**Tools**

* RStudio
* Git
* GitHub
* Quarto

## Repository Structure

```text
nyc-building-energy-explorer/
│
├── app/
│   └── app.R
│
├── data/
│   └── nyc_ll84_2022_present.rds
│
├── vignette/
│   ├── plan.qmd
│   ├── plan.html
│   ├── vignette.qmd
│   └── vignette.html
│
├── README.md
└── LICENSE
```

## Running the Application

### 1. Install the required R packages

```r
install.packages(c(
  "shiny",
  "tidyverse",
  "broom",
  "DT",
  "bslib",
  "thematic",
  "showtext"
))
```

### 2. Open the project

Clone or download this repository and open the project in RStudio.

### 3. Run the Shiny application

From RStudio, run:

```r
shiny::runApp("app/app.R")
```

## Project Context

This project was developed as a collaborative data science project for a 413/613 course. The application combines exploratory data analysis, interactive visualization, and Shiny application development to make NYC building energy data more accessible to non-programmers.

## Acknowledgments

The underlying building energy and water benchmarking data are publicly provided by the City of New York through NYC Open Data.

## License

This project is licensed under the **Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)** license.

See the repository license file for additional information.
