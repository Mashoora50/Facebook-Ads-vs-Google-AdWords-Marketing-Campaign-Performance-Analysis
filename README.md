# Facebook Ads vs Google AdWords – Marketing Campaign Performance Analysis

## 1. Project Overview

This project focuses on analyzing and comparing the performance of two digital advertising platforms: **Facebook Ads and Google AdWords**.

The main objective is to understand how effectively each platform generates clicks and conversions, analyze advertising expenditure, identify performance trends, and investigate the relationship between advertising clicks and conversions.

The analysis uses daily advertising campaign data covering the year 2019, consisting of 365 records.

By applying Python, Exploratory Data Analysis (EDA), statistical hypothesis testing, Linear Regression, and time-series analysis, this project aims to identify campaign performance patterns and provide data-driven insights for better marketing decisions.

## 2. Business Objectives

The main objectives of this project are:

- Compare the advertising performance of Facebook Ads and Google AdWords.
- Analyze the number of advertisement views, clicks, and conversions.
- Understand the relationship between advertising clicks and conversions.
- Identify which platform has a stronger clicks-to-conversions relationship.
- Determine whether the difference in average conversions is statistically significant.
- Build a Linear Regression model to predict Facebook conversions based on clicks.
- Identify the weekdays and months with higher conversion activity.
- Analyze monthly advertising expenditure and cost per conversion.
- Investigate the long-term relationship between advertising expenditure and conversions.

## 3. Dataset Description

The dataset contains daily advertising campaign performance information for Facebook Ads and Google AdWords throughout 2019.

It consists of 365 daily records, covering January 1, 2019, to December 31, 2019.

### Key Features of the Dataset

| Feature | Description |
|---|---|
| Date | Date corresponding to each advertising record |
| Ad Views | Number of times an advertisement was viewed |
| Ad Clicks | Number of clicks received on an advertisement |
| Ad Conversions | Number of desired actions generated through advertisements |
| Cost per Ad | Advertising expenditure associated with the campaign |
| Click-Through Rate (CTR) | Percentage of advertisement views that resulted in clicks |
| Conversion Rate | Percentage of clicks that resulted in conversions |
| Cost per Click (CPC) | Average advertising expenditure per click |

The dataset contains separate campaign performance metrics for Facebook and Google AdWords.

## 4. Technologies and Libraries Used

The project was developed using Python and the following libraries:

| Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| SciPy | Statistical hypothesis testing |
| Scikit-learn | Linear Regression and model evaluation |
| Statsmodels | Time-series and statistical analysis |

## 5. Project Workflow and Methodology

### Step 1: Data Cleaning and Preprocessing

The initial step involved preparing the dataset for analysis.

The following preprocessing activities were performed:

- Removed unwanted symbols from numerical columns.
- Converted percentage and currency-related values into numerical formats.
- Prepared the relevant columns for mathematical calculations.
- Selected the necessary Facebook campaign columns for individual analysis.

**Objective:** To ensure the dataset was in a suitable format for statistical calculations, visualization, and predictive modeling.

### Step 2: Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the distribution and characteristics of advertising campaign metrics.

Histograms were created to analyze:

- Facebook Ad Clicks.
- Facebook Ad Conversions.

The histograms helped understand how frequently different click and conversion values occurred across the daily records.

The analysis also used scatter plots to investigate the relationship between advertising clicks and conversions for both Facebook and Google AdWords.

**Objective:** To understand the distribution of campaign performance metrics and identify potential relationships between advertising clicks and conversions.

### Step 3: Conversion Categorization

Daily conversions were divided into four categories to make campaign performance comparisons easier.

The categories were:

- Less than 6 conversions.
- 6–10 conversions.
- 11–15 conversions.
- More than 15 conversions.

Separate conversion categories were created for Facebook and Google AdWords.

The category summaries were then combined using Pandas merge operations.

**Objective:** To understand how frequently each advertising platform generated different ranges of daily conversions.

### Step 4: Conversion Category Comparison

A grouped bar chart was created to compare the number of days Facebook and Google AdWords generated conversions within each category.

#### Observed Results

The approximate values observed from the conversion category chart were:

| Conversion Category | Facebook | Google AdWords |
|---|---:|---:|
| More than 15 | 47 days | 0 days |
| 11–15 | 189 days | 0 days |
| 6–10 | 127 days | 209 days |
| Less than 6 | 1 day | 156 days |

**Key Observation:**

- Facebook generated higher daily conversion ranges more frequently.
- Approximately 189 Facebook campaign days fell into the 11–15 conversion category.
- Google AdWords had approximately 209 days in the 6–10 conversion category.
- Google AdWords had approximately 156 days with fewer than 6 conversions.
- Facebook had approximately 47 days with more than 15 conversions.

**Business Insight:**

Facebook demonstrated stronger daily conversion volume compared with Google AdWords in the analyzed dataset.

### Step 5: Relationship Between Advertising Clicks and Conversions

Scatter plots and correlation analysis were used to investigate the relationship between advertising clicks and conversions for both platforms.

The objective was to understand whether an increase in advertising clicks was associated with an increase in conversions.

#### Correlation Results

| Advertising Platform | Correlation Coefficient | Relationship |
|---|---:|---|
| Facebook Ads | 0.87 | Strong Positive Correlation |
| Google AdWords | 0.44 | Moderate Positive Correlation |

#### Facebook Ads – 0.87

Facebook demonstrated a strong positive correlation between advertising clicks and conversions.

This indicates that when Facebook advertising clicks increased, conversions also tended to increase.

#### Google AdWords – 0.44

Google AdWords demonstrated a moderate positive correlation between advertising clicks and conversions.

This indicates a positive relationship, but the association was weaker compared with Facebook.

#### Key Finding

Facebook Ads demonstrated a stronger positive relationship between clicks and conversions than Google AdWords.

**Business Insight:**

Facebook clicks were more strongly associated with conversion activity in the analyzed dataset. This suggests that Facebook was more effective at translating click activity into conversions in terms of the observed relationship.

Note: Correlation measures association, not causation. A correlation of 0.87 does not mean that 87% of clicks resulted in conversions.

### Step 6: Average Conversion Analysis

The mean daily conversions were calculated for Facebook Ads and Google AdWords.

The mean represents the average number of conversions generated per day.

The purpose was to compare the average conversion performance of both advertising platforms.

**Objective:** To identify which platform generated a higher average number of daily conversions.

### Step 7: Statistical Hypothesis Testing – Independent T-Test

A statistical T-Test was performed using SciPy to investigate whether there was a statistically significant difference between the average daily conversions of Facebook Ads and Google AdWords.

The significance level was set to 0.05 (5%).

#### Hypotheses

**Null Hypothesis (H0):**

There is no statistically significant difference between the average daily conversions of Facebook Ads and Google AdWords.

**Alternative Hypothesis (H1):**

There is a statistically significant difference between the average daily conversions of Facebook Ads and Google AdWords.

#### Decision Criteria

- If p-value is less than 0.05, reject the null hypothesis.
- If p-value is greater than or equal to 0.05, fail to reject the null hypothesis.

**Objective:** To determine whether the observed difference in average conversions between the two platforms was statistically significant.

### Step 8: Linear Regression Analysis

A Linear Regression model was developed to investigate the relationship between Facebook Ad Clicks and Facebook Ad Conversions.

#### Variable Selection

- Independent Variable (X): Facebook Ad Clicks.
- Dependent Variable (y): Facebook Ad Conversions.

The model was trained using historical campaign data to learn the relationship between clicks and conversions.

The trained model was then used to generate predicted conversion values.

**Objective:** To understand how Facebook conversions can be estimated based on the number of advertising clicks.

### Step 9: Linear Regression Model Evaluation

The model was evaluated using two performance metrics:

**1. R-squared (R²)**

Measures how much of the variation in Facebook conversions is explained by the Linear Regression model.

A higher R² generally indicates a better fit to the observed data.

**2. Mean Squared Error (MSE)**

Measures the average squared difference between actual conversion values and predicted conversion values.

A lower MSE generally indicates that predictions are closer to actual values.

A scatter plot with a regression best-fit line was also created to visualize the relationship between actual observations and model predictions.

**Objective:** To evaluate how well the Linear Regression model represents the relationship between Facebook clicks and conversions.

### Step 10: Conversion Prediction

The trained Linear Regression model was used to predict Facebook conversions for two different click values:

- 50 advertising clicks.
- 80 advertising clicks.

The purpose was to demonstrate how the trained model can estimate expected conversions for given click values.

**Objective:** To demonstrate the practical application of predictive modeling in advertising campaign analysis.

### Step 11: Weekly and Monthly Conversion Analysis

The Date column was used to extract additional time-based information:

- Month.
- Weekday.

These new columns were used to group and analyze Facebook conversions over different periods.

#### Weekly Conversion Analysis

Daily conversions were grouped by weekday and summed to calculate total conversions for each day of the week.

A bar chart was created to compare weekly conversion performance.

This analysis helped investigate which weekdays generated higher conversion volumes.

#### Monthly Conversion Analysis

Daily Facebook conversions were grouped by month and summed to calculate total monthly conversions.

A line chart was created to visualize monthly conversion trends throughout 2019.

This helped identify months with higher and lower conversion activity.

**Objective:** To understand time-based patterns and identify periods of stronger advertising performance.

### Step 12: Monthly Cost Per Conversion Analysis

Monthly advertising expenditure and conversions were grouped to calculate the cost per conversion.

The calculation used was:

Cost Per Conversion = Total Monthly Advertising Cost / Total Monthly Conversions

A line chart was created to visualize monthly cost per conversion.

This analysis helped investigate how efficiently the Facebook advertising budget was being used to generate conversions.

**Objective:** To identify changes in advertising cost efficiency across different months.

### Step 13: Cointegration Analysis

A Cointegration Test was performed using Facebook advertising expenditure and Facebook conversions.

The purpose was to investigate whether advertising expenditure and conversions shared a statistically supported long-term relationship.

The p-value was compared against a significance level of 0.05.

#### Hypotheses

**Null Hypothesis (H0):**

There is no cointegration relationship between Facebook advertising expenditure and conversions.

**Alternative Hypothesis (H1):**

There is a cointegration relationship between Facebook advertising expenditure and conversions.

**Objective:** To investigate whether advertising expenditure and conversions maintained a long-term statistical relationship over the analyzed period.

## 6. Key Findings and Business Insights

Based on the available visualization and correlation results, the following observations were identified:

### 1. Conversion Performance

Facebook generated higher daily conversion ranges more frequently than Google AdWords.

Facebook had more days in the 11–15 and more-than-15 conversion categories.

Google AdWords was concentrated mainly in the lower conversion categories.

### 2. Clicks and Conversions Relationship

Facebook showed a strong positive correlation of 0.87 between clicks and conversions.

Google AdWords showed a moderate positive correlation of 0.44.

This indicates that Facebook clicks were more strongly associated with conversion activity.

### 3. Advertising Performance

Based on the available conversion category comparison and correlation results, Facebook demonstrated stronger conversion performance and a stronger relationship between clicks and conversions.

### 4. Advertising Budget Efficiency

Monthly cost-per-conversion analysis was used to investigate advertising expenditure and conversion efficiency.

A lower cost per conversion indicates that fewer advertising expenses were required to generate each conversion.

### 5. Time-Based Performance

Weekly and monthly conversion analysis was performed to identify variations in campaign performance over time.

This can help businesses understand when their advertising campaigns generate higher conversion volumes.

## 7. Project Outcomes

Through this project, the following analytical techniques were implemented:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Histogram analysis.
- Scatter plot analysis.
- Conversion categorization.
- Grouped bar chart visualization.
- Correlation analysis.
- Statistical hypothesis testing.
- Linear Regression modeling.
- Model evaluation using R² and MSE.
- Conversion prediction.
- Weekly and monthly trend analysis.
- Advertising cost-per-conversion analysis.
- Cointegration testing.

The project demonstrates how Python-based data analysis can help businesses evaluate digital advertising campaigns, understand conversion behavior, analyze advertising expenditure, and support data-driven marketing decisions.

## 8. Skills Demonstrated

- Python Programming
- Data Analysis
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Pandas and NumPy
- Statistical Analysis
- Hypothesis Testing
- Correlation Analysis
- Linear Regression
- Predictive Modeling
- Model Evaluation
- Time-Series Analysis
- Marketing Analytics
- Business Intelligence

## 9. Installation and Usage

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd Facebook-Ads-vs-Google-AdWords
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially to reproduce the analysis.

## 10. Conclusion

This project provides a comparative analysis of Facebook Ads and Google AdWords using daily advertising campaign data from 2019.

The analysis explored advertising performance through conversion categorization, correlation analysis, statistical hypothesis testing, Linear Regression, time-based analysis, and advertising cost evaluation.

The available results indicate that Facebook Ads had a stronger positive relationship between clicks and conversions, with a correlation coefficient of 0.87, compared with 0.44 for Google AdWords.

The conversion category comparison also showed that Facebook generated higher daily conversion ranges more frequently in the analyzed dataset.

These findings provide useful insights into campaign performance and demonstrate how data analytics can help businesses better understand their advertising activities and make informed marketing decisions.

However, overall advertising profitability cannot be determined from conversion volume and correlation alone. Advertising expenditure, return on investment, and the complete statistical test results should also be considered before making a final platform selection.

---

**Project Domain:** Digital Marketing Analytics

**Programming Language:** Python

**Environment:** Jupyter Notebook

**Dataset Period:** January 2019 – December 2019

**Main Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Statsmodels
