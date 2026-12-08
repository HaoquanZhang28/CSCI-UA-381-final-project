# CSCI-UA 381 Final Project: U.S. Adult Obesity Trends and Prediction

## Overview

This is the final project for CSCI-UA 381 Programming Tools for the Data Scientist. 
It uses data from the Behavioral Risk Factor Surveillance System (BRFSS) to answer 2 central questions:

1. **Are education-based gaps in adult obesity widening across states?**
2. **How well can past data predict next year's state obesity?** 

The average education gap across states didn't widen over the period covered by the data. 
In the test years (2023 - 2025), Ridge regression and linear regression reduced the mean squared error by a small margin (about 2.2%) compared with the baseline, which carried forward the obesity rate of the last year.

### Quick start: 

1. Navigate to the project directory. 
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
Please refer to the link: https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-behavioral-risk-factor-surveillance-system-f39ce.
Download the CSV from this link and save it as `export.csv`. 
The data covers 50 states and Washington, DC, from 2011 to 2025. 
We keep the 50 states and Washington, DC, check for duplicate records, and separate the overall adult obesity estimates from the education-level estimates. 
The education analysis requires values for all 4 education groups in a state and year.

## Analysis

- **State trends:** We plot the yearly unweighted mean of obesity prevalence across states. 
For each state or district, we fit a linear model and report the slope per year. 
We also compare the spread across states from 2011 through 2013 and from 2023 through 2025.

- **Education gaps:** We plot the obesity prevalence for 4 education groups. 
The main gap is the prevalence among adults with less than a high school education minus the prevalence among college graduates. 
We calculate the gap within each state or district and each year, find the average, and fit trends separately on 2011-2017 and 2018-2025.
We split the trend at 2018 because the average gap is flat through 2017 and drops that year. We do not have an explanation for the 2018 drop.

- **Daily behavior and income:** We join overall obesity prevalence and behavioral estimates by state and year. 
PCA (principal component analysis) is used to summarize the 4 physical activity guidelines into a combined activity score, while "no leisure time activity" remains a separate measure.
We then use Pearson correlations to see how these activities associate with obesity prevalence across states and years.
Fruit and vegetable consumption is only available for four survey years (2017, 2019, 2021, 2025), so it is analyzed separately and not combined with the activity measures.
As a supplementary comparison, the obesity prevalence across six different income groups is also compared.

## Prediction

1. We predict a state's (or DC's) overall adult obesity prevalence in year `t+1` using the overall obesity rate, the education gap in obesity, and the percentage of adults with no leisure-time physical activity from year `t`.

2. Split the rows by target year:   

| Split | Target years | Rows |
|---|---|---|
| Training set | 2012–2020 | 457 |
| Validation set | 2021–2022 | 100 |
| Test set | 2023–2025 | 144 |

The 701 rows are fewer than 51 states × 14 target years (2012–2025) because a row needs the overall obesity rate in both year `t` and year `t+1`, and 13 state-years lack one of them. The education gap is available for every state-year with an overall rate, so it causes no drops.

3. We compare 4 models, linear regression, decision tree regressor, random forest regressor, and Ridge regression against a last-year baseline that predicts the same obesity prevalence as the previous year.
Validation MSE selects the max depth for the decision tree and random forest and the alpha for Ridge regression.

4. Then we combine the training and validation sets, refit the 4 models, evaluate them on the test set, and compare them with the last-year baseline. We report $R^2$ and MSE on the test set.

| Model | Test R² | Test MSE |
|---|---|---|
| Ridge regression | 0.882947 | 1.783735 |
| Linear regression | 0.882937 | 1.783876 |
| Last-year baseline | 0.880307 | 1.823958 |
| Random forest | 0.855607 | 2.200355 |
| Decision tree | 0.822656 | 2.702489 |

MSE is measured in squared percentage points. The 2.2% improvement of Ridge and linear regression over the baseline is small, and it comes from only 3 test years.

## Insights

- **The average education gap didn't widen.** The average gap between adults with less than a high school education and college graduates was roughly flat from 2011 to 2017, dropped by about 2 points in 2018, and has been roughly flat in the following years.
Only 9 of the 50 states and DC have a widening gap, and none of those trends is statistically significant (p < 0.05). 
Five states have a statistically significant narrowing gap. 
Income shows a related result: obesity rose in every income group, but it rose more in the highest income group than in the lowest, so the income gap has narrowed.

- **Next-year prediction.** Ridge regression and linear regression reduced the test MSE by about 2.2% relative to carrying forward the previous year's rate. The gain comes entirely from 2024.
The baseline beat both tree-based models in every test year. In 2023 it also beat Ridge and linear regression, by a very small margin (MSE 2.132 for the baseline vs. 2.135 for Ridge and linear regression). In 2024, Ridge and linear regression beat the baseline (MSE 1.28 for Ridge and linear regression vs. 1.54 for the baseline). In 2025, the baseline beat all four models (MSE 1.79 for the baseline vs. 1.94 for Ridge and linear regression).

- **Other findings.** The national average (unweighted mean across states) rose from about 27.6% in 2011 to about 33.5% in 2021 and has been flat since. The spread across states widened, with the standard deviation of state averages rising from 3.2 points in 2011–2013 to 3.9 points in 2023–2025.
Low fruit intake and no leisure-time activity were associated with higher obesity prevalence.

- **Limitations.** The behavior results are associations between states, not causal effects, and the models do not control for other differences between states.
Fruit and vegetable data cover only four years, and the activity guidelines cover six years.
The prediction comparison covers 3 test years, from 2023 through 2025. 
Please see the Insights section in the Jupyter notebook for more specific details on other limitations.

- **Conclusion.** Education gaps in adult obesity have not widened since 2011, and next-year state obesity can be predicted accurately, mainly because it changes little from year to year.

## Contributions

- Haoquan Zhang hz4054
   1. Proposed the dataset, main ideas and questions.
   2. Co-authored the project proposal.
   3. Implemented notebook sections 1, 2, 6, 7: Data fetching and exploration, data preprocessing, prepare data for prediction, compare prediction models; created requirements.txt.
   4. Wrote README.

- Saloni Gupta sg8591
   1. Expanded the analysis by proposing in-depth questions.
   2. Co-authored the project proposal.
   3. Implemented notebook sections 3, 4, 5, 8: compare state trends, measure education gaps, compare obesity with daily behavior and income, final insights.
   4. Revised README.
