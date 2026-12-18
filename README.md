# GCI World 2026 — Machine Learning Competition Solution

**Author:** Bevnoty Mamdouh Beshay  
**Program:** Global Consumer Intelligence (GCI World) — Matsuo-Iwasawa Lab, University of Tokyo  
**Public Leaderboard Standing:** Rank 325 / 8,094 (Top 4%) | **AUC:** 0.77474

## Overview
This repository contains my end-to-end modeling pipeline, feature engineering, cross-validation strategy, and ensemble code for the GCI World 2026 competition. *(Note: Raw competition datasets are excluded in compliance with course policies.)*

## Methodology
- **Exploratory Data Analysis & Preprocessing:** Handling missing values, encoding categorical variables, and outlier inspection.
- **Validation Strategy:** Stratified K-Fold cross-validation to prevent target leakage and ensure reliable AUC tracking.
- **Modeling & Optimization:** Baseline comparison and hyperparameter tuning across gradient-boosted models.

## Tech Stack
Python · Scikit-learn · LightGBM / XGBoost / CatBoost · Pandas · NumPy · Matplotlib
