# Fantasy Premier League Player Performance Analysis

A machine learning project that predicts FPL player points using temporal validation and identifies player archetypes through clustering analysis.

## Project Overview

This project analyzes Fantasy Premier League player performance data across GameWeeks 6-9 to predict future performance and discover player archetypes using machine learning.

### Key Features

**Proper Machine Learning Methodology:**
- Temporal validation (train on past GameWeeks, test on future)
- No data leakage in feature engineering or scaling
- Time series cross-validation
- Systematic comparison across 7 algorithms
- Production-ready prediction pipeline

**Technical Implementation:**
- Multiple ML algorithms (Linear Regression, Ridge, Lasso, SVR, Random Forest, Gradient Boosting, XGBoost)
- Comprehensive feature engineering (goal involvement, xPoints, per-90 metrics)
- Proper preprocessing pipeline
- K-Means clustering with validation
- Model persistence for deployment
- Player recommendation system

## Performance Results

Best performing model: **Random Forest**

| Metric | Score | Interpretation |
|--------|-------|----------------|
| **R²** | **0.950** | Explains 95% of variance in player points |
| **RMSE** | **0.674 points** | Average prediction error |
| **MAE** | **0.361 points** | Median absolute error |
| **CV RMSE** | **0.588** | Cross-validation score (robust estimate) |

**Models compared:** Linear Regression, Ridge, Lasso, SVR, Random Forest, Gradient Boosting, XGBoost

**Why Random Forest won:**
- Highest R² (0.950) across all models
- Lowest RMSE (0.674 points)
- Superior handling of non-linear feature interactions
- Excellent performance on temporal validation
- 9% better than linear baseline (0.950 vs 0.860)

**Note on MAPE:** Not reported due to division-by-zero issues when players score 0 points (common in FPL). RMSE and MAE are more appropriate metrics for this problem.

## Dataset

- **Source**: Fantasy Premier League (FPL) official data
- **Size**: ~8,900 player-GameWeek observations
- **GameWeeks**: 6-9 (4 consecutive weeks)
- **Features**: 12 engineered features including:
  - Base stats: Minutes, Goals, Assists, BPS
  - Expected metrics: xG, xA, xGI
  - Engineered: GoalInvolvement, xPoints, Per-90 metrics
- **Target**: FPL Points (total points scored in GameWeek)
- **Temporal Split**:
  - Train: GameWeeks 6, 7, 8
  - Test: GameWeek 9 (temporal validation)

## Technology Stack

- **Python 3.8+**
- **scikit-learn** - Machine learning models and preprocessing
- **XGBoost** - Gradient boosting implementation
- **pandas** - Data manipulation
- **numpy** - Numerical computing
- **matplotlib/seaborn** - Visualization
- **joblib** - Model persistence
- **openpyxl** - Excel file reading
- **scipy** - Statistical testing

## Key Insights

### Top Predictive Features

Based on Random Forest feature importance analysis:

1. **BPS (86.96%)** - Bonus Point System (DOMINANT predictor!)
   - Incorporates goals, assists, clean sheets, defensive actions
   - Best overall performance metric in FPL
   - **Key insight:** BPS already captures most predictive information
   
2. **GoalInvolvement (3.15%)** - Direct goal contributions
   - Goals + Assists combined
   - Secondary signal to BPS
   
3. **expected_assists (1.73%)** - Chance creation quality
   - Predictive of future assist potential
   
4. **MinutesRatio (1.57%)** - Playing time consistency
   - More minutes = more opportunities
   
5. **expected_goals (1.04%)** - Scoring chance quality
   - Forward-looking metric

**Critical Finding:** BPS accounts for 87% of model decision-making, validating it as FPL's most comprehensive performance metric. The remaining 13% from other features provides granular refinement.

### Player Clustering

**K-Means Analysis:**
- Optimal K: 3 clusters (silhouette score: 0.559)
- Clear separation into player archetypes

**Cluster Profiles:**

| Cluster | Size | Avg Points | Profile | Strategy |
|---------|------|------------|---------|----------|
| **Elite (0)** | 214 (8%) | 9.50 | High goals, high BPS | Must-own premiums |
| **Regular (1)** | 2,363 (85%) | 1.97 | Low involvement | Bench fodder |
| **Above Avg (2)** | 196 (7%) | 5.93 | Assist-focused | Value picks |

**Strategic Implications:**
- **Elite cluster:** Captain candidates, premium picks (9.5 points/GW)
- **Regular cluster:** Avoid for active lineup (1.97 points/GW)
- **Above average cluster:** Differentials and budget enablers (5.93 points/GW)

### Prediction Accuracy Examples

**Top Predictions (GameWeek 9):**
- Antoine Semenyo: 17.74 predicted vs 18 actual (98.6% accurate)
- Reece James: 17.28 predicted vs 18 actual (96.0% accurate)
- Jean-Philippe Mateta: 16.69 predicted vs 17 actual (98.2% accurate)

**Largest Error:**
- Micky van de Ven: 16.24 predicted vs 23 actual (6.76 point miss)
- Still predicted him as high-performer; exceptional outlier game

**Residual Analysis:**
- Mean residual: -0.014 (unbiased predictions)
- Std residual: 0.675 (consistent error magnitude)
- 95% of predictions within ±1.35 point

## Project Structure

```
fpl-analytics/
├── fpl_analytics_refactored.ipynb  # Main analysis notebook
├── FPL1/                            # GameWeek data folder
│   ├── gw_6.xlsx
│   ├── gw_7.xlsx
│   ├── gw_8.xlsx
│   └── gw_9.xlsx
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies
└── .gitignore                       # Git ignore rules
```

## Getting Started

### Prerequisites

```bash
python --version  # Requires Python 3.8 or higher
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Abu-249607/fpl-analytics.git
cd fpl-analytics
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Add the datasets**
   - Create folder `FPL1` in Downloads
   - Place GameWeek Excel files (gw_6.xlsx, gw_7.xlsx, gw_8.xlsx, gw_9.xlsx)

4. **Run the notebook**
```bash
jupyter notebook fpl_analytics_refactored.ipynb
```

## Methodology

### Critical Fixes from Original

**Temporal Validation:**
```python
# WRONG (Original):
# Random split mixes past and future
train_test_split(df, test_size=0.2, random_state=42)

# CORRECT (Refactored):
# Train on earlier GameWeeks, test on later
train = df[df['GameWeek'].isin([6, 7, 8])]
test = df[df['GameWeek'] == 9]
```

**Feature Scaling:**
```python
# WRONG (Original):
# Fit on entire dataset
scaler.fit_transform(entire_dataset)

# CORRECT (Refactored):
# Fit on train only
scaler.fit(X_train)
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

### Preprocessing Steps

1. **Load multi-GameWeek data** (4 Excel files)
2. **Feature engineering** (before temporal split)
3. **Temporal train/test split** (GW 6-8 train, GW 9 test)
4. **Filter active players** (Minutes > 0)
5. **Feature scaling** (StandardScaler on train only)
6. **Model training** with cross-validation
7. **Clustering analysis** with validation

### Feature Engineering

**Base Features:**
- Minutes, Goals, Assists, BPS
- expected_goals, expected_assists, expected_goal_involvements

**Engineered Features:**
- **GoalInvolvement** = Goals + Assists
- **xPoints** = (xG × 4) + (xA × 3)
- **MinutesRatio** = Minutes / 90
- **GoalsPer90** = (Goals × 90) / Minutes
- **AssistsPer90** = (Assists × 90) / Minutes

### Models Evaluated

All models trained with:
- 5-fold cross-validation
- Consistent preprocessing
- Temporal train/test split
- RMSE/R² optimization

**Models:**
1. Linear Regression (baseline)
2. Ridge Regression (L2 regularization)
3. Lasso Regression (L1 regularization)
4. Support Vector Regression (SVR)
5. Random Forest
6. Gradient Boosting
7. XGBoost

### Evaluation Strategy

**Regression Metrics:**
- **RMSE**: Root Mean Squared Error (points)
- **MAE**: Mean Absolute Error (points)
- **R²**: Variance explained (0-1)
- **MAPE**: Mean Absolute Percentage Error (%)

**Why temporal validation matters:**
- Simulates real prediction scenario
- Tests on "future" GameWeek
- Prevents overfitting to current patterns


## Comparison to Original Implementation

| Aspect | Original | Refactored |
|--------|----------|------------|
| Data Leakage | Present (random split, EDA on all) | Eliminated  |
| Temporal Validation | No (random split) | Yes (GW 6-8 → GW 9)  |
| Feature Scaling | Fit on all data | Fit on train only  |
| Model Comparison | 2 models | 7 models  |
| Cross-Validation | None | 5-fold CV  |
| Metrics | MSE, R² only | RMSE, MAE, R², MAPE  |
| Clustering Validation | Arbitrary K=3 | Elbow + Silhouette  |
| Residual Analysis | Missing | Included  |
| Prediction Function | Missing | Production-ready  |
| Model Persistence | Missing | Included  |

## Deployment

### Prediction Function

```python
def predict_player_points(player_stats, model, scaler, feature_cols):
    # Scale features
    # Predict points
    # Return prediction with confidence
    return {
        'predicted_points': X.XX,
        'confidence': 'HIGH/MEDIUM/LOW'
    }
```

### Real-World Application

**FPL Team Selection:**
- Predict points for upcoming GameWeek
- Identify high-value targets
- Make data-driven transfer decisions
- Optimize captain selection

**Use Cases:**
- Player scouting (undervalued picks)
- Transfer planning (sell vs hold)
- Captain selection (maximize points)
- Differential identification (low ownership, high xPoints)

## Limitations

**Current Limitations:**
- Limited to 4 GameWeeks (small temporal window)
- No opponent difficulty adjustment
- No home/away split
- Missing fixture congestion features
- Static features (no rolling averages)
- No team-level features

**Data Limitations:**
- Gameweek-level data only (no match-by-match)
- No injury/suspension info
- No ownership/price data
- Historical GameWeeks only

## Future Improvements

**Technical Enhancements:**
1. Rolling averages (form over last N GameWeeks)
2. Opponent difficulty rating integration
3. Home/away performance split
4. Fixture congestion features (games in last 7 days)
5. Deep learning models (LSTM for sequences)
6. Ensemble stacking

**Feature Engineering:**
1. Team strength indicators
2. Recent form (weighted averages)
3. Head-to-head vs opponent
4. Position-specific models
5. Price per point efficiency

**Production Features:**
1. Real-time API integration
2. Automated GameWeek updates
3. Transfer optimizer
4. Captain selection algorithm
5. Team composition optimizer
6. Visualization dashboard

## Learning Outcomes

This project demonstrates:
- Temporal machine learning validation
- Preventing data leakage in time series
- Sports analytics methodology
- Clustering validation techniques
- Systematic model comparison
- Production ML pipeline development
- Domain-specific feature engineering

## Use Cases

**Fantasy Sports:**
- FPL team optimization
- Player valuation
- Transfer decision support
- Captain selection

**Sports Analytics:**
- Player performance prediction
- Scouting and recruitment
- Performance clustering
- Tactical analysis

## Project Context

This project was refactored to demonstrate production ML best practices for sports analytics, eliminating temporal data leakage and implementing proper time series validation. It represents the evolution from exploratory analysis to deployment-ready sports prediction system.

## Contact

**Abhishek Subramani**
- Email: abhishek.subramani@su.suffolk.edu
- LinkedIn: https://www.linkedin.com/in/abhisheksubramani/
- GitHub: https://github.com/Abu-249607

Project Link: [https://github.com/Abu-249607/fpl-analytics](https://github.com/Abu-249607/fpl-analytics)

## Acknowledgments

- Dataset: Fantasy Premier League official data
- Inspiration: FPL community analytics
- Statistical methods: Time series cross-validation best practices

## License

MIT License - see LICENSE file for details

## Disclaimer

This project is for educational and portfolio purposes. FPL predictions should not be the sole basis for fantasy football decisions. Player performance is inherently unpredictable and influenced by many factors beyond these models. Use predictions as one input among many in your FPL strategy.
