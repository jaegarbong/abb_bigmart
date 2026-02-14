# Technical Approach: BigMart Sales Prediction

**Candidate:** Jayit Ghosh  
**Competition:** Analytics Vidhya BigMart Sales 
**Final Score:** 1150.41 RMSE | Rank: rgb(51, 153, 63)  
**Model:** CatBoost Regressor with K-Fold Aggregations

---

### Problem Understanding

To Predict sales for 1600 products across 10 BigMart outlets. <br>
Training data: 8,523 records <br>
Test: 5,681 records. <br>
Evaluation metric: RMSE (Root Mean Squared Error) <br>

---

### Data Quality & Cleaning

**Issues Identified:**
- Item_Weight: 17% missing → Imputed hierarchically (Item_Identifier mean → Item_Type mean → Global mean)
- Outlet_Size: 28% missing → Imputed by Outlet_Type mode (business logic: store format dictates size)
- Item_Fat_Content: Inconsistent labels ('LF', 'low fat', 'reg') → Standardized to 'Low Fat'/'Regular'
- Item_Visibility: 526 zero values (6%) → Replaced with Item_Type mean (zero visibility impossible if sales exist)
- Non-edible items incorrectly labeled with fat content → Created 'Non-Edible' category

---

### Feature Engineering Strategy

**Core Insight:** Hierarchical sales patterns exist at item, outlet, and item-outlet interaction levels.

**K-Fold Aggregations:**
Implemented 5-fold cross-validation for all target-based aggregations:
- For each fold: Calculate statistics on train indices only, apply to validation indices
- For test set: Use full training data statistics
- Applied to: Item_Avg_Sales, Item_Sales_Std, Outlet_Avg_Sales, Outlet_Sales_Std, Item_Outlet_Type_Mean, MRP_Location_Mean, Outlet_Combo_Mean

**Additional Features Created:**
- Outlet_Age (2013 - Establishment_Year) with maturity bins
- Item_MRP_Bins (price tiers: Budget/Economy/Mid-Range/Premium)
- Visibility_Ratio (relative to item type average)
- Price_Per_Weight (value density metric)
- Item_Type_Combined (grouped 16 categories → 3 broader groups)

**Encoding Strategy:**
- Target encoding: K-Fold with Bayesian smoothing for Item_Identifier, Outlet_Identifier
- Label encoding: Ordinal features (Outlet_Size, Location_Type)
- One-hot encoding: Nominal categoricals (Fat_Content, Outlet_Type, MRP_Bins)

**Final feature count:** 31 engineered features

---

## Model Selection & Experimentation

**Models Tested:**
1. LightGBM
2. XGBoost
3. CatBoost 

**Results:**

| Model | CV RMSE | Train RMSE | Leaderboard RMSE | Decision |
|-------|---------|------------|------------------|----------|
| LightGBM | 822 | 982 | ~1170 | Rejected |
| XGBoost | 820 | 987 | ~1170 | Rejected |
| CatBoost | 817 | 1036 | **1150.41** | **Selected** |

**CatBoost Won Because:**
- Built-in ordered boosting prevents target leakage
- Superior categorical feature handling (native support vs one-hot encoding)
- Better default regularization (less prone to overfitting)
- Ideal for retail/e-commerce prediction tasks

---

### Hyperparameter Optimization

**Framework:** Optuna with Bayesian optimization  
**Strategy:** 50 trials, 5-fold CV, RMSE objective  
**Search Space:**
- iterations: 300-1000
- learning_rate: 0.01-0.3 (log scale)
- depth: 3-10
- l2_leaf_reg: 1e-8 to 10.0 (log scale)
- bagging_temperature: 0.0-1.0

**Best Parameters Found:**
- iterations: [value from your run]
- learning_rate: [value from your run]
- depth: [value from your run]

---

### Results & Impact

**Leakage Fix Impact:** 1295 → 1151 RMSE (-144 points, 11% improvement)

**Final Performance:**
- CV RMSE: ~820 (5-fold)
- Leaderboard RMSE: 1151.82
- Gap: 331 points (acceptable overfitting for gradient boosting)

**Production Readiness:**
- Model persistence via pickle
- Reproducible pipeline (4 sequential notebooks)
- Proper train-test separation
- No data leakage
- Validation at each step

---

## Key Technical Decisions

1. **K-Fold aggregations over simple groupby** - Prevented 144 RMSE leakage penalty
2. **CatBoost over ensemble** - Single robust model > noisy ensemble
3. **Hierarchical imputation** - Respects data structure (Item → Type → Global)
4. **Business logic in feature engineering** - Non-edible items, outlet maturity patterns

---

**Code Repository** <br>
https://github.com/jaegarbong/abb_bigmart
