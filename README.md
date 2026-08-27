# Freight Rate Prediction Assessment

## Overview

This project predicts freight load rates for Spotter’s Machine Learning Engineer assessment.

The solution trains CatBoost regression models using historical load data, generates predictions for the 12,000 required validation loads, creates the required December chart predictions, and validates both output files using the provided `score.py` script.

## Data files


- `train-test.csv`
- `validation.csv`
- `validation-predictions-template.csv`
- `december-chart-inputs.csv`
- `score.py`

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run

1. Open `freight_rate_assessment.ipynb` in Jupyter Notebook.
2. Run all cells from top to bottom.
3. The notebook:
   - cleans missing and invalid values;
   - creates time-based validation splits;
   - compares baseline, Random Forest, Gradient Boosting, and CatBoost models;
   - selects CatBoost based on validation MAE;
   - trains the final model on all labeled data;
   - creates the two required prediction files;
   - runs `score.py` and generates the December chart.

## Output files

Running the notebook creates:

- `validation_predictions.csv` — predictions for all 12,000 validation loads.
- `december_predictions.csv` — predictions for the 31 fixed December loads.
- `scorer_results/candidate_december.png` — required December prediction chart.

## Modeling approach

- Target: `posted_rate`
- Validation: time-based forward validation, training on earlier dates and testing on later dates.
- Final model: CatBoost Regressor.
- Evaluation metric: Mean Absolute Error (MAE).

## Data-quality handling

- Missing `weight` values and invalid zero/negative weights were treated as missing and imputed with the median valid training weight.
- Missing `market_index` values were imputed with the training median.
- The same cleaning rules were applied to the validation data.