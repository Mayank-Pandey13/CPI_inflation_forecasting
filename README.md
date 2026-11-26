# Forecasting India's CPI inflation: benchmark time series models

## Question
Which simple model forecasts India's monthly CPI inflation best at 1, 3 and 6 months ahead?

## Data
- Source: MoSPI (Government of India), eSankhyiki portal. CPI General Index, All India, Combined, base 2024=100. Downloaded on November 2026.
- Back series: Jan 2013 to Dec 2024. Current series: Jan 2025 to Oct 2026. Together: 166 months, no gaps or duplicates.
- Year-on-year inflation was computed from the index (154 months, Jan 2014 to Oct 2026) and checked against MoSPI's published rates (142 months compared; maximum difference 0.16 percentage points).

## Methods
- Stationarity: ADF test. The level is not stationary (p = 0.343); the first difference is (p < 0.001), so one difference is used.
- Models: naive, seasonal naive, ETS (damped trend) and SARIMA(2,1,0)(1,0,0)12. The SARIMA order was chosen by AIC on the first training window only (Jan 2014 to Dec 2020).
- Evaluation: rolling-origin backtest with an expanding window (70 monthly origins, Dec 2020 to Sep 2026), horizons of 1, 3 and 6 months. Metrics: MAE and RMSE. Significance against the naive forecast: Diebold-Mariano test with Harvey correction.

## Results (RMSE, percentage points)
| Model | 1 month | 3 months | 6 months |
|---|---|---|---|
| Naive | 0.790 | 1.346 | 1.684 |
| Seasonal naive | 2.245 | 2.229 | 2.252 |
| ETS | 0.790 | 1.346 | 1.684 |
| SARIMA | 0.613 | 1.128 | 1.455 |

SARIMA lowers RMSE by about 22%, 16% and 14% relative to the naive forecast. The gain is statistically significant at 1 month (DM p = 0.007) but not at conventional levels at 3 months (p = 0.085) or 6 months (p = 0.300). ETS behaves like the naive forecast, and seasonal naive is significantly worse. No model anticipates turning points.
![CPI inflation](results/fig1_cpi_yoy.png)
![ACF and PACF](results/fig2_acf_pacf.png)
![RMSE by model](results/fig3_rmse.png)
![3-month forecasts](results/fig4_forecast_3m.png)

## Limitations
- 65 to 70 forecasts per horizon; errors at longer horizons overlap, so tests have limited power.
- Inflation in 2025 mixes MoSPI's linked back series with the new series; the back series has 1-decimal index values and is largely mechanical.
- The test period includes the large 2025 swing.
- Only past inflation is used, no external indicators.

## Possible extension
Add indicators such as the repo rate and the exchange rate and test whether they improve the forecasts.

## How to rerun
The raw MoSPI files (cpi_backseries.csv, cpi_currentseries.csv) are in the data_raw folder of this repository. Upload them to a data_raw folder in Colab and run the cells in order. They were downloaded from MoSPI's eSankhyiki portal.
