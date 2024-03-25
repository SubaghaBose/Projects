# Arctic Sea Ice Extent Forecasting (1979–2021)

An end-to-end time-series exploratory data analysis and machine learning forecasting project predicting next-month Arctic Sea Ice Extent (SIE) using meteorological, oceanic, and lagged ice variables with a **Gradient Boosting Regressor (`GradientBoostingRegressor`)**.

\---

## Project Overview

Arctic sea ice plays a critical role in regulating polar and global climate systems. Using monthly Arctic domain-mean environmental observations spanning **January 1979 to August 2021** (`512` monthly records across `11` variables), this project:

1. Audits and cleans the multivariate climate dataset for chronological continuity and completeness.
2. Investigates multi-decade trends, seasonal cycles, and unusual monthly melt anomalies using deseasonalized z-scores and climate visualizations.
3. Engineers lag features and trains a **Gradient Boosting Regressor** on a strict chronological split to forecast sea ice extent one month ahead ($t \\rightarrow t+1$).

\---

## Dataset Summary

* **File:** `Arctic\_domain\_mean\_monthly\_1979\_2021.csv`
* **Time Span:** `1979-01` to `2021-08` (512 monthly observations, 0 missing values)
* **Target Variable:** `sea\_ice\_extent` ($\\text{km}^2$, expressed in million $\\text{km}^2$ in visualizations)
* **Predictor Variables:**

  * `t2m` — 2-meter air temperature ($\\text{K}$)
  * `sst` — Sea surface temperature ($\\text{K}$)
  * `LW\_down` — Downwelling longwave radiation ($\\text{W/m}^2$)
  * `SW\_down` — Downwelling shortwave radiation ($\\text{W/m}^2$)
  * `specific\_humidity` — Specific humidity ($\\text{kg/kg}$)
  * `rainfall` \& `snowfall` — Precipitation rates ($\\text{mm/day}$)
  * `wind\_10m` — 10-meter wind speed ($\\text{m/s}$)
  * `surface\_pressure` — Surface atmospheric pressure ($\\text{hPa}$)

\---

## Key Exploratory Findings

* **Strong Seasonal Amplitude:** Sea ice extent peaks annually in **March** (mean `\~15.41` million $\\text{km}^2$) and reaches its minimum in **September** (mean `\~6.14` million $\\text{km}^2$).
* **Multi-Decade Decline:** Decade-by-month analysis shows persistent ice loss across every calendar month, with September averages dropping from `\~7.2–7.4` million $\\text{km}^2$ in the 1970s–1980s to `\~4.7` million $\\text{km}^2$ in the 2010s.
* **Unusual Monthly Anomalies:** Evaluating deseasonalized monthly z-scores ($|z| \\ge 2.0$) flags major negative anomalies such as **October 2020** ($z = -2.69$), **November 2016** ($z = -2.31$), **May 2016** ($z = -2.22$), and **August–September 2012** ($z = -2.06, -2.13$).
* **Primary Drivers:** Sea ice extent correlates most strongly (negatively) with sea surface temperature (`sst`, $r = -0.94$), rainfall ($r = -0.91$), downwelling longwave radiation (`LW\_down`, $r = -0.75$), specific humidity ($r = -0.71$), and 2m air temperature (`t2m`, $r = -0.71$).

\---

## Modeling Approach \& Results

* **Feature Engineering:** Created `1, 2, 3, 6, 12`-month lags for `sea\_ice\_extent`, `t2m`, and `sst`, alongside calendar month and contemporaneous meteorological features.
* **Chronological Split:** Trained on **1979–2012** (`395` samples after lag windowing) and evaluated out-of-sample on **2013–2021** (`104` samples) to prevent data leakage.
* **Model:** `GradientBoostingRegressor(n\_estimators=200, learning\_rate=0.05, max\_depth=3, subsample=0.8, random\_state=42)`

|Split|$R^2$ (Variance Explained)|RMSE (million $\\text{km}^2$)|MAE (million $\\text{km}^2$)|NRMSE|
|-|:-:|:-:|:-:|:-:|
|**Train (1979–2012)**|`0.9979` (`99.79%`)|`0.143`|—|—|
|**Test (2013–2021)**|`0.9834` (`98.34%`)|`0.435`|`0.334`|`0.0374`|

\---

## Repository Structure

```text
├── Sea\_Ice\_Extent\_Forecasting\_GBR.ipynb         # Full EDA, anomaly detection, and GBR forecasting notebook
├── Arctic\_domain\_mean\_monthly\_1979\_2021.csv # Monthly Arctic climate \& sea ice dataset (1979–2021)
└── README.md                                    # Project documentation
```

\---

## How to Run

1. Clone this repository and ensure `Sea\_Ice\_Extent\_Forecasting\_GBR.ipynb` and `Arctic\_domain\_mean\_monthly\_1979\_2021.csv` are in the same directory.
2. Install the required Python packages:

```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

3. Launch Jupyter Notebook and run all cells:

```bash
   jupyter notebook Sea\_Ice\_Extent\_Forecasting\_GBR.ipynb
   ```

