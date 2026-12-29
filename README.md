
# Housing Accessibility in Lisbon
### A Data Science Approach to Housing Affordability and Public Policy Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
</p>

## Project Overview

Housing affordability is one of the major socioeconomic challenges in Lisbon. Rising housing costs, income disparities and limited access to public housing support programmes create significant barriers for households across different socioeconomic backgrounds.

This project explores housing accessibility in the municipality of Lisbon through a multidimensional data science approach, combining socioeconomic analysis, household segmentation and the evaluation of municipal housing support policies.

Developed as a final academic project within the Bachelor's Degree in Data Science at ISCTE, the study focuses on transforming available data into insights that can support more informed and inclusive housing policies.

## Research Objectives

The project addresses two main objectives:

**1. Multidimensional Housing Accessibility Framework**

Development of a multidimensional indicator matrix to assess housing accessibility across six dimensions:

- Economic and Social Conditions
- Housing Quality and Supply
- Real Estate Market
- Mobility and Accessibility
- Demographics and Household Composition
- Public Housing Support Programmes

**2. Evaluation of Municipal Housing Support Programmes**

Analysis of household profiles registered on the Habitar Lisboa platform, identifying distinct socioeconomic segments and assessing their alignment with the eligibility criteria of municipal housing support programmes.

## Methodology

The project followed a data-driven analytical approach, covering:

1. Data preparation and preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature engineering and variable transformation
4. Household segmentation using K-Means clustering
5. Evaluation of cluster separation
6. Comparison of household profiles with municipal programme eligibility criteria
7. Analysis of candidates versus actual beneficiaries

### Household Segmentation

The segmentation analysis used five variables:

- Age group
- Household size
- Number of adults
- Monthly household income
- Single-parent household status

Categorical variables were transformed using One-Hot Encoding, while numerical variables were standardized using StandardScaler.

The K-Means algorithm was applied, with four clusters selected through the Elbow Method.

**Model evaluation:**
- Number of clusters: 4
- Silhouette Score: 0.497

## Key Findings

The analysis identified four distinct household profiles:

| Cluster | Household Profile |
|---|---|
| 0 | Couples without children, with medium-to-high incomes |
| 1 | Young single-person households, with low-to-medium incomes |
| 2 | Single-parent households, with very low incomes |
| 3 | Traditional family households, with low incomes relative to household size |

The results highlighted differences in socioeconomic vulnerability and in the extent to which existing municipal programmes address the needs of different household profiles.

The comparison between candidates and beneficiaries also revealed potential gaps in programme coverage, particularly concerning young adults and single-parent households.

## Technologies & Tools

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook
- Microsoft Power BI
- Microsoft Excel

## Project Limitations

The analysis was constrained by the availability, representativeness and granularity of supplementary data concerning housing programme applicants and beneficiaries.

The findings should therefore be interpreted in the context of the available datasets and should not be treated as representative of the entire population of Lisbon.

## Team Project

Developed in 2025 as part of the Final Applied Project in Data Science at ISCTE – University Institute of Lisbon.

Academic group project. Contributions were developed collaboratively.

