# Airbnb Market Analysis — NYC

Price prediction and location clustering on NYC Airbnb listings using Inside Airbnb data.

## Research Questions

1. What factors (room type, neighborhood, minimum nights, availability) most influence nightly price?
2. How does listing availability vary across boroughs and room types, and does it relate to price?
3. What geographic clusters of listings exist, and how do they differ in average price and room type?

## Notebook Overview

| Section | Description |
|---------|-------------|
| 0 | Imports & constants |
| 1 | Load two datasets (`dataSP23.csv` + `listings.csv`) |
| 2 | Data cleaning — outlier removal, type coercion, null handling |
| 3 | Merge datasets on listing `id` to add `number_of_reviews_ltm` |
| 4 | Correlation heatmap |
| 5 | Groupby aggregations by borough and room type |
| 6 | Pivot table — average price by borough × room type |
| 7 | Six visualizations (price distribution, boxplots, heatmap, scatter) |
| 8 | Price prediction — GridSearchCV (3-fold CV) across 7 models |
| 9 | Location clustering — K-Means elbow/silhouette + K-Means k=6 on map |
| 10 | Summary and answers to all three research questions |

## Models (Section 8)

All models tuned with GridSearchCV (3-fold CV, 70/30 train-test split):

| Model | Test RMSE | R² |
|-------|-----------|-----|
| CatBoost | 44.510 | 0.5794 |
| Random Forest | 44.542 | 0.5788 |
| XGBoost | 44.578 | 0.5781 |
| Gradient Boosting | 44.674 | 0.5763 |
| Ridge | 49.354 | 0.4829 |
| Lasso | 49.354 | 0.4828 |
| ElasticNet | 49.358 | 0.4828 |

## Files

| File | Description |
|------|-------------|
| `airbnb_market_analysis.ipynb` | Main analysis notebook |
| `dataSP23.csv` | Primary listings dataset with prices |
| `listings.csv` | Supplementary metadata (provides `number_of_reviews_ltm`) |
| `requirements.txt` | Python dependencies |

## Setup

```bash
pip install -r requirements.txt
jupyter notebook airbnb_market_analysis.ipynb
```

Run all cells from top to bottom (Kernel → Restart & Run All).

> **Note:** Python 3.13 on Windows has a multiprocessing bug that breaks `n_jobs != 1` in scikit-learn's GridSearchCV. All GridSearchCV calls use `n_jobs=1` as a workaround — the search runs on a single core but completes correctly.
