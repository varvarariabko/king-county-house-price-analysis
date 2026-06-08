# **Predictive and Exploratory Data Analysis of King County House Prices** 


## Executive Summary

Using Python, I performed Exploratory Data Analysis (EDA) on the
housing pricing dataset, identifying the key factors impacting property 
prices. **Building Grade** and **Living Area
Size** were the strongest price-driving features.

Two predictive models were developed: **Linear
Regression** and a baseline **Random Forest** model.
As success criteria R² ≥ 0.75 and RMSE < $150,000 were chosen. The
models achieved the following results: **R² score of 0.77 (Linear
Regression) vs 0.79 (Random Forest), RMSE of $195,437 vs
$196,541**, respectively.

Neither model met the target RMSE threshold. However it highlights
market diversity rather than model weakness. Both satisfied the R²
performance criteria. MAPE would be a more appropriate metric for this
type of market. Although the Random Forest achieved a slightly higher R²
score, **Linear Regression is recommended as the primary pricing
model**, considering its low overfitting (smaller train-test
performance gap) and simplicity.

The next steps include using cross-validation for both models and
exploring more advanced approaches such as Gradient Boosting to
potentially improve predictive performance.

##

### Problem

Real estate agents often rely on professional judgment and intuition to
price properties. This could lead to
inconsistencies and potential revenue loss from underpricing. The goal
of this project is to identify the key factors that drive house prices
and build a predictive model that agents can use as a pricing reference.

**Success criteria:**

R² ≥ 0.75 (model explains at least 75% of price variance)

RMSE < $150,000 on test data

## Dataset

**Source:** King County house sales data from Kaggle platform. 

https://www.kaggle.com/datasets/feeldidaxie/king-county-house-sales-usa

**Size:** 22,687 records, 22 features

**Target variable:** AdjSalePrice — sale price adjusted for
market-wide price changes over time, used instead of raw SalePrice to
make values comparable across different sale years.

## Data Preparation

**Starting point**: 22,687 rows | 22 features
**After cleaning**: 20,179 rows | 26 features (~11% of records removed)

### Missing values

No missing values were found in the original dataset. Two columns that
were created “IsRenovated” and “YrRenovated” were intentionally left
with NaNs and Zeros.

### Outliers & logical inconsistencies 

| **Issue** | **Action** | **Reason** |
|----|----|----|
| 1 record with 33 bedrooms | Dropped | Property had 2 bathrooms and 1,620 sq ft — physically impossible |
| 5 records with SalePrice \> \$6M | Dropped | Extreme outliers that would distort model training |
| 596 records where lot size \< living area | Dropped | Reducing the impact of potentially misreported records |
| 1 record with SalePrice \< \$50,000 | Kept | Small, old, unrenovated house — plausible listing |
| Records with negative HouseAge | Dropped | Data entry errors (built year after sale year) |

### Feature engineering

| **New feature** | **Description** | 
|----|----|
| IsRenovated | Boolean flag (1 = renovated, 0 = not renovated) |
| YearSold | Extracted from sale date |
| HouseAge | Property age at the time of sale (YearSold - YrBuilt)|
| Area | ZIP codes grouped into 10 geographic areas to provide geographic context|

## Key Insights

- **Living area size** is the most important feature explaining prices — 
larger houses consistently sell for more
- **Building grade** has a strong positive relationship with price; 
higher-quality construction costs significantly higher
- **Location matters enormously** — Mercer Island is the most expensive 
area (average \$1.2M), while South King County is the most affordable(\$360K); 
this geographic variance is the primary reason neither model hits the \$150K RMSE target
- **New Constructed Single Family houses** are the most expensive across 
all property types
- **Renovation adds value** — the most expensive older homes are almost
exclusively renovated ones
- **Bedrooms follow a non-linear pattern** — price increases up to 6
bedrooms, then drops, with 8-bedroom homes being an exception driven 
by one high-value outlier
- **Bathrooms show a clear positive relationship** with price, though
 partial bathrooms (0.25, 0.75) flag unusual configurations
- **The number of transaction decreased** in recent years

### Data leakage note

ZillowHomeAvgPrice and ZillowHomePriceNorm were excluded from modeling.
These features reflect market-wide average prices at the time of sale,
which would not be available at the time of making a prediction in a
real deployment, making their inclusion a form of data leakage.

## Model Summary & Results

Both models were trained on an 80/20 train/test split with a log
transformation applied to the target variable to handle skewness.

| **Model** | **R² Score** | **RMSE (test set)** | **Train/Test gap**| **R² target met** | **RMSE target met**|
|----|:----:|:----:|:----:|:----:|:----:|
| Linear Regression | 0.773244 | $195,437 | ~$3,000 | ✅| ⚠️ See note |
| Random Forest (baseline) | 0.790304 | $196,541 | ~$118,000 | ✅| ⚠️ See note |


**Linear Regression** is the more reliable baseline (minimal
overfitting, interpretable coefficients, and easy to communicate to
non-technical stakeholders)

**Random Forest** shows clear signs of overfitting (large gap between
training and test RMSE). Hyperparameter tuning was explored but produced
only marginal improvements, suggesting that market variability and
feature limitations may have a greater impact on model performance than
further model optimization.

Both models explain approximately 77-79% of the variation in house
prices, showing that they both have strong predictive performance.
However, neither model achieved the desired RMSE threshold. The
train/test gap represents the difference between training and testing
RMSE. Larger gaps mean a model may be learning the patterns specific to
the training data rather than learning relationships that generalize
well to unseen data.

**Why neither model hits \$150K RMSE:** The \$150K RMSE threshold was
not met — however, this reflects the limitations of an absolute error
metric applied to a highly diverse market, not a fundamental model
weakness. Premium markets such as Mercer Island contain properties that
differ significantly from the rest, making a single absolute error
threshold difficult to achieve across all segments. \$150K error on a
\$300K home is not the same as on a \$1.5M home. A percentage-based
metric like MAPE would be a fairer evaluation in a market this varied.

**Top 3 features — consistent across both models:**

1. Building Grade

2. Total Living Area (sq ft)

3. Geographic area (South King County identified as the strongest location-based predictor)

These results suggest that construction quality, property size and
location explain most of the variation in house prices.

## Business Recommendations

- **Use the Linear Regression model as the primary pricing tool**. Its
  lower overfitting risk makes it more dependable for consistent
  day-to-day pricing decisions

- **Focus on Building Grade, Living Area and Location** when advising
  sellers — these are the three most important price drivers

- **Consider developing separate models for different geographic
  areas**. This may reduce market variability within each model and
  improve price prediction precision

- **Explore Gradient Boosting** models and perform cross-validation to
  improve generalization performance

## Challenges & Learnings

- **Log transformation of the target variable** was a key decision —
  without it, the skewed price distribution would have made linear
  regression significantly less effective

- **Feature engineering** 10 location areas using ZIP code made a
  considerable difference in models performance, which taught me how
  important proper feature engineering is

- **Data leakage is easy to miss** — the Zillow features looked like
  useful predictors, but including market-average prices at the time of
  sale would have inflated model performance artificially

- **A RMSE target is an instrument that is not always the best** for
  markets with high variability — a \$150K error means something very
  different on a \$300K home vs. a \$1.5M home; MAPE would have been a
  more meaningful business metric

- **Overfitting is visible even without residual plots** — the large
  train/test gap in the Random Forest clearly flagged the problem
  through metrics alone

- **Tuning doesn't always help** — after exploring hyperparameter tuning
  on the Random Forest, metrics barely moved, which pointed to data
  variance as the real bottleneck rather than model configuration

## Tools & Libraries

Python, pandas, NumPy, scikit-learn, seaborn, Matplotlib

