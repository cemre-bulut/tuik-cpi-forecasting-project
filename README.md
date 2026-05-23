# TUIK Forecasting Project

## 1. Project Overview

This project develops an R-based time series forecasting analysis using a data set obtained from the TUIK Data Portal. The main objective is to forecast the next monthly value of the Consumer Price Index using the most recently available TUIK data.

The selected variable is the Consumer Price Index, Index Numbers [2025=100]. The analysis applies alternative quantitative forecasting methods, compares their forecast accuracy, selects the superior method, and produces a forecast for the next available period.

## 2. Data Source and TUIK Connection

The data were accessed directly from the TUIK Data Portal using the `tuikr` R package.

- TUIK data set name: Consumer Price Index
- TUIK theme/category: Price Statistics
- TUIK table name: Index numbers and rate of changes in the consumer price index
- TUIK dataflow ID: NA because the selected table is an `istab` table
- Selected variable: Consumer Price Index, Index Numbers [2025=100]
- Data frequency: Monthly
- Time coverage: January 2005 - April 2026
- Latest available observation: April 2026
- Latest available value: 126.55
- Forecast target period: May 2026
- Date of data access: 2026-05-24
- R package used for data access: `tuikr`
- Package source: https://github.com/emraher/tuikr

The selected table was identified through `tuikr::statistical_tables()`. Since the table is an `istab` type table and does not provide a standard dataflow ID, the official TUIK table URL was accessed reproducibly in R using `httr::GET()`.

No manually downloaded, manually edited, copy-pasted, or externally prepared data file was used. The data access, formatting, filtering, and time series transformation steps were all performed inside the R Markdown notebook.

## 3. Research Objective

The objective of this project is to forecast the next monthly value of the Consumer Price Index.

The Consumer Price Index is meaningful for forecasting because it measures the change in consumer prices over time and is one of the most important indicators of inflation. Since the selected CPI series is observed monthly and has a long historical coverage from January 2005 to April 2026, it is suitable for time series forecasting.

The latest available observation in the selected TUIK table is April 2026. Therefore, the forecast target period is May 2026.

## 4. Use of TUIK Data in R

The TUIK data were imported directly in R. The selected table was first found using the `tuikr` package. Because the selected CPI table is an `istab` table, the official table URL was accessed through R using `httr::GET()`.

The raw TUIK table was published in a wide format where rows represented years and columns represented months. The table also included metadata rows. Therefore, the notebook transformed the raw table into a long monthly time series format.

The following R-based adjustments were made:

- the CPI index number variable was selected,
- the year and month information was converted into a monthly date variable,
- the data frequency was confirmed as monthly,
- the series was arranged chronologically,
- the latest available observation was identified,
- missing values were checked,
- duplicate periods were checked,
- the data were converted into a time series object for forecasting.

No manually prepared, manually edited, or newly created data set was used.

## 5. Exploratory Time Series Analysis

The selected CPI series shows a clear upward trend over time. This is expected because CPI is an index that measures consumer price changes. The increase becomes especially strong in the later years of the series, which suggests that simple linear models may not fully capture the recent acceleration.

Since the data are monthly, seasonal movements may also exist. Therefore, seasonal forecasting methods such as Seasonal Indices, Additive Decomposition, Multiplicative Decomposition, and Regression with Seasonal Dummy Variables were considered.

The data validation results were:

- Missing values: 0
- Duplicate periods: 0
- Number of observations: 256
- Time coverage: January 2005 - April 2026
- Latest available observation: April 2026
- Forecast target period: May 2026

There are no missing or duplicate monthly periods in the final forecasting data set. However, the series has a strong upward movement, especially in recent years, which may affect the performance of simple forecasting methods.

## 6. Forecasting Methods Applied

The following forecasting methods were applied:

- Naive Forecasting: Applicable. It was used as a simple benchmark method.
- Moving Average: Applicable. A 3-month moving average was used to smooth recent short-term variation.
- Weighted Moving Average: Applicable. Recent observations were given higher weights using 0.20, 0.30, and 0.50.
- Exponential Smoothing: Applicable. It was used as a basic smoothing method that gives more importance to recent observations.
- Trend-Adjusted Exponential Smoothing: Applicable. It is suitable because the CPI series has a strong upward trend.
- Linear Trend Projection: Applicable. It was used to estimate a long-term linear trend, although the series may not be fully linear.
- Seasonal Indices: Applicable. The data are monthly and have 12 recurring seasons.
- Additive Decomposition: Applicable. It separates the series into trend, seasonal, and random components.
- Multiplicative Decomposition: Applicable. It is possible because all CPI values are positive.
- Regression with Trend and Seasonal Dummy Variables: Applicable. The model includes a time trend and monthly dummy variables.

All required methods were considered and applied because the selected CPI data are monthly, numeric, and have enough historical observations.

## 7. Forecast Accuracy Comparison

The candidate methods were compared using the following measures:

- Bias / Mean Error
- MAD
- MSE
- MAPE
- RSFE
- Tracking Signal

The best-performing method according to MAPE, MAD, and MSE was Trend-Adjusted Exponential Smoothing.

Main comparison results:

| Method | Bias | MAD | MSE | MAPE | Next-Period Forecast |
|---|---:|---:|---:|---:|---:|
| Trend-Adjusted Exponential Smoothing | 0.0593 | 0.2131 | 0.2770 | 1.0086 | 129.8511 |
| Exponential Smoothing | 0.4803 | 0.4868 | 1.1376 | 1.4614 | 126.5495 |
| Naive Forecasting | 0.4822 | 0.4887 | 1.1419 | 1.4668 | 126.5500 |
| Weighted Moving Average | 0.8102 | 0.8133 | 2.8700 | 2.3542 | 123.5480 |
| Moving Average | 0.9488 | 0.9518 | 3.8832 | 2.7475 | 122.3933 |

The complete accuracy comparison table is saved in:

`outputs/tables/accuracy_comparison.csv`

## 8. Selection of the Superior Method

The selected superior method is Trend-Adjusted Exponential Smoothing.

This method was selected because it had the lowest MAPE, MAD, and MSE among the candidate methods. Its MAPE was 1.0086, which indicates relatively strong forecast accuracy compared with the other methods.

The selection is also suitable for the structure of the CPI series. The CPI data show a strong upward trend, and Trend-Adjusted Exponential Smoothing explicitly includes both level and trend components. This makes it more appropriate than Naive Forecasting, Moving Average, Weighted Moving Average, and Simple Exponential Smoothing.

Although the Tracking Signal of the selected method is high, this issue is reported as a limitation. The high Tracking Signal suggests that historical forecast errors are not perfectly balanced. However, considering both numerical accuracy and the strong trend structure of the series, Trend-Adjusted Exponential Smoothing is still the most reasonable superior method for this CPI time series.

## 9. Final Next-Period Forecast

The final forecast result is:

- Selected superior method: Trend-Adjusted Exponential Smoothing
- Date of data access: 2026-05-24
- Latest available TUIK observation: April 2026
- Latest available value: 126.55
- Forecast target period: May 2026
- Forecasted value: 129.8511

The final forecast table is saved in:

`outputs/tables/final_forecast.csv`

## 10. Interpretation of Results

The selected method forecasts the Consumer Price Index for May 2026 as approximately 129.85.

This means that, based on the historical monthly CPI pattern and the recent upward trend in the index, the CPI value is expected to increase from 126.55 in April 2026 to about 129.85 in May 2026.

The result should be interpreted as a short-term statistical forecast. It does not claim to explain all causes of inflation. Instead, it estimates the next CPI value using past CPI movements.

## 11. Limitations

This project has several limitations.

First, the analysis uses a univariate time series approach. The models use only historical CPI values and do not include external explanatory variables such as exchange rates, interest rates, wages, energy prices, import prices, or policy changes.

Second, CPI movements may be affected by economic shocks, structural breaks, and sudden changes in market conditions. These effects may not be fully captured by basic forecasting methods.

Third, the selected method has a high Tracking Signal. This suggests that forecast errors may contain systematic bias over the fitted historical period. This issue should be considered when interpreting the final forecast.

Finally, the CPI series has a strong and nonlinear upward movement in recent years. Some simpler methods, especially linear trend and seasonal dummy regression, may not fully capture this recent acceleration.

## 12. Reproducibility

Another user can reproduce the project by following these steps:

1. Clone or download the GitHub repository.
2. Open `tuik-cpi-forecasting-project.Rproj` in RStudio.
3. Open `forecasting_project.Rmd`.
4. Knit the R Markdown notebook to HTML.
5. The notebook will access the TUIK data directly through R, clean the data, apply the forecasting methods, generate plots, create output tables, and produce the final forecast.

The project does not require any manually downloaded data file. All data access is performed through reproducible R code.

## 13. Repository Structure

The repository structure is:

```text
tuik-cpi-forecasting-project/
├── README.md
├── forecasting_project.Rmd
├── forecasting_project.html
├── outputs/
│   ├── tables/
│   │   ├── accuracy_comparison.csv
│   │   ├── data_summary.csv
│   │   └── final_forecast.csv
│   └── figures/
│       ├── actual_series_plot.png
│       ├── naive_forecast_plot.png
│       ├── moving_average_plot.png
│       ├── weighted_moving_average_plot.png
│       ├── exponential_smoothing_plot.png
│       ├── trend_adjusted_smoothing_plot.png
│       ├── trend_projection_plot.png
│       ├── seasonal_indices_plot.png
│       ├── additive_decomposition_plot.png
│       ├── multiplicative_decomposition_plot.png
│       ├── regression_seasonal_dummy_plot.png
│       └── superior_method_plot.png
├── R/
│   ├── data_import.R
│   ├── forecasting_methods.R
│   ├── accuracy_measures.R
│   └── plots.R
├── tuik-cpi-forecasting-project.Rproj
└── .gitignore
```

## 14. Author

- Student name: Cemre Bulut
- Student number: 138721026
- Course name: R-Based Forecasting Project Using TUIK Data