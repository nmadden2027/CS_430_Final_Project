# Forecasting Hourly Bike-Share Demand a Year Ahead

CS-430 Machine Learning, Final Project (Individual), Dataset B: Capital Bikeshare, Washington D.C., 2011–2012

## Research question
Using only information a planner knows in advance (hour, weekday, month, holiday and the weather forecast), how accurately can a model trained on one year of Capital Bikeshare data predict the next year's hourly system-wide rentals, and which conditions are most strongly associated with demand?

## Answer in brief
- Models were trained on 2011 and tested on 2012. The best models (Random Forest and Gradient Boosting) reach **R² ≈ 0.64**. They get the daily and weekly *shape* of demand right (correlation ≈ 0.96) but under-predict *volume* by about a third, because ridership grew 63% between 2011 and 2012.
- Rescaling each month's forecast by the previous month's actual-to-predicted ratio raises the final model (tuned Gradient Boosting) to **R² ≈ 0.91, MAE ≈ 41 rentals/hour** (Feb–Dec 2012).
- **Hour of day** matters most, then **working day**, **temperature** and **humidity**. The largest misses are on holidays, storm days and Hurricane Sandy (30 Oct 2012).

## Repository contents
| File | What it is |
|---|---|
| `Bike_Demand_Forecasting.ipynb` | Full analysis notebook with outputs: EDA, cleaning log, models, tuning, comparison, interpretation |
| `data/hour.csv` | Bike Sharing hourly data (UCI ML Repository, CC BY 4.0) |
| `data/Readme.txt` | Original dataset description |
| `figures/` | Figures used in the report and slides |
| `model_comparison.csv` | The comparison table produced by the notebook |
| `Bike_Demand_Report.docx` | Written report (Word) |
| `Bike_Demand_Presentation.pptx` | Presentation slides |
| `requirements.txt` | Python packages |

## How to run
**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook Bike_Demand_Forecasting.ipynb  
```
**Google Colab:** open the notebook, upload `hour.csv` to the session's file panel, then run all cells. The notebook looks for `data/hour.csv` first, then `hour.csv`.

Everything random uses `random_state = 42`. A full run takes under a minute on a laptop.

## Methods summary
- **Split:** train on 2011, test on 2012 (time-based). A random split is run only as a check, to show it inflates the scores (R² 0.95).
- **Leakage avoided:** `casual` and `registered` (they sum to `cnt`) are excluded, and so is `yr`.
- **Preprocessing:** a `Pipeline` + `ColumnTransformer` fitted on training data only (one-hot encoding for Ridge/KNN, standard scaling of weather).
- **Models:** DummyRegressor baseline, Ridge, KNN, Random Forest, HistGradientBoosting (default and tuned with `GridSearchCV` + `TimeSeriesSplit` on 2011 only).
- **Metrics:** RMSE, MAE, R², plus the correlation of predicted vs actual.

## AI-use statement
I use claude to help me make my figures 1-5 just to make them look clean with having all the text fit correctly etc. I also use claude to mak emy powerpoints look better. 

## Data citation
Fanaee-T, H., & Gama, J. (2014). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence, 2*(2–3), 113–127. https://doi.org/10.1007/s13748-013-0040-3
Dataset: UCI Machine Learning Repository, Bike Sharing Dataset, https://doi.org/10.24432/C5W894 (CC BY 4.0).
