## 📊 Ad Ease: Time Series Forecasting for Optimized Ad Placement
This repository documents the analysis and methodology for the Ad Ease Website Analytics Business Case, leveraging Time Series Forecasting to optimize client ad placement strategy for maximum clicks at minimum cost.

## 1. Project Goal & Problem Statement
### 🎯 Business Context: Ad Ease
Ad Ease is an ad infrastructure company that helps businesses promote themselves easily, effectively, and economically. The core challenge is optimizing ad placement based on highly volatile website page views.

### ❓ The Problem
Ad Ease needed to reliably forecast the number of views for various Wikipedia articles over 550 days to strategically predict and optimize ad placement for client campaigns.

### 💡 Data Science Solution
By applying Time Series Analysis, we can forecast page visits for different languages, enabling Ad Ease to target high-traffic moments efficiently.

## 2. Data Overview & Exploratory Data Analysis (EDA)
The core dataset (train_1.csv) contains daily page view counts for numerous Wikipedia articles over a 550-day period.

### 🔎 Key Data Insights (EDA)
* English Language Dominance: English Wikipedia pages consistently received the highest page views, indicating the highest potential reach.
* Increasing Trend: Page views across languages showed an overall increasing trend from 2015 to 2016.
* Weekly Seasonality: A strong weekly seasonality is present in page views, crucial for timing ad campaigns effectively.

## 3. Methodology and Model Performance
The approach involved exploring multiple time series models to find the most accurate predictor of page views.

### 📈 Models Explored
The following models were tested for forecasting English language page views:

* ARIMA (Autoregressive Integrated Moving Average)
* SARIMA (Seasonal ARIMA)
* SARIMAX (Seasonal ARIMA with Exogenous Regressors)
* Prophet (Time Series Model by Meta)

### 🧠 Approach Insights & Performance Comparison
| Performance Metric | Best Model | Rationale |
|---|---|---|
| MAE, RMSE, MAPE | Prophet with Exogenous Variable | Significantly outperformed the baseline Prophet model and other models. |

Model Performance: Among the models tested for English language views, the **Prophet model with the exogenous variable** demonstrated the best performance based on the lowest MAE, RMSE, and MAPE. This indicates that incorporating external factors (like the 'exog' campaign variable) significantly improves forecasting accuracy.

## 4. Final Insights and Recommendations
The analysis provides clear, actionable guidance for Ad Ease's ad placement strategy.

### 💡 Final Key Insights
* Model Performance: The Prophet model with the exogenous variable demonstrated the best performance based on the lowest MAE, RMSE, and MAPE.
* English Language Dominance: Campaigns targeting English-language pages should be prioritized due to their consistently higher traffic volume.
* Seasonal Scheduling: Ad scheduling must be optimized based on the weekly seasonality to ensure ads run when predicted traffic is highest.

### ✅ Recommendations for Ad Ease
1. Implement Prophet with Exogenous Regressors: This model can capture trend, seasonality, and the impact of external factors, providing more accurate predictions for optimizing ad placement strategies.
2. Systematically Identify Exogenous Variables: Identify relevant external variables (e.g., holidays, major events, marketing campaigns specific to regions/languages) that can further improve forecasting accuracy for each language.
3. Ad Inventory Automation: Use the forecasts to inform ad targeting, budgeting, and scheduling for clients based on predicted page traffic, aiming for maximum clicks at minimum cost.

## 5. Technical Stack
* Language: Python
* Libraries: Pandas, NumPy, Matplotlib, Seaborn, Prophet
* Environment: Jupyter Notebook / Google Colab
