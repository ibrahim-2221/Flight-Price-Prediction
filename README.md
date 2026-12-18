# PRCP-1025: Flight Price Prediction

An end-to-end, leakage-free Machine Learning regression project predicting domestic flight ticket fares across Indian airlines.

## Project Highlights
* **Exploratory Data Analysis (EDA):** Analyzed all numerical, categorical, and temporal features with explicit sample counts (`n`), target skewness/outlier checks, and non-parametric **Kruskal-Wallis** significance tests.
* **Leakage-Free Preprocessing Pipeline:** Built a custom `FlightFeatureEngineer` transformer (regex duration parsing, date/time extraction, ordinal stops, rare-airline grouping) and `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`) inside an `sklearn.pipeline.Pipeline` so CV folds never share statistics.
* **Model Evaluation & Tuning:** Compared 7 regressors via **5-fold cross-validation**, performed hyperparameter tuning with `RandomizedSearchCV` on XGBoost, and validated temporal generalization (`Mar–May → June`).
* **Out-of-Fold Reliability:**
  * Within ±₹500: **60.50%**
  * Within ±₹1,000: **80.70%**
  * Within ±₹1,500: **88.94%**
* **Production Artifact:** Saved the complete end-to-end pipeline as `models/flight_price_pipeline.joblib` and verified reload inference.

## Repository Structure
```text
├── PRCP-1025-FlightPricePrediction.ipynb/
│   ├── code.ipynb                          # Complete EDA, Pipeline, Modeling & Reports
│   └── models/flight_price_pipeline.joblib # Saved production pipeline
├── data/
│   └── Flight_Fare.xlsx                    # Dataset
└── .gitignore

