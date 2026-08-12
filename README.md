# Fantasy Premier League (FPL) Player Performance Analytics

## Overview

A sports analytics project that predicts Fantasy Premier League player points using proper temporal validation, and separately identifies player archetypes (elite, regular, above-average) through K-Means clustering.

## Business / User Problem

FPL managers make weekly transfer, captaincy, and lineup decisions under uncertainty. This project turns historical player-performance data into a points-prediction model and a clustering-based archetype system, giving a data-driven basis for those decisions instead of gut feel.

## Key Features

- Temporal (not random) train/test split — trains on past GameWeeks, tests on a future one, simulating a real prediction scenario
- No data leakage in feature engineering or scaling
- Systematic comparison across 7 regression algorithms
- K-Means player clustering, validated with silhouette score
- A working `predict_player_points()` function

## Tech Stack

- Python, pandas, NumPy, scipy
- scikit-learn, XGBoost
- matplotlib, seaborn
- joblib (model persistence), openpyxl (Excel I/O)
- Jupyter Notebook

## Dataset / Inputs

- **Source:** Official Fantasy Premier League data
- **Size:** ~8,900 player-GameWeek observations across GameWeeks 6–9
- **Features:** base stats (minutes, goals, assists, BPS), expected metrics (xG, xA, xGI), and engineered features (goal involvement, xPoints, per-90 rates)
- **Target:** total FPL points scored in a GameWeek
- **Split:** train on GameWeeks 6–8, test on GameWeek 9 (temporal)

## Methodology / Architecture

```
Raw GameWeek Data (4 Excel files)
↓
Feature Engineering (goal involvement, xPoints, per-90 metrics)
↓
Temporal Split (GW 6-8 train, GW 9 test) — no random shuffling
↓
Feature Scaling (fit on train only)
↓
Model Comparison (7 algorithms, 5-fold CV, RMSE/R²-optimized)
↓
K-Means Clustering (player archetypes, elbow + silhouette validated)
```

The original version used a random train/test split, which mixes future information into training for a temporal prediction problem — this refactor fixes that and adds cross-validation, systematic model comparison, and validated clustering.

## Results

Best model: **Random Forest**

| Metric | Score |
|---|---|
| R² | 0.950 |
| RMSE | 0.674 points |
| MAE | 0.361 points |
| CV RMSE | 0.588 |

Bonus Point System (BPS) dominates feature importance at 87%, confirming it as FPL's most comprehensive single performance metric. Clustering identified three player archetypes: an elite group (8% of players, 9.5 pts/GW average) suited to captaincy, a regular group (85%, 1.97 pts/GW), and an above-average assist-focused group (7%, 5.93 pts/GW) useful as value picks.

## Screenshots / Demo

_Not yet added. Suggested captures: predicted vs. actual points scatter plot, and the cluster visualization._

## Running Locally

```bash
git clone https://github.com/Abu-249607/fpl-Analytics.git
cd fpl-Analytics
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Place the GameWeek Excel files (`gw_6.xlsx` through `gw_9.xlsx`) in the project root, then:

```bash
jupyter notebook fpl_analytics_refactored.ipynb
```

## Repository Structure

```
fpl-Analytics/
├── fpl_analytics_refactored.ipynb   # Main analysis notebook
├── requirements.txt                  # Python dependencies
└── README.md
```

## Future Improvements

- Add rolling-form features (performance over the last N GameWeeks) instead of static single-week stats
- Incorporate opponent difficulty and home/away splits
- Extend the temporal window beyond 4 GameWeeks for more robust validation
- Add position-specific models (goalkeepers vs. forwards behave very differently)
- Build a simple transfer/captain-selection optimizer on top of the predictions
