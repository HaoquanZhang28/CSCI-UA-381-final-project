# CSCI-UA 381 Final Project: U.S. Adult Obesity Trends and Prediction

## Overview

This is the final project of CSCI-UA 381 Programming Tools for the Data Scientist.

This project analyzes state-level obesity data to examine 2 central questions:    
1. Are education-based gaps in adult obesity widening across U.S. states from 2011 to 2025?
2. How well can past data predict state obesity of the next year?

Quick start: run the following commands to open the Jupyter notebook

```bash
pip install -r requirements.txt
python3 -m notebook adultObesityAnalysis.ipynb
```

## Data

We use a CSV export of the public dataset: Nutrition, Physical Activity, and Obesity - Behavioral Risk Factor Surveillance System.    
The dataset can be downloaded from the U.S. Government's Open Data website: https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-behavioral-risk-factor-surveillance-system.    
The analysis covers the 50 states and Washington, DC, from 2011 to 2025.    
We perform data preprocessing by keeping the data of all 50 states and Washington, DC, checking duplicates, handling missing values, and noting states that don't have all 4 education groups.

## Analysis

## Prediction

1. We predict a region's overall adult obesity prevalence in year t+1 using the overall obesity rate, the education gap in obesity, and the percentage of adults with no leisure-time physical activity from year t.
2. Then split the rows by target year:    
Training set: 2012–2020    
Validation set: 2021–2022    
Test set: 2023–2025    
3. We use 4 models, linear regression, decision tree regressor, random forest regressor, and Ridge regression to predict the obesity prevalence in the next year. Max depth selection is performed on decision tree regressor and random forest regressor and alpha value selection is performed on the Ridge regression model.
4. $R^2$ and MSE of the 4 models are reported on the test set.

## Insights

## Contributions

- ** Haoquan Zhang hz4054 ** - Proposed the dataset, main ideas and questions, co-authored the project proposal, created requirements.txt and part 1, 2, 6, 7: Data fetching and exploration, data preprocessing, prepare data for prediction, compare prediction models.
- ** Saloni Gupta sg8591 ** - Expanded the analysis by proposing in-depth questions, co-authored the project proposal, created part 3, 4, 5, 8: compare state trends, measure education gaps, compare obesity with daily behavior and income, final insights.