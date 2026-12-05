# CSCI-UA 381 Final Project: U.S. Adult Obesity Trends and Prediction

## Overview

This is the final project for CSCI-UA 381 Programming Tools for the Data Scientist. 
It uses data from the behavioral risk factor surveillance system to answer 2 central questions:

1. **Are education-based gaps in adult obesity widening across states?**
2. **How well can past data predict next year's state obesity?** 

The average education gap across states didn't widen over the period covered by the data. 
In the test years (2023 - 2025), Ridge regression and linear regression reduced the mean squared error by about 2.2% compared with the baseline which carried forward the obesity rate of the last year.

### Quick start: 

1. Navigate through the project directory. 
2. Download the dataset `export.csv` (Please see the "Data" section for instructions to download it). 
3. Place the CSV beside the Jupyter notebook `adultObesityAnalysis.ipynb` and `requirements.txt`.
4. Run the following commands in the project directory to open the Jupyter notebook.

```bash
python3 -m pip install -r requirements.txt
python3 -m notebook adultObesityAnalysis.ipynb
```

In the Jupyter notebook `adultObesityAnalysis.ipynb`, select `Run All Cells` to run from start to finish.

Random seeds from the decision tree and random forest regressor are fixed with `random_state=0`.

## Data

We use a CSV export of the public dataset: Nutrition, Physical Activity, and Obesity - Behavioral Risk Factor Surveillance System. 
The dataset can be downloaded from the U.S. Government's Open Data website. 
Please refer to the link: https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-behavioral-risk-factor-surveillance-system. 
The data covers 50 states and Washington, DC, from 2011 to 2025. 
We keep the 50 states and Washington, DC, check for duplicate records, and separate the overall adult obesity estimates from the education-level estimates. 
The education analysis requires values for all 4 education groups in a state and year.

## Analysis

- **State trends.**

We plot the yearly unweighted mean of obesity prevalence across states. 
For each state or district, we fit a linear model and report the slope for each year. 
We also compare the spread across states from 2011 through 2013 and from 2023 through 2025.

- **Education gaps.**

We plot the obesity prevalence for 4 education groups. 
The main gap is the prevalence among adults with less than a high school education minus the prevalence among college graduates. 
We calculate the gap within each state or district and each year, find the average, and fit trends separately on 2011-2017 and 2018-2025.

- **Daily behavior and income.**

We join overall obesity prevalence and behavioral estimates by state and year. 
PCA (principal component analysis) is used to summarize the 4 physical activity guidelines into a combined activity score, while "no leisure time activity" remains a separate measure.
We then used Pearson correlations to see how these activities associate with the obesity trends across years.
Fruit and vegetable consumption is only available for four survey years (2017, 2019, 2021, 2025), so it is analyzed separately and not combined with the activity measures.
As a supplementary comparison, the obesity prevalence across six different income groups are also compared.

## Prediction

1. We predict a region's overall adult obesity prevalence in year `t+1` using the overall obesity rate, the education gap in obesity, and the percentage of adults with no leisure-time physical activity from year `t`.

2. Split the rows by target year:   

| Split | Target years | Rows |
|---|---|---|
| Training set | 2012–2020 | 457 |
| Validation set | 2021–2022 | 100 |
| Test set | 2023–2025 | 144 |

3. We compare 4 models, linear regression, decision tree regressor, random forest regressor, and Ridge regression against a last-year baseline that predicts the same obesity prevalence as the previous year.
The validation MSEs are used in the max depth selection for decision tree and random forest regressor. 
The MSEs are also used in the alpha value selection on Ridge regression model.

4. Then we combined the training and validation sets and fit the 4 models again to evaluate them and compare them with the last-year baseline.

5. $R^2$ and MSE of the 4 models are reported on the test set.

| Model | Test R^2 | Test MSE |
| Ridge regression | 0.882947 | 1.783735 |
| Linear regression | 0.882937 | 1.783876 |
| Last-year baseline | 0.880307 | 1.823958 |
| Random forest | 0.855607 | 2.200355 |
| Decision tree | 0.822656 | 2.702489 |

## Insights

- **The average education gap didn't widen.**

The average gap between adults with less than a high school education and college graduates was roughly flat from 2011 to 2017, dropped by about 2 points in 2018, and has been roughly flat in the following years.
Only 9 of 51 states and district have a widening gap, and none of those trends is significant. 
Five states have a significantly narrowing gap. 
The income groups show the same pattern that obesity rose in every group. 
However, it rose more in the highest income group than in the lowest, so the income gap has narrowed.

- **Next-year prediction.**

Ridge regression and linear regression reduced the test MSE by about 2% relative to carrying forward the previous year's rate.
The baseline performed over the 2 tree-based models in every test year and it performed better in 2025.

- **Other findings.**

The national average (unweighted mean across states) rose from about 27.6% in 2011 to about 33.5% in 2021 and has been flat since.
Although the obesity prevalence rose in all income groups, the gap between the highest and lowest income groups narrowed. 
Low fruit intake and no leisure-time activity were associated with higher obesity prevalence.

- **Limitations.**

The behavior results are associations between states, not causal effects, and the models do not control for other differences between states.
Fruit and vegetable data cover only four years, and the activity guidelines cover six.
The prediction comparison covers 3 test years, from 2023 through 2025. 
Please see the Insight section in the Jupyter notebook for more specific details on other limitations.

- **Conclusion:**

Education gaps in adult obesity have not widened since 2011, and next-year state obesity can be predicted accurately, mainly because it changes little from year to year.

## Contributions

- ** Haoquan Zhang hz4054 ** - 
1. Proposed the dataset, main ideas and questions.
2. Co-authored the project proposal.
3. Implemented part 1, 2, 6, 7: Data fetching and exploration, data preprocessing, prepare data for prediction, compare prediction models; created requirements.txt.
4. Wrote README.

- ** Saloni Gupta sg8591 ** - 
1. Expanded the analysis by proposing in-depth questions.
2. Co-authored the project proposal.
3. Implemented part 3, 4, 5, 8: compare state trends, measure education gaps, compare obesity with daily behavior and income, final insights.
4. Revised README.