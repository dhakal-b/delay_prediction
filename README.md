Delivery Market place analysus and performance modeling

Diagnosing operational inefficiencies in a food delivery marketplace using order-level transaction data.

## Overview
Investigated why delivery delays are hurting growth by analyzing 41,498 cleaned orders across 22 cities. Identified root causes, quantified business impact, and delivered prioritized operational recommendations.

## Tools
Python, DuckDB, Pandas, Scikit-learn, Matplotlib, Seaborn

## Key Findings
- 24.8% late delivery rate platform-wide — 1 in 4 orders exceeds 32 minutes
- Hard performance cliff at 4.5 driver rating — late rate drops from 67% to 11% at this threshold
- Motorcycles handle 58% of orders but operate at a 13.5% efficiency deficit vs scooters
- Distance is the strongest predictor of delay (39% feature importance)

## Modeling
Trained and compared four models across two tasks:
- **Regression** — predict delivery time (Linear Regression, Random Forest Regressor)
- **Classification** — predict late delivery flag (Logistic Regression, Random Forest Classifier)
- Best classifier: Random Forest — 82.1% accuracy, F1 0.59

## Projected Impact
Three coordinated interventions (driver quality floor, fleet rebalancing, distance routing cap) projected to reduce late delivery rate from 24.8% to 12.9% and recover $29,550 in monthly revenue.

## Dataset
[Kaggle — Food Delivery Time](https://www.kaggle.com/datasets/denkuznetsov/food-delivery-time)

## Structure
```
├── food_delivery_analysis.ipynb   # Main analysis notebook
├── deliverytime.csv               # Raw dataset (download from Kaggle)
├── requirements.txt
└── README.md
```
