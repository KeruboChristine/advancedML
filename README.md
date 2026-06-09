
## Dataset Overview

File: Kenya's Agricultural Production (FAOSTAT)

| Feature               | Value                                                           |
| --------------------- | --------------------------------------------------------------- |
| Period                | 1961 – 2021                                                     |
| Records               | 18,182                                                          |
| Variables             | 14                                                              |
| Agricultural Products | 150                                                             |
| Time Points           | 61 years                                                        |
| Main Measures         | Production, Yield, Area Harvested, Stocks, Livestock Indicators |
| Source                | FAOSTAT                                                         |

Key variables:

* **Year** → Time variable
* **Item** → Crop/Livestock product
* **Element** → Production, Yield, Area Harvested, etc.
* **Value** → Numerical measurement
* **Unit** → tonnes, ha, hg/ha, Head, etc.

---

# Recommended Project

## Title

**Time Series Analysis and Forecasting of Kenya's Agricultural Production (1961–2021)**

---

## Problem Statement

Agriculture contributes significantly to Kenya's economy and food security. Understanding historical production patterns and forecasting future output can help policymakers, farmers, and investors make informed decisions regarding resource allocation, food planning, and agricultural sustainability.

---

## Main Objective

To analyze historical agricultural production trends in Kenya and forecast future production using time-series modeling techniques.

---

## Specific Objectives

1. Analyze long-term agricultural production trends.
2. Identify structural changes and growth periods.
3. Examine production volatility over time.
4. Forecast future agricultural production.
5. Evaluate the accuracy of different forecasting models.

---



# Best Time-Series Approach

The dataset is annual data (61 observations).



# Model Selection

## Option 1 (Recommended): ARIMA

Why?

✓ Annual data

✓ No seasonality

✓ Long historical period

✓ Widely accepted academically

Model workflow:

1. Stationarity test (ADF)
2. Differencing
3. Fit ARIMA(p,d,q)
4. Forecast 5–10 years

Example:


## Option 2 (Stronger Project): ARIMA vs Holt-Winters vs Prophet

Compare:

### Model 1

ARIMA


### Model 3

Facebook Prophet


Compare using:

* RMSE
* MAE
* MAPE




# Expected Exploratory Analysis

## Trend Analysis

I will likely observe:

* Rapid growth after the 1980s
* Production expansion during the 2000s
* Peak around 2020
* Slight decline in 2021



## Growth Rate Analysis

Compute:

This reveals:

* Agricultural booms
* Drought years
* Economic shocks



## Decade Comparison

1960s

1970s

1980s

1990s

2000s

2010s

2020s

Useful for policy insights.



# Additional Advanced Analysis 

Instead of total production, choose one strategic crop:

* Maize
* Tea
* Coffee
* Sugar Cane
* Wheat

Then build crop-specific forecasts.

This produces a more interpretable agricultural study than aggregating all products.



