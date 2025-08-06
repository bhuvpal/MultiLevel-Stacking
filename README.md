# MultiLevel-Stacking

# Stacking Ensemble Model

This project implements a **stacking ensemble model** to improve predictive performance by combining multiple base models.

## Overview

- **Stacking** combines predictions from multiple base (level-0) models using a meta-model (level-1).
- The goal is to leverage strengths of different algorithms to achieve better accuracy than any single model alone.

## Project Structure

- `data/` — folder containing your dataset(s)
- `base_models.py` — scripts for training base models (e.g., Random Forest, SVM, XGBoost)
- `meta_model.py` — script for training the meta (stacker) model
- `evaluate.py` — evaluation metrics and plots
- `stacking_pipeline.ipynb` — Jupyter Notebook demonstrating the full pipeline

## Model Details

### Base Models

- Random Forest
- Support Vector Machine
- XGBoost
- (add or remove models as needed)

### Meta Model

- Logistic Regression (can be changed to any suitable classifier/regressor)

### Training Process

1. Split data into training and holdout folds using cross-validation.
2. Train each base model on the training fold and generate out-of-fold predictions.
3. Use out-of-fold predictions as features for the meta-model.
4. Train the meta-model on the stacked predictions.



