# Indian Weather & Air Quality Data Analytics

**A Python-based data analytics project exploring weather conditions, air pollution patterns, and environmental relationships across multiple Indian cities.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter Notebook](https://img.shields.io/badge/Notebook-Google%20Colab-orange?logo=googlecolab)
![Data Analysis](https://img.shields.io/badge/Domain-Data%20Analytics-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

**Author:** Vishnu Chaudhary  
**Project:** Data Analytics Lab Mini Project

---

## 1. Project Overview

This project applies data analytics concepts and techniques to the **India Daily Weather & Air Quality dataset** to investigate environmental patterns across multiple Indian cities.

The analysis explores the relationship between weather conditions and air pollution using Python programming, exploratory data analysis, statistical methods, data visualization, hypothesis testing, and regression modelling.

The primary focus is on understanding PM2.5 concentration patterns, identifying relationships among environmental variables, comparing regional and seasonal air-quality variations, and applying statistical techniques to derive meaningful insights.

## 2. Dataset Description

**Dataset:** India Daily Weather & Air Quality

**Source:** [Hugging Face – India Weather & Air Quality Dataset](https://huggingface.co/datasets/AkshayKarthick/india-weather-air-quality)

The dataset contains daily weather and air-quality information for multiple Indian cities.

### Major variables analysed

| Category | Variables |
|---|---|
| Air Quality | PM2.5, PM10, NO2, SO2 |
| Temperature | Mean temperature |
| Weather | Precipitation, relative humidity, wind speed |
| Time | Date, month, season |
| Geography | City, region |

The weather and air-quality records are combined using city and date information to support integrated analysis.

**Data note:** The dataset uses model/reanalysis-based environmental estimates rather than direct measurements from CPCB monitoring stations. Results should therefore be interpreted as patterns in the supplied dataset, not as official monitoring-station readings.

## 3. Project Objectives

- Explore and understand environmental data using Python.
- Perform data cleaning, preprocessing, and exploratory data analysis.
- Analyse distributions and descriptive statistics of environmental variables.
- Visualize air-quality and weather patterns.
- Apply probability concepts and statistical distributions.
- Examine correlations between air pollutants and weather conditions.
- Build regression models to analyse PM2.5 levels.
- Apply sampling techniques and the Central Limit Theorem.
- Perform hypothesis testing to investigate regional and seasonal differences.
- Interpret statistical results and communicate meaningful findings.

## 4. Labs and Analytical Topics Covered

The project is organized into 12 sections covering the following topics:

| Section | Topics |
|---|---|
| 1 | Python Programming Basics |
| 2 | Python Data Structures |
| 3 | NumPy Operations |
| 4 | Pandas, Data Loading, Cleaning and EDA |
| 5 | Data Visualization |
| 6 | Descriptive Statistics and Outlier Detection |
| 7 | Probability, Conditional Probability and Bayes' Theorem |
| 8 | Random Variables and Probability Distributions |
| 9 | Correlation and Covariance Analysis |
| 10 | Simple and Multiple Linear Regression |
| 11 | Sampling Techniques and Central Limit Theorem |
| 12 | Statistical Inference and Hypothesis Testing |

## 5. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Notebook development and execution |
| NumPy | Numerical and array operations |
| Pandas | Data manipulation and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and heatmaps |
| SciPy | Probability distributions and statistical tests |
| Statsmodels | OLS regression and statistical summaries |
| Scikit-learn | Regression modelling and evaluation |

## 6. Key Statistical Findings

The following findings were obtained from the executed notebook analysis.

### 6.1 Correlation Analysis

PM2.5 showed the following relationships with selected environmental variables:

| Variable | Pearson Correlation |
|---|---:|
| PM10 | +0.69 |
| NO2 | +0.60 |
| SO2 | +0.44 |
| Wind Speed | -0.32 |
| Temperature | -0.17 |
| Relative Humidity | -0.09 |

The strongest positive correlations were observed with PM10 and NO2, while wind speed showed a moderate negative correlation with PM2.5.

### 6.2 Regression Analysis

A multiple linear regression model was developed using six environmental predictors across 12,000 observations.

| Evaluation Metric | Result |
|---|---:|
| R-squared | 0.669 |
| Adjusted R-squared | 0.669 |
| MAE | 10.94 |
| RMSE | 16.45 |

The model explained approximately **66.9% of the variation in PM2.5**. All six predictors were statistically significant at p < 0.001 in the fitted OLS model.

### 6.3 Hypothesis Testing

The following statistical findings were obtained using a significance level of 0.05.

| Statistical Test | Key Finding | Result |
|---|---|---|
| One-Sample t-Test | Mean PM2.5 was higher than the reference value of 25 µg/m³ | t = 107.36, p < 0.001 |
| Independent Welch t-Test | North had higher mean PM2.5 than South | 47.14 vs 23.04 µg/m³, p < 0.001 |
| Paired t-Test | Winter PM2.5 was higher than monsoon PM2.5 across 50 matched cities | 53.72 vs 22.72 µg/m³, p < 0.001 |
| Chi-Square Goodness-of-Fit | PM2.5 categories were not equally distributed | χ² = 98,979.17, p < 0.001 |
| Chi-Square Independence | Region and PM2.5 category were significantly associated | χ² = 13,720.07, df = 25, p < 0.001 |
| One-Way ANOVA | PM2.5 differed significantly across seasons | F = 5,839.25, p < 0.001 |

### 6.4 Seasonal PM2.5 Comparison

| Season | Mean PM2.5 (µg/m³) |
|---|---:|
| Winter | 53.72 |
| Post-Monsoon | 42.99 |
| Summer | 31.74 |
| Monsoon | 22.72 |

Winter recorded the highest average PM2.5 concentration, while monsoon recorded the lowest among the four seasons.

### 6.5 Sampling and Central Limit Theorem

A sampling simulation was performed using a sample size of 100 and 1,000 repetitions.

| Measure | Result |
|---|---:|
| Population Mean | 35.86 |
| Mean of Sample Means | 35.85 |
| Standard Deviation of Sample Means | 2.83 |
| Theoretical Standard Error | 2.84 |

The simulated mean of sample means was close to the population mean, and the simulated standard error was close to its theoretical value.

## 7. Visualizations

The notebook includes visualizations to support the statistical analysis and interpretation, including:

- Distribution plots and histograms.
- Box plots for identifying outliers.
- Correlation heatmaps.
- Scatter plots with regression lines.
- Residual diagnostic plots.
- Sampling distribution visualizations.
- Statistical comparison charts.

## 8. Repository Structure

```text
india-weather-air-quality-analysis/
│
├── README.md
├── India_Weather_Air_Quality_12_Labs.ipynb
├── requirements.txt
└── .gitignore
```

## 9. How to Run the Project

The project can be executed using Google Colab without requiring a local Python installation.

1. Clone or download this repository.
2. Open `India_Weather_Air_Quality_12_Labs.ipynb` in Google Colab.
3. Run the setup cell to install the required libraries.
4. Execute the notebook cells sequentially.
5. The dataset is downloaded from its Hugging Face source during execution.
6. Review the generated tables, visualizations, statistical tests, and conclusions.

**Google Colab:** [Open Google Colab](https://colab.research.google.com/)

## 10. Conclusion

The analysis identified meaningful regional and seasonal variations in PM2.5 concentrations across the cities represented in the dataset. PM2.5 showed strong positive correlations with PM10 and NO2, and the regression model explained approximately 66.9% of its observed variation.

Hypothesis testing confirmed significant differences in PM2.5 concentrations between North and South India and across seasons. Winter recorded substantially higher average PM2.5 levels than the monsoon season.

Overall, this project demonstrates how Python programming, statistical analysis, data visualization, and regression modelling can transform environmental data into meaningful insights.

**Note:** Statistical significance indicates evidence of an association or difference, not necessarily causation. Model performance and statistical results should be interpreted in the context of the dataset and its limitations.

---

**Developed by Vishnu Chaudhary | Data Analytics Lab Mini Project**
