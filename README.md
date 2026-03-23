# Data Wrangling with Python - Healthcare Spending & Diabetes Analysis

A data wrangling project that gathers, assesses, cleans, and analyzes two 
real-world datasets to investigate the relationship between healthcare 
expenditure and diabetes prevalence across different countries.

## Research Question

**Is there a relationship between healthcare expenditure as a percentage of 
GDP and diabetes prevalence across different countries?**

## Overview

This project demonstrates a complete data wrangling pipeline using two 
real-world datasets. Data is gathered, assessed for quality and structural 
issues, cleaned, combined, and analyzed through visualizations to answer 
the research question.

## Tech Stack

- Python 3
- pandas
- seaborn
- matplotlib
- Jupyter Notebook

## Key Concepts Covered

- Data gathering from multiple sources
- Programmatic and visual data assessment
- Data quality and structural issue identification
- Data cleaning and transformation strategies
- Combining and storing datasets
- Exploratory data analysis (EDA)
- Research-driven visualization

## Datasets

- **Diabetes Dataset** — contains binary diabetes indicators and health 
metrics including BMI across countries
- **Health Expenditure Dataset** — contains healthcare spending as a 
percentage of GDP across countries

## Key Findings

- A scatter plot of health expenditure % GDP vs diabetes prevalence shows 
the potential correlation between healthcare spending and diabetes rates. 
A negative correlation would suggest higher spending is associated with 
lower diabetes prevalence
- A box plot of BMI distributions across low, medium, and high expenditure 
groups reveals how healthcare spending levels relate to broader population 
health metrics beyond diabetes alone

## Visualizations

1. **Scatter Plot** — Health Expenditure % GDP vs Diabetes Prevalence
2. **Box Plot** — BMI Distribution by Health Expenditure Group 
(Low / Medium / High)

## How to Run

1. Clone the repo
2. Install dependencies: `pip install pandas seaborn matplotlib`
3. Open the project notebook in Jupyter
4. Run all cells top to bottom

## Reflection

Future analysis would incorporate additional health metrics such as average 
age, income levels, and broader socioeconomic factors to provide deeper 
insights into public health drivers. More advanced statistical methods such 
as multivariate regression analysis could also help control for confounding 
variables and quantify the direct impact of healthcare expenditure on 
diabetes prevalence more precisely.
