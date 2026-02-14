# Machine Learning Hackathon – Model Development and Evaluation

## Overview

This repository contains my solution for the ABB Machine Learning Coding Test.

The objective was to build, evaluate, and compare multiple machine learning models for predictive performance using structured tabular data.

The project demonstrates:

- End-to-end ML workflow
- Exploratory data analysis
- Feature engineering
- Model training and optimization
- Model evaluation and prediction generation
- Comparison across multiple algorithms

Three independent models were developed and evaluated:

- CatBoost
- LightGBM
- XGBoost
---

## Workflow

### 1. Exploratory Data Analysis

File: `codes/1_eda.ipynb`

- Data inspection
- Missing value analysis
- Target distribution analysis
- Feature exploration
- Outlier detection
- Statistical summaries

---

### 2. Feature Engineering

File: `codes/2_Feature_engg.ipynb`

- Missing value handling
- Categorical encoding
- Scaling and normalization
- Feature selection
- Feature persistence

Processed data is stored in `data/interim`.

---

### 3. Model Training and Optimization

File: `codes/3_model_training.ipynb`

Models:

- CatBoost
- LightGBM
- XGBoost

Steps:

- Train-validation split
- Hyperparameter tuning
- Cross-validation
- Evaluation
- Model persistence

Saved in `data/models`.

---

### 4. Prediction and Submission

File: `codes/4_model_predictions.ipynb`

- Load models
- Generate predictions
- Format submissions

Saved in `data/output`.

---

## Models Used

### CatBoost
Efficient handling of categorical features and strong baseline performance.

### LightGBM
Fast gradient boosting framework with high scalability.

### XGBoost
Regularized gradient boosting with strong generalization.

Each model was trained independently.

---

## How to Run

Execute notebooks in order:

1. `codes/1_eda.ipynb`
2. `codes/2_Feature_engg.ipynb`
3. `codes/3_model_training.ipynb`
4. `codes/4_model_predictions.ipynb`

Paths are configured relative to project root.

---

## Reproducibility

- Random seeds where applicable
- Stored intermediate datasets
- Persisted trained models
- Versioned outputs

Ensures consistent experimentation.

---

## Design Philosophy

- Simple, readable code
- Minimal abstraction
- No unnecessary design patterns
- Clear pipeline separation
- Interview-friendly structure

Focus on correctness and transparency.

---

## Results

Model performance is evaluated during training.
Final predictions are generated for all models.

See `3_model_training.ipynb` for details.

---

## Notes

- No ensemble models used
- Focus on experimentation and comparison
- Structured for technical review

---

## Author

Jayit Ghosh
