# Full Statistical Projects

End-to-end analyses in R: data cleaning, exploratory analysis, modeling, diagnostics, and interpretation. Every notebook opens in Google Colab from the badge at its top.

## Projects

| Notebook | Question | Methods | Result |
|---|---|---|---|
| [Hurricane category regression](Statistical_Report_New_Category_Type_Hurricane_Analysis.ipynb) | Can wind and pressure predict a *continuous* hurricane category? | Correlation, multiple linear regression, residual diagnostics | R² = 0.89 on 19,066 NOAA HURDAT observations (1975–2021); non-normal residuals suggest a nonlinear scale |
| Grading-policy impact: [section A](Grading_Policy_Impact_Section_A.ipynb) · [B](Grading_Policy_Impact_Section_B.ipynb) · [C](Grading_Policy_Impact_Section_C.ipynb) | How would alternative grade weightings change pass rates before a department policy change? | Distributions, Q-Q plots, success-rate comparison | Pass rates held in two of three sections; one fell from 80.8% to 76.9% |
| [Grade distribution shape](Grade_Distribution_Shape.ipynb) | Is a left-skewed grade distribution beta-shaped? | Histogram, Q-Q, distribution fitting | Exploratory |
| [Temperature forecasting](Temperature_Weather_Analysis_in_Seattle_via_Time_Series.ipynb) | How well does a simple ARIMA forecast summer temperatures from June data? | Cleaning duplicate timestamps, ACF/PACF, `auto.arima` | AR(2) selected; forecast with 80%/95% intervals vs. observed |
| [Time series in R](Time_Series_in_R.ipynb) | Seasonal ARIMA on monthly rainfall | Decomposition, seasonal ARIMA | Worked tutorial |

## Data

- **Hurricanes:** NOAA Atlantic hurricane database (HURDAT), via the `storms` dataset
- **Weather:** Visual Crossing, station KBFI, June 2025
- **Grades:** de-identified section totals. Raw files are not included and are not shared.

## Run it

- Click **Open in Colab** at the top of a notebook
- Upload the CSV named in the first code cell
- Run all
